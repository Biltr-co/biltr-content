# Biltr blog and changelog

The posts and updates shown at [biltr.co/blog](https://biltr.co/blog) and [biltr.co/changelog](https://biltr.co/changelog).
Every change to `main` rebuilds the website, and it's live a few minutes later. You can do everything on github.com:
no code, no deploy.

This repository is public, so anything in it can be read here, drafts included.

- `blog/`: one `.md` file per post, with its pictures beside it.
- `changelog/`: one `.md` file per update, with any pictures beside it.
- Files whose names start with `_` (the templates) never appear on the site.

## Publish a blog post

1. Open the `blog` folder › Add file › Create new file.
2. Name it with lowercase letters and dashes, ending in `.md`: `my-first-post.md` becomes `biltr.co/blog/my-first-post`.
3. Paste the contents of `blog/_template.md`, fill in the block at the top, write the post under it.
4. Commit changes (straight to `main`).
5. Add the cover picture: `blog` › Add file › Upload files, with **the same name as the post**, e.g. `my-first-post.jpg`
   (`.png`, `.webp` and `.avif` work too). Commit.

The site rebuilds after each commit. To make one rebuild, upload the picture first and then create the post.

### The block at the top

```
---
title: My first post
date: 2026-12-01
category: Announcements
author: Your name
excerpt: One or two sentences for the blog page and link previews.
tint: "#def0f8"
---
```

- `title`: heading of the post and its card.
- `date`: `YYYY-MM-DD`. The newest post is the big featured one at the top of the blog.
- `category`: any word. The filter tabs on the blog page are made from the categories you use.
- `author`: shown as "by …" on the card.
- `excerpt`: short summary. Leave it out and the first paragraph is used.
- `tint`: colour behind the page when this post is featured. Something light that suits the picture.
- `pos` (optional): which part of the picture to keep when it's cropped, e.g. `50% 30%`.
- `cover` and `wide` (optional): a picture with a different name, e.g. `cover: some-name.png`.
- `draft: true` (optional): keeps the post off the site.

### Pictures

- Card picture: `<post name>.jpg`, about 8:7 (e.g. 1800 x 1575). Keep the subject in the upper two thirds: the title
  panel covers the bottom third.
- Wide picture (optional), used when the post is featured: `<post name>-wide.jpg`, about 18:5 (e.g. 3600 x 1000).
- A picture inside a post: upload it to `blog` and write `![A caption](/blog/some-picture.jpg)` on its own line.
- Replacing a picture? Give the new one a new name: browsers and the site keep pictures by their address.

### Writing

- Paragraphs: a blank line between them.
- Headings: `## Heading` and `### Smaller heading`.
- `**bold**`, `*italic*`, links `[text](https://example.com)`.
- Lists: start lines with `- ` or `1. `. Quotes: start the line with `> `. Divider: a line with `---`.

## Publish a changelog update

1. Open the `changelog` folder › Add file › Create new file.
2. Name it with the date first, then a few words: `2026-12-01-faster-verdicts.md`. The name becomes its link,
   `biltr.co/changelog#2026-12-01-faster-verdicts`.
3. Paste the contents of `changelog/_template.md`, fill it in, commit.

The block at the top:

- `title`: heading of the update.
- `date`: `YYYY-MM-DD`. Newest first; the newest gets a "Latest" tag.
- `version` (optional): a small tag, e.g. `v1.1.0`.
- `platforms` (optional): comma separated, `iOS, Android, Web`.
- `image` (optional): a picture uploaded to `changelog`, e.g. `image: faster-verdicts.jpg`. About 16:9.
- `alt` (optional): a short description of the picture, for screen readers.
- `draft: true` (optional): keeps the update off the site.

Under the block:

- Text before the first `##` heading is the short summary. You can leave it out.
- Each `## Heading` starts a group. **New**, **Improved**, **Fixed**, **Changed** and **Removed** get their own colour.
- Each `- ` line is one point: one sentence, written for someone who has never heard of the feature.

## Did it go live?

github.com/Biltr-co/biltr-web › Actions › Deploy website. A green tick means it's live. A red cross means the site
wasn't changed; open the run to see why (a broken block at the top of a file is the usual reason).

## Setup (once)

This repository needs one secret so it can ask the website to rebuild:

1. github.com › your picture › Settings › Developer settings › Personal access tokens › Fine-grained tokens ›
   Generate new token.
2. Name `biltr-content publish`; Resource owner `Biltr-co`; Expiration up to a year (a reminder to renew it);
   Repository access › Only select repositories › `biltr-web`; Permissions › Repository permissions › Contents ›
   Read and write. Generate, and copy it.
3. Here: Settings › Secrets and variables › Actions › New repository secret. Name `SITE_DEPLOY_TOKEN`, paste the
   token, Add secret. Don't save the token anywhere else.

When it expires, the website stops updating after a post (the Publish run here turns red): make a new one the same
way and replace the secret.
