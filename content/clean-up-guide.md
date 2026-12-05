---
title: Clean-Up Guide
tags:
  - garden
  - maintenance
---

# Clean-Up Guide

Housekeeping for the garden. None of it is urgent. Skip it long enough and the mess compounds, so it is worth a pass whenever you sync.

## Checklist

- [ ] **Strip image metadata.** Phone photos carry GPS coordinates, device model, and a timestamp in their EXIF. This repo is public, so that data is public too. Strip it before a photo lands here.
- [ ] **Nothing private.** Public and indexed by design. No real names, addresses, health notes, or work material.
- [ ] **No secrets.** Tokens, passwords, and API keys stay in your password manager. If one ever lands here, treat it as burned and rotate it.
- [ ] **Keep device settings out.** The `.gitignore` already blocks `.obsidian/app.json`, `appearance.json`, `core-plugins.json`, and `workspace*.json`. Those files rewrite themselves constantly and only add noise.
- [ ] **Shrink big images.** A 4MB phone photo is wasted bandwidth on a static site. Resize to about 1600px wide and save at 80 percent quality, or convert to WebP. Aim for well under 500KB.
- [ ] **Fix broken links.** Rename a note and every `[[wikilink]]` pointing at it breaks. The graph view and the site both show the gap.
- [ ] **Check for orphans.** A note nothing links to is invisible in the graph. Link it in, or accept it is parked.

## Stripping metadata from an image

- **iPhone / Android:** apps like Exif Eraser or Metapho strip EXIF in place. iOS Shortcuts can do it too, with a "Remove Metadata" action.
- **Desktop:** `exiftool -all= photo.jpg` handles it in one shot. On macOS, Preview's export drops most of it.
- **No tools handy:** push it and ask Kane. He can strip the EXIF and commit a clean copy.

## A note on git history

Stripping a file only cleans the current version. Every earlier version lives on in git history, and this repo is public, so anything committed once stays readable until the history is rewritten. If something sensitive ever lands here, rotating the secret matters more than deleting the file.
