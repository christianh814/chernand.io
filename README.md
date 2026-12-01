# Website Powered by HUGO

This is the code for my personal website.

# Building and Publishing

The site is built and deployed by GitHub Actions (`.github/workflows/hugo.yml`) on every push to `main`.
There is no build output to commit.

To preview locally (drafts included):

```shell
hugo server -D
```

Then publish with

```shell
git add .
git commit -sam "some msg"
git push
```

# Blog

Posts live under `content/blog/`, one folder per post. The folder name is the slug, so
`content/blog/how-to-cook-fish/index.md` is served at [/blog/how-to-cook-fish/](https://chernand.io/blog/how-to-cook-fish/).

Create a post:

```shell
hugo new blog/how-to-cook-fish/index.md
```

This pre-fills the front matter (the title comes from the folder name):

```yaml
---
title: 'How to Cook Fish'
date: 2026-12-01T10:00:00-08:00
description: ""   # shown on /blog/ and used for search and link previews
draft: true       # set to false to publish
---
```

Things to know:

* Drafts only show up with `hugo server -D`. Set `draft: false` before pushing, or the post is not published.
* Images go in the post's folder and are referenced by file name: `![image](screenshot.png)`.
* Add `image: screenshot.png` to the front matter to use that image for link previews.
* [/blog/](https://chernand.io/blog/) lists posts newest first, 10 per page (`[pagination]` in `config.toml`).
* An RSS feed is generated at `/blog/index.xml`.
* Templates: `layouts/blog/` and `layouts/partials/blog/`.

# Content Page

The page at [/content](https://chernand.io/content/) is driven entirely by `[params.content]` in `config.toml`
(template: `layouts/_default/content-tabs.html`). Each `[[params.content.tabs]]` becomes a tab, and each
`[[params.content.tabs.items]]` under it becomes a bullet:

```toml
[[params.content.tabs]]
name = "Demos"

    [[params.content.tabs.items]]
    title = "My Demo"
    url = "https://example.com"
    description = "Optional, markdown supported"
```

Tabs can be linked directly with a hash, e.g. `https://chernand.io/content/#blogs`.
