# FORK.md – My greycard fork: working rules

This repo is a personal fork of [jessolmstead/greycard](https://github.com/jessolmstead/greycard).
It is for my own use: UI changes and a few features of my own.
**The most important goal is that upstream updates can still be applied on top without trouble later.**
So what matters in every decision is that the change causes as few conflicts as possible
with the upstream code.

> Claude: the repo's own `CLAUDE.md` describes the upstream project's rules; follow those too.
> This file adds the fork-specific rules. If the two conflict, this file takes precedence on
> fork-related questions (git, file organization, upstream compatibility).

---

## 1. Git structure

| Remote / branch | Role |
|---|---|
| `origin` | my own fork on GitHub |
| `upstream` | `https://github.com/jessolmstead/greycard.git` |
| `master` | an **exact mirror** of upstream; my own commits never go here |
| `custom` | holds all of my own changes |

Rules:

- My own work may only happen on the `custom` branch (or a short-lived feature branch opened from it).
- Never commit to the `master` branch, and do not modify it.
- A feature should preferably be **one commit**, or a few clearly separated commits, with a
  descriptive message and a `[fork]` prefix, e.g. `[fork] Add custom export preset button to the Develop panel`.
  This way my own patches can always be identified, and dropped individually.
- When fixing an existing feature of my own, prefer `git commit --fixup` followed by
  autosquash over yet another standalone commit. Keep the patch stack clean.
- `rerere` should be enabled: `git config rerere.enabled true`.

### First-time setup (if not done yet)

```bash
git remote add upstream https://github.com/jessolmstead/greycard.git
git config rerere.enabled true
git fetch upstream --tags
git switch -c custom
```

### Updating from upstream

Preferably update to a **release tag**, not to the tip of upstream master: the 0.x versions
are test builds, and master is not necessarily stable.

```bash
git fetch upstream --tags
git switch master && git reset --hard upstream/master && git push origin master
git switch custom
git tag backup/pre-rebase-$(date +%Y%m%d)   # backup, in case something goes wrong
git rebase v0.X.Y                            # or: upstream/master
cargo build --release
```

- **Use rebase, not merge.** My own commits should always sit as a clean patch stack
  on top of the latest upstream.
- On conflicts: always keep upstream's new logic as the base, and re-apply my own
  change to it. Do not restore the old upstream code.
- After a rebase, the `custom` branch has to be pushed with
  `git push --force-with-lease origin custom`. Claude: **always ask** before a force push.

---

## 2. Coding rules: minimal conflict surface

The project is Rust + Slint UI (with a wgpu image viewer), a Cargo workspace under `crates/`:

- `greycard-core`: the processing engine (library)
- `greycard-ui`: the graphical editor
- `greycard-cli`: command-line tool
- `greycard-bench`: benchmark

### Principles

1. **New feature = new file.** My own functionality goes in its own Rust module and its own
   `.slint` component. Suggested naming: `fork_*.rs`, `fork_*.slint`, or a
   `fork/` subfolder within the given crate.
2. **Only thin wiring goes into upstream files:** a `mod`/`use`/`import` line,
   a button or a callback call. Mark every such change with a
   `// [fork]` comment so it is immediately recognizable during a rebase.
3. **Do not format or refactor upstream code.** Do not run `cargo fmt` or
   any other automatic rearrangement on files the feature has nothing to do with.
   Do not rename or move anything from upstream. Every unnecessary diff line can be a
   conflict at the next update.
4. **Only touch `greycard-core` if you must.** If it is necessary, prefer adding
   a new function or trait implementation over rewriting the existing one.
5. **Do not modify dependencies** (`Cargo.toml`, `Cargo.lock`) unless the feature really
   requires it. If a new crate is needed, say so in advance.

### UI / appearance

- Before changing a color, font size or spacing, check whether Slint has a
  central `global` (palette or theme) where these are defined.
  - **If there is one:** change it only there.
  - **If there is none:** do not rewrite values scattered across the files. Stop, and propose a
    central theme global, because that can also be offered as an upstream PR.
- For layout rearrangements, say in advance which upstream `.slint` files the change
  affects, and how large a diff it causes.

### Saved data

- Settings are in `settings.json`; per-image edits are in the `.gcd` sidecar file
  next to the RAW.
- Data saved by my own features goes **under a namespaced key** (e.g. `"fork": { ... }`)
  or **in a separate file**. Do not change the meaning or format of existing fields.
- The original (non-forked) build must also be able to read the files, and my own data
  must not be lost because of this, even if the format changes upstream.

---

## 3. Build-specific settings

- If the fork's version number or window title needs to show that this is my own build,
  that should also be a single, well-separated `[fork]` commit.

---

## 4. Sending changes back upstream

- If a feature is generally useful (not just personal taste), Claude should point out
  that it may be worth submitting as an upstream PR.
- In that case the feature should be made on a separate branch **started from upstream `master`**
  (not from the `custom` branch), without changes of personal taste.
- Whatever upstream merges, drop from the `custom` branch at the next rebase.

---

## 5. Checklist for Claude at the end of every task

- [ ] The change is on the `custom` branch (or a feature branch opened from it)
- [ ] New logic is in new (`fork_*`) files; upstream files contain only wiring marked `// [fork]`
- [ ] No unnecessary formatting or renaming diff in upstream files
- [ ] Saved data is namespaced, the existing format is unchanged
- [ ] `cargo build --release` succeeds
- [ ] The commit message has the `[fork]` prefix and is descriptive
- [ ] Summary: which upstream files changed, and by how many lines
  (this shows the future conflict risk)
