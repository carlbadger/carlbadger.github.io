# Drafts

Jekyll ignores this folder. Nothing here is published, ever — no front matter
required, no filename convention, no risk of an accidental publish. Write
however you like.

## Publishing

1. Rename the file to `YYYY-MM-DD-slug.md` (the date prefix is required).
2. Move it into `_posts/`.
3. Add the front matter block — copy it from the existing post.
4. Commit and push. Live in about a minute.
5. Log the URL in your contributions ledger.

## Front matter

```yaml
---
layout: post
title: "Your title"
description: "One sentence. Becomes the meta description and the RSS summary."
date: 2026-09-07
topic: conditional-access
audience: general
---
```

`topic` — one of: conditional-access, entra-id, device-trust,
endpoint-security, saas-governance.

`audience` — `general` or `life-science`. Nothing displays this; it's for you.
About 7 in 10 posts should be `general`. Below that and the portfolio is
narrowing, which costs reach.

Note that unlike the last setup, **nothing validates these.** A typo won't
break the build — it just won't be caught. Your ledger is the checkpoint now.

## Obsidian note

If you open this repo as an Obsidian vault, `[[wikilinks]]` and `![[embeds]]`
won't render on the site. Fine in here; convert them on the way out:

- `[label](/articles/some-slug/)`
- `![alt](/images/file.png)` with the image in an `images/` folder
