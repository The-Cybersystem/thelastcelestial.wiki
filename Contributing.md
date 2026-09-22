# Contributing

*Content that pages the world, and code that ships the site, are both welcomed
the same way — a clean pull request to `main`.*

## What's Welcome

- **Content** — markdown under `src/pages/`: rules wording, lore pages,
  changelog entries, archive records, corrections to anything public.
- **Docs** — making the site clearer is always in season.
- **This wiki** — see the wiki section below.
- **Bug reports** for the site — open an issue or tell us directly.

Anything sensitive — a live-site flaw, player data, a secret — goes to the
**private** channels in
[`SECURITY.md`](https://github.com/The-Cybersystem/thelastcelestial/blob/main/SECURITY.md),
never an issue or a public message.

## The Flow

1. **Branch off `main`** — one branch per change, a descriptive name.
2. **Make the change** — for content, that's editing or adding a `.md` file
   (see [[Repository]] for how pages are written).
3. **Commit, signed** — this repository keeps every commit GPG-signed, so
   history stays verifiable.

   ```bash
   git add <files>
   git commit -S -m "Short description"
   ```

4. **Push, open a pull request** to `main`.
5. **Review** — the maintainer reads it; small, single-purpose PRs merge fast.
6. **Merge is rebase-and-merge** — history on `main` stays linear (every line
   of it is reproducible).

Not yet a collaborator? Fork, push to your fork, and open the PR from there —
the flow is identical.

## Local Dev

```bash
npm install
npm run dev      # http://localhost:4321/thelastcelestial/
npm run build    # static output in dist/
```

## This Wiki

The wiki is maintained privately — **only maintainers can edit it**, so it
follows a suggestion flow, not a pull-request flow:

- **Suggest a page or an edit** by opening an issue on this repository
  (prefixed `Wiki:`), or by raising it in the Discord.
- A maintainer reviews the suggestion and applies it to the wiki in the web UI.
- When a page changes, the **`_Sidebar` is updated to match** — dead links are
  the only real crime a wiki can commit.
- Status-carrying pages (`Home`, `Roadmap`) keep an honest **`Last updated`**
  line — updated by the maintainer when the facts move.

The wiki documents the project; the repository remains the source of truth.

*Last updated: 2026-09-22.*