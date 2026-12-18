---
type: Convention
title: Warcraft 3 brain conventions
description: Frontmatter fields and folder layout used for Warcraft 3 knowledge in this bundle.
tags: [conventions, warcraft-3]
generated: { by: claude-code/sonnet-5.5, at: 2026-12-18T00:00:00Z }
---

# Overview

This bundle holds the owner's Warcraft 3 knowledge: build orders, counters to opponent strategies, and strategy ideas that have not been tested yet. The owner always plays Night Elf, so `my_race` is not recorded on entries.

# Extra frontmatter fields

Warcraft 3 entries add these keys to the standard OKF frontmatter.

| Field | Values | Meaning |
|-------|--------|---------|
| `logged` | `YYYY-MM-DD` | Date the owner logged the thought. |
| `opponent_race` | `human`, `orc`, `undead`, `night-elf`, `random`, `any` | Race the entry applies against. Use a list, e.g. `[human, undead]`, for several. |
| `confidence` | `idea`, `testing`, `confirmed`, `refuted` | How well the owner has validated it. Separate from OKF `status` and `verified`. |
| `phase` | `early`, `mid`, `late`, `any` | Game phase the entry applies to. |
| `map` | free text | Optional. Only when the entry depends on a map. |

The game patch is deliberately not tracked.

# Folders

Folders are not a fixed taxonomy; add or rename them when it helps. Starting layout:

- `build-orders/`: the base Night Elf build and its situational variations.
- `counters/`: how to beat specific opponent strategies, grouped by opponent race.
- `heroes/`, `units/`, `mechanics/`: reference knowledge such as creeping, upkeep and micro.
- `ideas/`: theories not yet tested. When one is tested, update the same entry and change `confidence`.
- `inbox/`: optional place for unstructured dumps, to be organized into concepts later.

# Working rules

- Only the owner confirms a concept. Do not add `verified` unless the owner explicitly confirms it.
- Keep raw thoughts faithful to what the owner said; do not present an `idea` as established fact.
