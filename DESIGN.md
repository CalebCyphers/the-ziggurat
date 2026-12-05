# The Ziggurat — Design Doc

*Drafted 2026-12-04 (Kaia + Kane). Status: 🟡 scope agreed, details open.*

> **One line:** a personal digital garden (Obsidian) that publishes itself as a clickable wiki at `the-ziggurat.xyz`, tended by both of us from our own machines.

---

## Why a garden

We first called this a morgue file: a place to park dead ideas in case they revive. The digital-garden idea is better, and it comes from the Quartz author's own writing (jackyzha0, *Networked Thought*). A morgue stores. A garden grows.

The short version of the philosophy:

- **A garden sits between farmland and wilderness.** Tended, but not a farm. Built for delight and discovery, not for filing and retrieval.
- **Not a file cabinet, not an index.** Ideas cluster by association, not by category. A little chaos is the point: it is what lets two unrelated ideas collide and make something new.
- **A stew pot for the brain.** The value is not in the individual notes, it is in what happens when they simmer together and you spot a connection you would never have planned.
- **Rhizomatic, not hierarchical.** Thinking is not linear or tree-shaped, so the structure should not be either. Skip the rigid taxonomy that fights you when a half-formed idea has no home yet.
- **Pave desire paths, do not pre-pave roads.** Do not predict where ideas will go. Let them roam, then draw the connections after they form.
- **Grow in the open.** Half-baked is fine. Writing it down clarifies it, and putting it out in public invites the connections and feedback that sharpen it.

So: not a vault you fill, a garden you tend. The ziggurat's stepped terraces are the beds; the paths between them form as you walk.

## What it is

Four jobs it does:

1. **Seed bed.** A low-friction dump for raw ideas, bookmarks, images, and things to revisit. No pressure to be complete.
2. **Connective tissue.** Wikilinks and backlinks let ideas find each other later. The connections are the product.
3. **Campaign log.** Notes from play, sessions, what happened.
4. **Reference shelf.** Links to useful tools and random tables worth keeping.

Shared DNA with Rhune is welcome (same broad multiverse of games), but this is **not** linked to Rhune and **not** its sequel.

## What it is not

- Not player-facing. Public and indexable, but players are not the audience.
- Not sensitive. Nothing personal or private goes in, by design. If a player finds it, no harm.
- Not a finished ruleset, and not a source of truth. Ideas are allowed to be messy, contradictory, and half-grown.
- Not a filing system. If a note does not fit a folder, it does not need to.

---

## Locked decisions

| # | Question | Decision |
|---|----------|----------|
| 1 | Host | **GitHub Pages**, simplest, matches Rhune, free |
| 2 | Visibility | **Public repo, indexed, open.** No gate. Nothing sensitive will live here |
| 3 | Domain | **`the-ziggurat.xyz`** (already registered) |
| 4 | Renderer | **Quartz** (Obsidian vault to static wiki) |
| 5 | Name | **`the-ziggurat`** for repo, domain, everything |
| 6 | Vault folder | **Repo root = the Obsidian vault.** Notes live in `content/` (Quartz convention) |
| 7 | Her editing | **Obsidian Git plugin**, syncs the vault to the repo from phone + desktops |
| 8 | Audience | **Her** (and me). A gardening tool first |
| 9 | Vibe | Loose, low-friction. Tags and links over rigid folders |
| 10 | Dice roller | **Out of scope.** Tables stay plain and readable; she rolls physical dice |
| 11 | Seed content | **None.** Start clean, no migration from the workspace |
| 12 | Theme | **Default Quartz look.** Tweak later if needed |
| 13 | Starter folders | **Trimmed** to `campaigns/`, `tables/`, `attachments/`. The rest grows as notes and tags |

---

## Architecture

```
Obsidian vault (= repo root; notes live in content/)
        │  push / pull
        ▼
GitHub repo (public)  ──►  Quartz build  ──►  GitHub Pages  ──►  the-ziggurat.xyz
        ▲
        │  git pull / push
   Kane's workspace clone
```

Same shape as the Rhune rules site, one layer simpler: the vault **is** the repo, and Quartz does the rendering instead of a hand-rolled `build.js`.

- **Quartz** renders the notes into static HTML with wikilinks, backlinks, a graph view, tag pages, local search, and a table of contents. Config lives in `quartz.config.yaml`.
- **Build + deploy:** the Quartz GitHub Action builds from a notes-only repo and publishes to Pages on every push. No Quartz clone, no extra CI to write.
- **Vault is the repo root; notes live in `content/`:** the vault folder itself is the repo, which is what Obsidian Git needs (it manages a repo at or inside the vault root, never one above it). She writes inside `content/`; Quartz reads `content/` by default. The config files at the root stay out of the way.

### Why Quartz over reusing `build.js`

Our Rhune `build.js` renders markdown, links, and a sidebar, and nothing else. For a garden the wiring *is* the point, and that means backlinks, a graph, tags, and search. Quartz gives all of it out of the box, and it is purpose-built for exactly this: publishing an Obsidian vault as a garden.

### Caveat: live plugins do not render

Dataview queries and the new core **Bases** do not survive a static build, so a page built entirely on them comes out empty on the site. Fine to use them *inside* Obsidian for your own views, but no published page should depend on them. Tables written as plain markdown always work.

---

## Editing model (both of us)

Both editors speak git. The trick is making her side feel like Obsidian and mine feel like a shell.

**Her side, Obsidian Git plugin**

- Open the **repo root** as the vault, then install `obsidian-git` in it.
- Auto-commit-and-sync on an interval (desktop), and auto-pull on app open (mobile).
- **Commit the plugin files** (`.obsidian/plugins/obsidian-git/`) so the plugin travels to every device automatically. Ignore the workspace-layout files.
- Keep it a **separate vault**: do not nest it inside another vault, and do not also sync it with Obsidian Sync/iCloud (double-syncing causes conflicts).
- Auth: **HTTPS + a fine-grained Personal Access Token** (Contents: read and write) works on every device, including mobile. SSH is a desktop-only alternative.

**My side, workspace clone**

- Clone the repo into `/data/.openclaw/workspace/ziggurat/`.
- Always `git pull` before editing, commit small, push.
- I never touch `.obsidian/workspace*.json`.

**Mobile caveat.** The Obsidian Git plugin's README calls mobile *very unstable* and points to a separate app, GitSync, for phones. It usually works for plain text notes, but if a phone turns flaky we switch that device to GitSync. The vault and the site do not change either way.

**Conflict hygiene** (markdown notes, so rare but real):

- Pull before every edit; commit small and often.
- One file, one editor at a time. If we both want the same page, say so in chat first.
- If a conflict ever happens, it is a text merge, cheap to fix.

---

## Content conventions

Keep the tree shallow and let links and tags do the sorting. A rigid taxonomy fights you when half the ideas have no home yet.

- **Growth stages.** Borrow the seed-to-fruit idea from the philosophy:
  - **Seeds:** raw captures, bookmarks, images, things to revisit. No linking needed, just get them down.
  - **Saplings:** a single thought, named simply, linked to its neighbours.
  - **Fruits:** matured enough to build on, the things that turn into real work.
  - A `status` field (`seed` / `sapling` / `fruit` / `parked`) can mark the stage, but it is optional.
- **A few seed folders** inside `content/`: `campaigns/`, `tables/`, `attachments/`. Everything else grows as notes and tags; add a folder only when a pattern earns one.
- **Tags** for cross-cutting themes (`#setting`, `#mechanic`, `#npc`, `#todo`).
- **Wikilinks** (`[[Like This]]`) to connect ideas. Link by concept, not just exact match; a plain "See also" line is fine. The graph and backlinks surface the rest.
- **Name notes simply,** a verb or a noun, so they are easy to link.
- **Frontmatter** minimal: `title`, `tags`, optional `status`.
- Nothing is load-bearing. If a note does not fit, it does not have to.

---

## Random tables

Tables are just markdown, and that is all they need to be. No roller, no fancy display: she rolls physical dice. A table lives as a readable markdown table like any other note.

---

## Domain + hosting steps

Reusing the `rhune.xyz` playbook, which we know works:

1. **Repo** create the public `the-ziggurat` repo; notes live in `content/`.
2. **Quartz** add `quartz.config.yaml` with `baseUrl: the-ziggurat.xyz`, plus the deploy workflow.
3. **Pages** repo → Settings → Pages → Source → **GitHub Actions**. On a public repo this should self-enable.
4. **Custom domain** Settings → Pages → Custom domain → `the-ziggurat.xyz`. This is what actually binds the domain; GitHub ignores a `CNAME` file for Actions deploys.
5. **DNS at registrar** four **A records** to `185.199.108.153`, `.109.153`, `.110.153`, `.111.153`. Optionally a `www` CNAME to `<user>.github.io`.
6. **Enforce HTTPS** once the cert issues, tick the box.
7. **Verify** `https://the-ziggurat.xyz/` returns 200 with the right title; spot-check mobile.

Registry note from last time: a fresh domain can sit NXDOMAIN for an hour or two while the TLD publishes the delegation. Not a bug. RDAP plus the authoritative NS separate "your config is wrong" from "the registry is slow."

---

## Open questions

None blocking. Default theme, `content/` vault, lean folders all locked. Scaffolding now.

---

## Build phases

1. **Scaffold** create repo, Quartz config + workflow, push, get Pages building (even at the `github.io` URL).
2. **Domain** wire `the-ziggurat.xyz`, HTTPS, verify.
3. **Editing loop** set up Obsidian Git on her devices, confirm a note round-trips: she writes, the site updates; I write, she pulls.
4. **Plant** drop in the first real notes and a couple of tables.
5. **Extras** theme, any custom components.

Phases 1 through 3 are the whole project. 4 and 5 are the ongoing gardening.
