---
title: "AMD Inference Microservices on Kubernetes with Argo CD"
date: 2026-12-17T14:37:31-08:00
description: "How I deployed gpt-oss-120b on an AMD Instinct MI325X with Argo CD and AIM Engine, from an empty k3s cluster to benchmark results, all managed from Git."
image: gpu-deployment.png
draft: false
---

Platform teams are being asked to run large language models on the same Kubernetes platforms they already operate. The request comes in as something like "can we just host the model ourselves?", but serving a model on a GPU brings in layers most platform engineers haven't had to manage before like GPU drivers, device plugins, hardware-specific tuning, and model weights measured in tens of gigabytes.

As an Argo CD maintainer and co-author of [*Argo CD: Up and Running*](https://www.oreilly.com/library/view/argo-cd-up/9781098141998/), I know the deployment side well. But, GPUs and model serving were new to me. I wanted to find out what it takes to go from an empty Kubernetes cluster to an answer from a model on AMD hardware, with every layer managed from Git. For the model side, I used AMD Inference Microservices (AIMs), AMD's prebuilt model containers, and AIM Engine, the Kubernetes operator that deploys them. AMD Developer Cloud credits covered the GPU time.

It works, and the whole stack fits nicely into the [Argo CD app-of-apps pattern](https://argo-cd.readthedocs.io/en/stable/operator-manual/cluster-bootstrapping/#app-of-apps-pattern-alternative). Along the way, I also ran into a few places where Argo CD correctly reported `Healthy` while the GPU sat unused, and those are worth understanding before you try this yourself.

This blog walks through the stack, the bootstrap, getting Kubernetes to see a virtual GPU, deploying gpt-oss-120b, the benchmark results, and a second run of the same commit on an MI300X.

## The Stack

Running a model on a GPU in Kubernetes takes more layers than running something like a typical web app. Here's how they map to things a platform engineer already knows:

- **The driver and ROCm** live on the host, like any kernel driver. The AMD Developer Cloud image ships them.
- **Node Feature Discovery (NFD)** labels nodes based on their hardware, such as PCI devices.
- **The AMD GPU Operator** runs the device plugin that advertises `amd.com/gpu` to the scheduler the way a node advertises CPU and memory, plus a labeller that describes the GPU.
- **KServe** is the model-serving layer. An `InferenceService` becomes a Deployment and a Service.
- **AIM Engine** is the AMD part. You ask for a model, and it figures out which optimized configuration (a **profile**) fits the GPUs in the cluster, downloads the weights, and creates the KServe `InferenceService`.
- **The AIM container** runs vLLM with AMD's tuning for that profile.

Here's a rough diagram on how they connect together in this setup/demo:

![gpu-deployment](gpu-deployment.png)

## The Environment

The GPU is a single AMD Instinct MI325X (256 GB of HBM) on the [AMD Developer Cloud](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html), which runs on DigitalOcean GPU Droplets at $3.80 an hour. I'd planned on an MI300X at $2.59 an hour, but it was never really available. I left a script watching for one overnight and the capacity list showed a region having one 59 times, but every time the script went to go create one, it was either rejected or the droplet was deleted by DigitalOcean within minutes. The MI325X was available in two regions the whole time, so I bit the bullet and switched (since I had the credits already). An MI300X did turn up later, and I cover that run near the end.

The cluster is single-node [k3s](https://k3s.io/), with Traefik disabled because it ships its own copy of the Gateway API CRDs, and Argo CD also manages those from the Git repo. The model is [gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b). It fits on one GPU in MXFP4 and has an optimized AIM profile for both the MI300X and the MI325X.

Everything is in the [amd-aim-demo](https://github.com/christianh814/amd-aim-demo) repo I used for this setup:

| Component | Version |
|---|---|
| k3s | v1.36.7+k3s1 |
| Argo CD | v3.6.3 |
| cert-manager | v1.21.3 |
| KServe | v0.20.0 |
| Node Feature Discovery | 0.20.1 |
| AMD GPU Operator | v1.5.1 |
| AIM Engine | 0.2.7 |
| gpt-oss-120b AIM | 2026.26.0 |

The repo also has `hack/droplet`, a small script (mostly a wrapper around the `doctl` command) that creates the GPU Droplet from the ROCm 10.0 image, adds a firewall that only allows my IP, and installs k3s:

```
$ hack/droplet up --profile mi325x
==> Creating gpu-mi325x1-256gb in nyc2 from amddeveloperclou-rocm100 (billing starts now)
==> Updating firewall amd-aim-demo for <my-ip>
==> Waiting for SSH on 162.243.102.69
...
==> Installing k3s v1.36.7+k3s1 and kubectl
...
NAME           STATUS   ROLES           AGE   VERSION
amd-aim-demo   Ready    control-plane   6s    v1.36.7+k3s1
==> Ready: droplet 630635717 at 162.243.102.69
```

The whole thing took a little over six minutes. Before installing anything on the cluster, check that the host can see the GPU, and note its PCI ID (it comes up again later).

```
$ amd-smi version
AMDSMI Tool: 27.0.0+6b0e43f3 | AMDSMI Library version: 27.0.0 | ROCm version: 10.0.0 | amdgpu version: 6.19.14.31400000 | ionic version: N/A
$ lspci -nn | grep 1002
83:00.0 Processing accelerators [1200]: Advanced Micro Devices, Inc. [AMD/ATI] Device [1002:74b9]
```

One note on networking. The script writes a kubeconfig so the cluster can be managed from a laptop, but from my home network every new connection to the droplet took about 3.6 seconds to open, and `kubectl apply` timed out downloading the API server's OpenAPI document. On the droplet itself, the same call took 0.05 seconds, and the droplet pulled from Hugging Face at about 275 MB/s. I ended up running `kubectl` on the droplet over SSH. A later droplet didn't have the problem (0.37 seconds per `kubectl` call from the same laptop), so it was something about that one network path. If `kubectl` is painfully slow against a cloud GPU instance, check the network path before suspecting the cluster.

Something else to note, my script polled SSH aggressively while waiting for the droplet, and the image's `ufw` rate limit on port 22 started rejecting it. Each retry kept the block in place, so it showed up as "Connection refused" and looked like a hung droplet. If you script against these droplets, poll slowly and reuse one SSH connection. It's just something to keep in mind.

## Bootstrapping Everything with Argo CD

The whole platform is a single Argo CD app-of-apps. One command installs Argo CD and hands it the `platform` Application, which points at the `platform/` directory of the repo:

```
$ until kubectl apply --server-side -k bootstrap/; do sleep 5; done
...
service/argocd-server-np serverside-applied
secret/helm-oci-kserve serverside-applied
secret/helm-oci-amdenterpriseai serverside-applied
application.argoproj.io/platform serverside-applied
```

Sync waves (the method of ordering resources in Argo CD) put cert-manager first, followed by KServe, the Gateway API CRDs, NFD, the GPU Operator and AIM Engine CRDs, AIM Engine, and finally the models. I'm relying on Sync waves for ordering for this stack, because AIM Engine needs its CRDs, KServe, and the Gateway API CRDs in place before it starts.

If you orchestrate an app-of-apps with sync waves, remember that Argo CD hasn't assessed the health of `Application` resources since v1.8 ([#3781](https://github.com/argoproj/argo-cd/issues/3781)). Without a health check, the parent applies each wave and moves on without waiting for the child Applications to become healthy. The [documented fix](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/#argocd-app) is to restore the check in `argocd-cm`, this is included in the repo:

```yaml
resource.customizations.health.argoproj.io_Application: |
  hs = {}
  hs.status = "Progressing"
  hs.message = ""
  if obj.status ~= nil then
    if obj.status.health ~= nil then
      hs.status = obj.status.health.status
      if obj.status.health.message ~= nil then
        hs.message = obj.status.health.message
      end
    end
  end
  return hs
```

With that in place, each wave waits for the one before it. About four minutes after the bootstrap, every Application was `Synced` and `Healthy`:

```
$ kubectl -n argocd get applications
NAME                     SYNC STATUS   HEALTH STATUS
aim-engine               Synced        Healthy
aim-engine-crds          Synced        Healthy
amd-gpu-operator         Synced        Healthy
argocd                   Synced        Healthy
cert-manager             Synced        Healthy
gateway-api-crds         Synced        Healthy
kserve                   Synced        Healthy
kserve-crd               Synced        Healthy
models                   Synced        Healthy
node-feature-discovery   Synced        Healthy
platform                 Synced        Healthy
```

## Getting Kubernetes to See a Virtual GPU

A green Application tree tells you that everything Argo CD manages matches Git and passes its health checks. It doesn't tell you that a GPU is in use, though. I saw this first while testing on `kind` with my laptop's GPU. The GPU Operator synced cleanly and ran zero GPU pods, because the node was missing the label the operator selects on. A DaemonSet that matches no nodes has nothing to roll out, so Argo CD correctly reports it as `Healthy`. AIM Engine's GPU detector was in the same state, at 0 of 0 pods.

The AMD Developer Cloud adds an interesting thing to look for as well. The VM sees the GPU as a **virtual function** (PCI ID `74b9` on the MI325X), and the GPU Operator labels those nodes `amd-vgpu`. Its default `DeviceConfig` and AIM Engine's detector both look for `amd-gpu`. With the default settings, nothing matches, and everything still reports `Healthy`.

The fix is one NFD rule that adds `amd-gpu` for the virtual function PCI IDs:

```yaml
apiVersion: nfd.k8s-sigs.io/v1alpha1
kind: NodeFeatureRule
metadata:
  name: amd-vgpu-as-gpu
spec:
  rules:
    - name: amd-vgpu-as-gpu
      labels:
        feature.node.kubernetes.io/amd-gpu: "true"
      matchFeatures:
        - feature: pci.device
          matchExpressions:
            vendor: {op: In, value: ["1002"]}
            device: {op: In, value: ["74b5", "74bd", "74b9"]} # MI300X VF, MI300X HF, MI325X VF
```

A few things to note about this rule:

- It lives in `system/amd-gpu-operator/` next to the operator's Helm values in my repo, so Argo CD deploys it with the operator.
- AMD's documented fix is to change the operator's node selector. That would leave AIM Engine's detector looking for `amd-gpu`, so one label for both is simpler.
- I wrote it before I had a GPU, using IDs from the public [PCI ID database](https://pci-ids.ucw.cz/) (`pci.ids`). The MI325X reported `74b9`, so the rule matched on the first try.

So after the sync, check the GPU count and the labels directly:

```
$ kubectl get nodes -o custom-columns='NAME:.metadata.name,GPUS:.status.allocatable.amd\.com/gpu'
NAME           GPUS
amd-aim-demo   1
$ kubectl get nodes --show-labels | tr ',' '\n' | grep -E 'aim-accelerator|/amd-v?gpu'
feature.node.kubernetes.io/aim-accelerator.CPU=1
feature.node.kubernetes.io/aim-accelerator.EPYC_ZEN5=1
feature.node.kubernetes.io/aim-accelerator.GPU=1
feature.node.kubernetes.io/aim-accelerator.MI325X=1
feature.node.kubernetes.io/aim-accelerator.partitioning-scheme.SPX-NPS1=1
feature.node.kubernetes.io/aim-accelerator.partitioning-scheme.default=1
feature.node.kubernetes.io/aim-accelerator.vendor.CPU.AMD=1
feature.node.kubernetes.io/aim-accelerator.vendor.GPU.AMD=1
feature.node.kubernetes.io/amd-gpu=true
feature.node.kubernetes.io/amd-vgpu=true
```

The node has one schedulable GPU, and AIM Engine's detector identified it as an `MI325X`, virtual function and all.

## Deploying the Model

AIM Engine splits the work between two roles. The platform team makes a model available cluster-wide with an `AIMClusterModel` that just points at the AIM image:

```yaml
apiVersion: aim.eai.amd.com/v1alpha2
kind: AIMClusterModel
metadata:
  name: openai-gpt-oss-120b
spec:
  image: docker.io/amdenterpriseai/aim-openai-gpt-oss-120b:2026.26.0
```

An app team then asks for an endpoint with an `AIMService`:

```yaml
apiVersion: aim.eai.amd.com/v1alpha2
kind: AIMService
metadata:
  name: gpt-oss-chat
  namespace: ai-demo
  annotations:
    aim.eai.amd.com/reconciler-pipeline: profile
spec:
  model:
    name: openai-gpt-oss-120b
```

Note the annotation. In AIM Engine 0.2.7, a service that uses `spec.model.name` goes to an older reconcile pipeline unless it's set, and its status just stays empty.

The `AIMService` doesn't say which GPU, how many, or what precision. AIM Engine reads the profiles inside the image, keeps the ones that match the cluster's hardware, and picks one:

```
$ kubectl get aimclusterprofiles
NAME                                                            AIMID                 ENGINE   STATUS   ORIGIN       HARDWARE     METRIC       PRECISION   TYPE        PRIMARY   VERSION     AGE
openai-gpt-oss-120b-vllm-mi325x-mxfp4-tp1-latency-33227403      openai/gpt-oss-120b   vllm     Ready    discovered   1 x MI325X   latency      fp4         optimized   true      2026.26.0   5m11s
openai-gpt-oss-120b-vllm-mi325x-mxfp4-tp1-throughput-361f910e   openai/gpt-oss-120b   vllm     Ready    discovered   1 x MI325X   throughput   fp4         optimized   true      2026.26.0   5m11s
```

It picked the latency profile. The same manifests on an MI300X would pick `vllm-mi300x-mxfp4-tp1-latency` instead (I tested that decision on `kind` by faking the MI300X node labels, and later [on a real MI300X](#running-the-same-commit-on-an-mi300x)). Nothing in the repo names the GPU model, apart from the PCI IDs in the label rule. From a GitOps point of view, this split works well. Git holds the intent (serve this model), and the operator resolves the hardware-specific details at runtime, so the same commit deploys to either GPU.

## When the Model Never Downloads

With the profile picked, AIM Engine starts downloading the weights. Here's what the model looked like five minutes later:

```
$ kubectl -n ai-demo get aimservice,aimartifacts,jobs,pvc
NAME                                      STATUS     MODEL                 PROFILE                                                      REPLICAS   AGE
aimservice.aim.eai.amd.com/gpt-oss-chat   Starting   openai/gpt-oss-120b   openai-gpt-oss-120b-vllm-mi325x-mxfp4-tp1-latency-33227403   1          5m54s

NAME                                                              STATUS    MODE     MODEL SIZE   PROGRESS   AGE
aimartifact.aim.eai.amd.com/hf---openai-gpt-oss-120b-5dfc9f248f   Pending   Shared   60.8 GiB                5m11s

NAME                                                              STATUS    COMPLETIONS   DURATION   AGE
job.batch/hf---openai-gpt-oss-120b-5dfc9f248f-download-a48fe4df   Running   0/1           5m6s       5m6s

NAME                                                                       STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/hf---openai-gpt-oss-120b-5dfc9f248f-cache-a48fe4df   Pending                                      local-path     <unset>                 5m6s
```

The download Job says `Running`, but nothing was downloading. Its pod was `Pending` because the PVC was `Pending`. The PVC's events explain why:

```
Warning  ProvisioningFailed  99s (x5 over 5m24s)  rancher.io/local-path_local-path-provisioner-5598c9cb4c-7zznq_449366b9-0f56-4265-86bc-82226f68b049  failed to provision volume with StorageClass "local-path": NodePath only supports ReadWriteOnce and ReadWriteOncePod (1.22+) access modes
```

AIM Engine creates the model cache PVC as `ReadWriteMany`, so several model pods can share one copy of the weights. In 0.2.7 it's hard-coded, and the [storage docs](https://github.com/amd-enterprise-ai/aim-engine/blob/v0.2.7/docs/docs/admin/storage-configuration.md) list RWX storage (Longhorn, CephFS, or NFS) as a requirement. I'd missed it, and k3s's built-in `local-path` StorageClass only does `ReadWriteOnce`.

All eleven Applications were still `Synced` and `Healthy`, and from Argo CD's point of view they were. Argo CD assesses the health of the resources it manages, and the stuck PVC, the Job, and the `AIMArtifact` were all created by AIM Engine, not synced from Git. The one resource Argo CD did manage here, the `AIMService`, has no built-in health check (Argo CD ships checks for KServe, but not for `aim.eai.amd.com`), so its `Starting` status never reached the `models` Application. That needs to get fixed after fixing the storage one.

On a single node, the simplest fix is a second [local-path-provisioner](https://github.com/rancher/local-path-provisioner) in its `sharedFileSystemPath` mode. That mode supports every access mode. It's one more Application in the app-of-apps:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: local-path-rwx
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "6" # before AIM Engine (7)
spec:
  project: default
  source:
    repoURL: https://github.com/rancher/local-path-provisioner
    targetRevision: v0.0.39
    path: deploy/chart/local-path-provisioner
    helm:
      valuesObject:
        storageClass:
          name: aim-rwx
        helperImage:
          tag: "1.37.0"
        configmap:
          name: local-path-rwx-config
        nodePathMap: []
        sharedFileSystemPath: /var/lib/aim-rwx
  destination:
    name: in-cluster
    namespace: local-path-rwx
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
```

A few things to note about this configuration:

- It runs alongside k3s's own provisioner, with its own namespace, ConfigMap, and provisioner name, so the two don't fight.
- `sharedFileSystemPath` tells the provisioner the path is mounted on every node. On one node that's trivially true. On a real multi-node cluster, use real RWX storage instead.
- The busybox helper image is pinned, because the chart defaults to `latest`.

AIM Engine then needs one Helm value on its own Application to use the new StorageClass:

```yaml
helm:
  valuesObject:
    clusterRuntimeConfig:
      spec:
        storage:
          defaultStorageClassName: aim-rwx
```

Once that synced, I deleted the stuck `AIMArtifact`, and AIM Engine recreated it on the new StorageClass:

```
NAME                                                                       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/hf---openai-gpt-oss-120b-5dfc9f248f-cache-f56371dc   Bound    pvc-b05ac479-b5c9-41f7-b0bb-514b3154ae33   67Gi       RWX            aim-rwx        <unset>                 57s
```

The download took 78 seconds for 60.8 GiB:

```
$ kubectl -n ai-demo get jobs -o custom-columns=NAME:.metadata.name,START:.status.startTime,DONE:.status.completionTime
NAME                                                      START                  DONE
hf---openai-gpt-oss-120b-5dfc9f248f-check-size-f56371dc   2026-12-16T15:46:49Z   2026-12-16T15:46:52Z
hf---openai-gpt-oss-120b-5dfc9f248f-download-f56371dc     2026-12-16T15:46:53Z   2026-12-16T15:48:11Z
```

About two and a half minutes after that, the `AIMService` was `Running`. This is probably also why the PVC never bound in my earlier `kind` testing, since `kind`'s default StorageClass uses the same local-path provisioner.

## Adding Health Checks for AIM Resources

Argo CD ships built-in health checks for a long list of popular custom resources, KServe's `InferenceService` included, but it has none for AIM Engine, so I went down the path of creating custom health checks. A custom resource without a health check doesn't count toward its Application's health. So the `models` Application stayed `Healthy` while the `AIMService` sat in `Starting`.

The fix is the same `argocd-cm` mechanism the repo already uses for `Application` health, with one Lua script per `kind`:

```yaml
data:
  resource.customizations.health.aim.eai.amd.com_AIMService: |
    hs = {status = "Progressing", message = "Waiting for AIM Engine"}
    if obj.status == nil or obj.status.status == nil then
      return hs
    end
    if obj.status.conditions ~= nil then
      for _, c in ipairs(obj.status.conditions) do
        if c.type == "Ready" and c.message ~= nil and c.message ~= "" then
          hs.message = c.message
        end
      end
    end
    local s = obj.status.status
    if s == "Running" then
      hs.status = "Healthy"
    elseif s == "Degraded" or s == "Failed" then
      hs.status = "Degraded"
    else
      hs.status = "Progressing"
    end
    if hs.message == "Waiting for AIM Engine" then
      hs.message = s
    end
    return hs
  resource.customizations.health.aim.eai.amd.com_AIMClusterModel: |
    hs = {status = "Progressing", message = "Waiting for AIM Engine"}
    if obj.status == nil or obj.status.status == nil then
      return hs
    end
    local s = obj.status.status
    hs.message = s
    if s == "Ready" then
      hs.status = "Healthy"
    elseif s == "Degraded" or s == "Failed" or s == "NotAvailable" then
      hs.status = "Degraded"
    else
      hs.status = "Progressing"
    end
    if obj.status.conditions ~= nil then
      for _, c in ipairs(obj.status.conditions) do
        if c.type == "ManagedProfilesReady" and c.status == "False" and hs.status == "Healthy" then
          hs.status = "Degraded"
          hs.message = c.message
        elseif c.type == "Ready" and c.status == "False" and c.message ~= nil and c.message ~= "" then
          hs.message = c.message
        end
      end
    end
    return hs
```

A few things to note about these checks:

- They mostly map AIM Engine's own status values. `Running` and `Ready` become `Healthy`, `Pending`, `Starting`, and `Progressing` become `Progressing`, and `Degraded`, `Failed`, and `NotAvailable` become `Degraded`.
- They pass along AIM Engine's condition message, so the reason shows up in the Argo CD UI next to the resource.
- The `AIMClusterModel` check also looks at the `ManagedProfilesReady` condition. On a cluster where no profile fits the GPUs, AIM Engine still reports the model as `Ready`, with `ManagedProfilesReady` set to `False`. That's exactly how a missing GPU label shows up, so the check reports it as `Degraded`.

I tested the checks on a `kind` cluster with no supported GPU first, where both resources report `Degraded` with AIM Engine's reason, and the `models` Application rolls that up. On the MI325X, here's how the health of the Applications and the AIM resources changed from the bootstrap until the model was serving:

```
20:47:55 models=- platform=Progressing aimservice=- aimclustermodel=- msg=
20:51:00 models=Degraded platform=Degraded aimservice=Failed aimclustermodel=Ready msg=Caused by aim.eai.amd.com/AIMService:ai-demo/gpt-oss-chat
20:51:41 models=Progressing platform=Progressing aimservice=Starting aimclustermodel=Ready msg=Caused by aim.eai.amd.com/AIMService:ai-demo/gpt-oss-chat
20:55:38 models=Healthy platform=Healthy aimservice=Running aimclustermodel=Ready msg=
```

The `models` Application went `Progressing` while the model downloaded and started, then `Healthy` once the `AIMService` was `Running`, and `platform` followed it through the `Application` health check. The short `Degraded` was unexpected. The `AIMService` events explain it:

```
$ kubectl -n ai-demo get events --sort-by=.lastTimestamp --field-selector involvedObject.kind=AIMService
TIME                   TYPE      REASON                        MESSAGE
2026-12-16T20:50:56Z   Warning   ProfileNotFound               no AIMProfile or AIMClusterProfile matched the selector
...
2026-12-16T20:51:40Z   Normal    ProfileResolved               Profile openai-gpt-oss-120b-vllm-mi325x-mxfp4-tp1-latency-33227403 is ready
...
2026-12-16T20:55:36Z   Normal    RuntimeReady                  InferenceService is ready
```

The `models` wave started as soon as AIM Engine's Application was healthy, but that only meant the operator was running. AIM Engine hadn't finished discovering the GPU and creating the MI325X profiles yet, so the `AIMService` briefly failed with `ProfileNotFound`, then recovered on its own about 40 seconds later. Sync waves order Applications, but they can't wait on discovery that happens inside an operator. That same failure had almost certainly happened in my earlier runs too, and nothing showed it. With the health checks in place, Argo CD reported it, and then reported the recovery.

The end state, per resource:

```
$ argocd app get models --core
...
Health Status:      Healthy

GROUP            KIND             NAMESPACE  NAME                 STATUS   HEALTH   HOOK  MESSAGE
                 Service          ai-demo    gpt-oss-chat         Synced   Healthy        service/gpt-oss-chat unchanged
aim.eai.amd.com  AIMService       ai-demo    gpt-oss-chat         Synced   Healthy        aimservice.aim.eai.amd.com/gpt-oss-chat unchanged
aim.eai.amd.com  AIMClusterModel  ai-demo    openai-gpt-oss-120b  Running  Synced         aimclustermodel.aim.eai.amd.com/openai-gpt-oss-120b unchanged
aim.eai.amd.com  AIMClusterModel             openai-gpt-oss-120b  Synced   Healthy        
```

Checks like these are good candidates for Argo CD's built-in [resource customizations](https://github.com/argoproj/argo-cd/tree/master/resource_customizations), so every Argo CD user running AIM Engine would get them by default.

## The First Request

AIM Engine names the KServe `InferenceService` `<aimservice>-<hash>`, and KServe's Service is ClusterIP only, so there's no predictable way in from outside. The repo adds its own NodePort Service that selects the predictor pods by the label AIM Engine puts on them:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: gpt-oss-chat
  namespace: ai-demo
spec:
  type: NodePort
  selector:
    aim.eai.amd.com/service: gpt-oss-chat
    component: predictor
  ports:
    - name: http
      port: 8000
      targetPort: 8000
      nodePort: 30800
```

I got that selector from reading the AIM Engine and KServe source, so it was a guess until the GPU run. Both Services ended up pointing at the same pod:

```
$ kubectl -n ai-demo get svc,endpointslices
NAME                                      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
service/gpt-oss-chat                      NodePort    10.43.253.168   <none>        8000:30800/TCP   13m
service/gpt-oss-chat-cf2cfb76-predictor   ClusterIP   10.43.63.76     <none>        80/TCP           3m22s

NAME                                                                   ADDRESSTYPE   PORTS   ENDPOINTS    AGE
endpointslice.discovery.k8s.io/gpt-oss-chat-5glg4                      IPv4          8000    10.42.0.34   13m
endpointslice.discovery.k8s.io/gpt-oss-chat-cf2cfb76-predictor-k9bxp   IPv4          8000    10.42.0.34   3m22s
```

With the endpoints in place, send a request to the NodePort:

```
$ curl -s localhost:30800/v1/chat/completions -H "Content-Type: application/json" \
  -d '{"model": "openai/gpt-oss-120b", "messages": [{"role": "user", "content": "What is ROCm? Answer in two sentences."}]}' \
  | jq ".choices[0].message, .usage"
{
  "role": "assistant",
  "content": "ROCm (Radeon Open Compute) is AMD’s open‑source software platform for GPU‑accelerated computing, providing a stack of drivers, runtime libraries, and development tools that enable high‑performance, heterogeneous workloads on AMD GPUs. It supports standards such as HIP, OpenCL, and ROCm‑Tensorflow, allowing developers to write portable code that runs efficiently across AMD and, via translation layers, other GPU architectures.",
  "refusal": null,
  "audio": null,
  "function_call": null,
  "reasoning": "We need to answer in two sentences about ROCm. Provide concise definition.\n\n"
}
{
  "prompt_tokens": 77,
  "total_tokens": 187,
  "completion_tokens": 110,
  "completion_tokens_details": {
    "reasoning_tokens": 15
  }
}
```

That came back in 0.69 seconds. gpt-oss is a reasoning model, so the response carries its reasoning in a separate `reasoning` field. Keep the "Answer in two sentences" part, too. Without it, the same question produced a 2,000-word essay with tables.

From creating the infra (i.e. `hack/droplet up`) to this answer took 40 minutes, and about 20 of those went to the network and storage detours.

AIMs also ship with built-in checks. `validate` runs them against a live endpoint, from inside the model pod:

```
P=$(kubectl -n ai-demo get pod -l component=predictor -o name)
```


```
$ kubectl -n ai-demo exec $P -- python3 /workspace/entrypoint.py validate --service-url http://localhost:8000 --scope offline --output-format table
...
5 validation check(s) passed, 5 skipped
  [PASS] api_health: Model 'openai/gpt-oss-120b' ready after 0.0s (1 attempt(s))
  [PASS] warmup: First inference completed in 0.0s (1 attempt(s))
  [PASS] completions_endpoint: OpenAI-compatible, generated "' message.\n\n- The code will be in Java"
  [PASS] chat_completions_endpoint: OpenAI-compatible, generated reasoning content 'We need'
  [SKIP] tool_invocation: Profile does not declare the tool_calling capability
  [SKIP] tool_avoidance: Profile does not declare the tool_calling capability
  [SKIP] structured_output: Profile does not declare the structured_outputs capability
  [SKIP] structured_output_nested: Profile does not declare the structured_outputs capability
  [SKIP] structured_output_choice: Profile does not declare the structured_outputs capability
  [PASS] reasoning: 5 case(s) produced output (5 with reasoning text)
```

`list-checks` shows tool calling and structured output, but this profile doesn't declare either capability, so `validate` skips those checks.

## Benchmarks: AIM Profiles vs. Plain vLLM

With the endpoint working, the next question was what AMD's tuning buys over running vLLM directly. Every AIM profile is a vLLM command with a lot of settings, and `dry-run` prints it, so there's no lock-in. On this image, the two single-GPU profiles log 56 non-default vLLM arguments each, and only one differs. Async scheduling is off for latency and on for throughput.

To compare them, I freed the GPU and ran three servers one after another, each as a plain Pod. Freeing the GPU meant turning off automated sync on the `platform` and `models` Applications first, since self-heal would otherwise recreate the `AIMService` as soon as I deleted it:

- **aim-latency**, the profile AIM Engine picked
- **aim-throughput**, the other optimized profile, selected with `AIM_PROFILE_ID`
- **plain**, `vllm serve openai/gpt-oss-120b` from the same image, with no other arguments

Each run used the AIM's own `benchmark` command with a small suite of 1,024 input and 1,024 output tokens, at 1, 8, 64, and 256 users at once. The built-in suite for one GPU is 24 configurations of up to 2,560 prompts each and would have taken a lot more GPU time. Here are the results (tokens/s is output tokens per second for all users combined, TTFT is the median time to first token, and TPOT is the median time per output token after that, both in milliseconds):

```
aim-latency     users=1    tokens/s=226.6     TTFT=59.1      TPOT=4.37   ok=8/8
aim-latency     users=8    tokens/s=868.4     TTFT=112.5     TPOT=8.99   ok=80/80
aim-latency     users=64   tokens/s=2523.7    TTFT=629.2     TPOT=24.46  ok=320/320
aim-latency     users=256  tokens/s=5060.9    TTFT=1009.9    TPOT=45.83  ok=512/512
aim-throughput  users=1    tokens/s=247.5     TTFT=59.2      TPOT=3.99   ok=8/8
aim-throughput  users=8    tokens/s=922.7     TTFT=151.3     TPOT=8.44   ok=80/80
aim-throughput  users=64   tokens/s=2640.2    TTFT=474.1     TPOT=23.60  ok=320/320
aim-throughput  users=256  tokens/s=5600.5    TTFT=1368.4    TPOT=39.46  ok=512/512
plain           users=1    tokens/s=69.9      TTFT=89.7      TPOT=14.25  ok=8/8
plain           users=8    tokens/s=530.3     TTFT=381.4     TPOT=14.54  ok=80/80
plain           users=64   tokens/s=1624.0    TTFT=1615.9    TPOT=37.99  ok=320/320
plain           users=256  tokens/s=4004.9    TTFT=1470.0    TPOT=59.28  ok=512/512
```

A few things stand out:

- **The tuning matters most for a single user.** At one user, the AIM latency profile generated 226.6 tokens per second against 69.9 for plain vLLM, about 3.2 times as fast, and each token took 4.37 ms instead of 14.25 ms. The lead shrinks as the GPU fills up, to 1.6 times at 8 users, 1.55 at 64, and 1.26 at 256.
- **The throughput profile lived up to its name.** It produced more tokens per second than the latency profile at every concurrency, from 5% to 11% more, with 5,600 tokens per second at 256 users. Its time to first token at 256 users was worse (1,368 ms against 1,010 ms). That's the trade off you'd expect.
- **The latency profile didn't win on latency everywhere.** At 64 users, the throughput profile had the faster first token. With random prompts and one pass per configuration, I wouldn't read much into differences of a few percent between the two AIM profiles. The gap to plain vLLM is much bigger than that.
- **Every request succeeded** in all three runs, including 512 requests at 256 users.

So I started to see why you'd use an AIM profile, even though it's vLLM underneath. The engine is the same, but the settings aren't. The plain server ran with vLLM's defaults, while the AIM profile came with dozens of settings AMD tuned for this model on this GPU. Those settings change with every GPU, model, and image release, and AIM Engine keeps up with that for you, which is great news for platform engineers. You get the right tuning out of the box for whatever GPU it finds, and nobody on the team has to become a vLLM tuning expert overnight to get there.

Under load, `amd-smi monitor` showed the GPU pinned at its power cap:

```
 TIMESTAMP  GPU  XCP  POWER  PWR_CAP   GFX_CLK   GFX%   MEM%  MEM_CLOCK  VRAM_USED   VRAM_FREE  VRAM_TOTAL    VRAM%
1797437636    0    0 1000 W   1000 W  1510 MHz  100 %   35 %   1300 MHz  244378 MB    17446 MB   261824 MB  93.34 %
```

The prompts are random and each configuration ran once, so compare these numbers with each other rather than with published benchmarks.

## Running the Same Commit on an MI300X

Later on, an MI300X finally showed up in one region, so I ran the whole thing again on it. The manifests Argo CD deployed were the same ones from the previous MI325X run. The existing NFD rule already covered the MI300X's PCI ID (`74b5`), and AIM Engine picked the MI300X version of the latency profile:

```
NAME                                      STATUS    MODEL                 PROFILE                                                      REPLICAS   AGE
aimservice.aim.eai.amd.com/gpt-oss-chat   Running   openai/gpt-oss-120b   openai-gpt-oss-120b-vllm-mi300x-mxfp4-tp1-latency-9a9b2ee8   1          7m23s
```

The startup race showed up here too, and the health checks reported it the same way, with about a minute of `Degraded` before the profiles appeared and the service moved on to `Healthy`.

I ran the same three benchmark servers with the same suite. Here are the output tokens per second at one user and at 256 users:

| Server | Users | MI300X | MI325X |
| --- | --- | --- | --- |
| aim-latency | 1 | 201.8 | 226.6 |
| aim-latency | 256 | 4,444.9 | 5,060.9 |
| aim-throughput | 1 | 236.3 | 247.5 |
| aim-throughput | 256 | 5,092.7 | 5,600.5 |
| plain | 1 | 70.3 | 69.9 |
| plain | 256 | 3,680.0 | 4,004.9 |

A few things to note about these results:

- **The MI325X was faster with the AIM profiles**, by 5% to 17% depending on the profile and the number of users.
- **The AIM profiles still beat plain vLLM by a wide margin.** On the MI300X, the latency profile was 2.9 times as fast as plain vLLM at one user and 1.2 times as fast at 256, close to what the MI325X showed.
- **The MI300X gave more tokens per dollar.** At $2.59 an hour against $3.80, the throughput profile at 256 users works out to about 7.1 million output tokens per dollar on the MI300X and 5.3 million on the MI325X. This model fits on either GPU, so the MI325X's extra memory (256 GB against 192 GB) would matter more for a bigger model or longer contexts.

From the Argo CD side, this is the result I like most. The GPU, the profile, and the performance all changed, and the manifests in Git stayed the same. Moving to different hardware turned into a capacity and cost decision, with no change to the deployment.

## Summary

Getting a model running on a GPU in Kubernetes turned out to be mostly familiar platform work, like drivers, node labels, storage, Services, and ordering. AIM Engine handles the part that's specific to AI. It picks a tuned configuration for the hardware it finds, so the same `AIMService` works on an MI300X or an MI325X without changes, and Argo CD manages every layer from one repository.

For anyone running this through GitOps, the main thing to plan for is health. Argo CD can only report on the resources it manages and the health checks it has, and an operator-driven stack like this one creates most of its moving parts at runtime. Restore the `Application` health check for your sync waves, add custom health checks for operator resources like `AIMService` and `AIMClusterModel`, and still verify the GPU count, the node labels, the PVCs, and finally the answer from the model.

Everything here, including the storage fix and the `hack/droplet` script, is in the [amd-aim-demo](https://github.com/christianh814/amd-aim-demo) repo.

{{< youtube id=uoQrYKD_zLg title="AIM Engine K8S Demo" loading=lazy >}}
