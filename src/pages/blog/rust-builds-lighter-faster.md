---
layout: ../../layouts/PostLayout.astro
title: "Make Rust Builds Lighter and Faster"
pubDate: 2026-11-26
description: "How I reclaimed ~40 GiB of Rust build artifacts, slimmed down debuginfo in dev builds, and set up a shared cargo cache."
author: "Oussama Bernou"
tags: ["Rust", "Cargo", "developer tooling"]
---

i had 40gb of rust build junk. here's everything that got it back

my `/home` was at 96% with 19gb free, so i had an agent audit my disk. rust alone was about 40gb of build artifacts, mostly `target/` folders in git worktrees of some of my rust projects. and recently a lot of devs on X are complaining about the same issue, so here's how to reduce dev builds disk usage, make them slightly faster, and get your space back.

| where it was | size |
| --- | --- |
| 12 target/ folders | 35.4 GiB |
| old toolchains | 2.8 GiB |
| ~/.cargo | 1.75 GiB |
| total | ~40 GiB |

one project was ~20gb by itself, and most of the rest was dead repos and old worktrees i forgot about.

## Make future builds lighter and faster

### Easiest win: cut debug info in dev builds

by default, dev builds carry full debug info, and most of it you never use. cargo tried making dev builds default to `debug = "line-tables-only"`, but on Nov 24, 2026 the team held it back to nightly only. so on stable you still have to set it yourself.

add this to `~/.cargo/config.toml` so it applies to every project:

```toml
# your crates keep line tables (file + line in backtraces)
[profile.dev]
debug = "line-tables-only"

# dependencies from crates.io and git get no debuginfo at all
[profile.dev.package."*"]
debug = false
```

you keep file and line numbers in panics and backtraces, and you get a smaller `target/` and faster builds. when you actually need a debugger, tell your agent to build with `CARGO_PROFILE_DEV_DEBUG=2`.

### mr boxington: kinda all in one solution

mr boxington (mbx) is a cargo and rustc wrapper by [@jdxcode](https://x.com/jdxcode), the creator and maintainer of mise. it puts one shared, content-addressed build cache in front of every cargo build on your machine.

- reuses builds across worktrees, building one warms the next. in its benchmark an empty `target/` restored 354 of 354 compilations in 1.3s
- cleans up after itself: it deletes target dirs whose checkout is gone or that weren't used for 30 days, then the oldest ones while you're over your disk budget
- has a scheduler for parallel builds so they don't fight over the shared cache. six builds share one pool of compilers, so a crate two of them need only compiles once (32 compilers at peak with it on, 162 with it off)
- you keep typing `cargo build`, with no daemon running
- has a nice tui

it can't run alongside `sccache`, since both use `RUSTC_WRAPPER`. and your first build still costs full price, the cache pays off from the second one.

```bash
cargo install mbx --locked
mbx setup
```

if you use mise, install it with this command instead:

```bash
mise use --global --tool-option mr_boxington=true rust mr-boxington
```

check the docs for more info: [mr-boxington.jdx.dev](https://mr-boxington.jdx.dev)

## Recover space occupied by older builds

I recommend to just ask an agent to make a script for that. if you'll be using boxington then you'll have to do this only one time, otherwise it's better to make a cron job or automation to clean target folders periodically, depending on how fast you notice them filling your disk.

here's what my cleanup found:

- `cargo clean` in one big project: 34,323 files, ~20gb
- 5 dead repos and worktrees: ~7gb (one of them 4.1gb alone)
- a tauri app's `src-tauri/target`: 2.5gb
- stale agent worktrees, a few hundred mb each, they add up

| /home | before | after |
| --- | --- | --- |
| free | 19 GB | 37 GB |

If you're on btrfs with snapper, snapshots can pin deleted files so `df` won't move right away. my `/home` isn't snapshotted so wins showed right away.

there is also a cli if you want to do it interactively. it's not well known, i had an agent vet it and it looks safe, but still check what it found before deleting:

```bash
npx cruftkill -p rust
```
