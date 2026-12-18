---
type: Convention
title: Warcraft 3 brain conventions
description: Frontmatter fields, entry types and folder layout used for Warcraft 3 knowledge in this bundle.
tags: [conventions, warcraft-3]
generated: { by: claude-code/sonnet-5.5, at: 2026-12-18T00:00:00Z }
---

# Overview

This bundle holds the owner's Warcraft 3 knowledge: build orders, counters to opponent strategies, and strategy ideas that have not been tested yet. The owner always plays Night Elf, so `my_race` is not recorded on entries.

# Extra frontmatter fields

Warcraft 3 entries add these keys to the standard OKF frontmatter. Both are optional.

| Field | Values | Meaning |
|-------|--------|---------|
| `logged` | `YYYY-MM-DD` | Date the owner logged the thought. |
| `opponent_race` | `human`, `orc`, `undead`, `night-elf`, `random`, `any` | Race the entry applies against. Use a list, e.g. `[human, undead]`, for several. |

The game patch and game phase are deliberately not tracked.

# Types

The `type` field says what kind of entry it is. Types are not a fixed list: add a new one whenever an entry does not fit an existing one. Starting types:

- `Build Order`: a build the owner plays, with its variations.
- `Counter`: a known way to beat a specific opponent strategy.
- `Idea`: something the owner thinks should work but has not tested.

When an idea is tested, change its `type` (for example from `Idea` to `Counter`) and update the entry; do not move the file. This is separate from OKF `status` and `verified`.

# Folders

Folders are not a fixed taxonomy; add or rename them when it helps. Starting layout:

- `build-orders/`: the base Night Elf builds and their situational variations.
- `counters/`: how to beat specific opponent strategies, grouped by opponent race.
- `heroes/`, `units/`, `mechanics/`: reference knowledge such as creeping, upkeep and micro.
- `inbox/`: optional place for unstructured dumps, to be organized into concepts later.

Ideas live in the folder that matches their topic, with `type: Idea`, not in a separate folder.

# Working rules

- Only the owner confirms a concept. Do not add `verified` unless the owner explicitly confirms it.
- Keep raw thoughts faithful to what the owner said; do not present an `Idea` as established fact.
