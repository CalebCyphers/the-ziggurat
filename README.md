# The Ziggurat

A personal digital garden, published as a wiki at **the-ziggurat.xyz**.

Notes live in [`content/`](content/), written in [Obsidian](https://obsidian.md) and rendered by [Quartz](https://quartz.jzhao.xyz/). Push to `main` and the site rebuilds itself.

## Structure

```
content/            the vault (all the notes)
  index.md          garden home
  campaigns/        notes from play
  tables/           random tables
  attachments/      images and media
quartz.config.yaml  site settings
.github/workflows/  build + deploy
```

## Editing

- **In Obsidian:** open `content/` as a vault. The **Obsidian Git** plugin syncs it to this repo (commit + pull + push). Vault folder is `content/`, so point the plugin's *base path* at the repo root.
- **From the shell:** `git pull`, edit, commit, push. Small commits.

Markdown is the source of truth. The site is a build artifact and is never edited directly.

## Deploy

Every push to `main` runs `.github/workflows/deploy.yml`, which builds with the Quartz GitHub Action and publishes to GitHub Pages. Custom domain is set in the repo's Pages settings, not here.

Design notes and decisions live in [`DESIGN.md`](DESIGN.md).
