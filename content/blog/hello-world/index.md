---
title: "Hello World"
date: 2026-12-01
description: "A sample post that shows how blog posts are written and rendered on this site."
draft: true
---

This is a sample post. It is marked `draft: true`, so it only shows up with `hugo server -D` and is
never published. Rewrite it or delete the `hello-world` folder.

The folder name is the slug: this post lives in `content/blog/hello-world/` and is served at
`/blog/hello-world/`.

## Text

Regular paragraphs, **bold**, _italic_, [links](https://gohugo.io/) and `inline code` all work.

> Block quotes look like this.

- A bulleted item
- Another bulleted item

1. A numbered item
2. Another numbered item

## Code

Fenced code blocks are syntax highlighted when you name the language:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: hello-world
```

```shell
kubectl apply -f namespace.yaml
```

## Images

Images live next to `index.md` and are referenced by file name:

![A placeholder image](screenshot.png)

## Tables

| Kind       | Works |
| ---------- | ----- |
| Tables     | Yes   |
| Raw HTML   | No    |
