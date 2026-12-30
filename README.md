# dynamite.dev

A text-first blog. GitHub Pages builds Jekyll; no browser JavaScript, custom fonts, or theme dependencies.

## Write a post

Create `_posts/YYYY-MM-DD-your-title.md`:

```markdown
---
layout: post
title: "Your title"
---

Your post goes here. Markdown and fenced code blocks work.
```

Use the date you want to publish. Future-dated posts are not published until a build on or after that date.
Commit and push to `main` to publish.

## Preview locally

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve --baseurl ""
```

Open http://localhost:4000.

## Connect dynamite.dev

First verify ownership in GitHub account Settings → Pages, using GitHub's TXT record.
Then set the repository's Settings → Pages → Custom domain to dynamite.dev.
Use the current DNS records from https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
and enable Enforce HTTPS after the certificate is issued.

When switching domains, update `_config.yml`:
- `url: "https://dynamite.dev"`
- `baseurl: ""`

No custom domain is configured yet. The GitHub Pages URL is the initial deployment.
