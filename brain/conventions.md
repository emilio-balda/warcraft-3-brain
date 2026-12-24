---
type: Convention
title: Warcraft 3 brain conventions
description: Frontmatter fields, entry types and folder layout used for Warcraft 3 knowledge in this bundle.
tags: [conventions, warcraft-3]
generated: { by: claude-code/2.1.358, at: 2026-12-24T00:00:00Z }
---

# Overview

This bundle holds the owner's Warcraft 3 knowledge: build orders, counters to opponent strategies, and strategy ideas that have not been tested yet. The owner always plays Night Elf, so `my_race` is not recorded on entries.

# Extra frontmatter fields

Warcraft 3 entries add these keys to the standard OKF frontmatter. All are optional except where a rule below says otherwise.

| Field | Values | Meaning |
|-------|--------|---------|
| `logged` | `YYYY-MM-DD` | Date the owner logged the thought. |
| `opponent_race` | `human`, `orc`, `undead`, `night-elf`, `random`, `any` | Race the entry applies against. Use a list, e.g. `[human, undead]`, for several. |
| `immutable` | `true`, `false` | Guards the entry against routine maintenance. Absent means `false`. See [Immutable entries](#immutable-entries). |

The game patch and game phase are deliberately not tracked.

# Types

The `type` field says what kind of entry it is. Types are not a fixed list: add a new one whenever an entry does not fit an existing one. Starting types:

- `Build Order`: a build the owner plays, with its variations.
- `Opponent Strategy`: what an opponent does and wants to achieve, kept separate from the answers to it. Counters link to it, and it links to its counters.
- `Strategy Archetype`: a group of legitimate (non-cheese) opponent strategies that share the same game plan, such as the tier 2 push. It lists its member `Opponent Strategy` entries and links to the `Game Plan` that answers all of them.
- `Game Plan`: the owner's rough way of playing a legitimate (non-cheese) strategy or matchup, which has no hard counter and is won by playing better. Used where a `Counter` would not make sense.
- `Counter`: a known way to beat a specific opponent strategy.
- `Idea`: something the owner thinks should work but has not tested.
- `Experience`: something that happened to the owner in a specific game and that they did not know how to handle. Logged once as a chronological event, to be dealt with later.

When an idea is tested, change its `type` (for example from `Idea` to `Counter`) and update the entry; do not move the file. This is separate from OKF `status` and `verified`.

# Folders

Folders are not a fixed taxonomy; add or rename them when it helps. Starting layout:

- `build-orders/`: the base Night Elf builds and their situational variations.
- `opponent-strategies/`: descriptions of opponent strategies. They explain what the opponent does and wants, not how to beat it.
- `strategy-archetypes/`: groups of similar legitimate opponent strategies (Tier 2 Push, Tier 3 Push). Cheese strategies are not grouped; they get a counter.
- `game-plans/`: the owner's standard way of playing each matchup, such as the early game, unless a cheese is scouted.
- `counters/`: how to beat specific opponent strategies, grouped by opponent race. Each counter links to the strategy it answers.
- `experiences/`: the owner's logged game experiences, one entry per event. Always immutable.
- `heroes/`, `units/`, `mechanics/`: reference knowledge such as creeping, upkeep and micro.
- `inbox/`: optional place for unstructured dumps, to be organized into concepts later.

Ideas live in the folder that matches their topic, with `type: Idea`, not in a separate folder.

# Immutable entries

An entry with `immutable: true` is guaranteed not to change during routine maintenance (the daily and weekly passes).

- Always immutable: every `Build Order` entry and every entry under `experiences/`. Set `immutable: true` when creating one.
- Maintenance must not edit, reformat, merge, split, move, rename, deprecate or delete an immutable entry. That includes the body, frontmatter, `generated` and `tags`.
- Maintenance may still link to an immutable entry from other entries and list it in `index.md`. An `index.md` is generated and is not itself immutable.
- Only change an immutable entry when the owner explicitly asks for that change. Then edit only what they asked for.
- When a maintenance pass finds something wrong or outdated in an immutable entry, report it to the owner instead of fixing it.
- The owner may set `immutable: true` on any other entry to protect it.

# Experiences

Each file in `experiences/` records one event, so it is a chronological log and not a knowledge article. Use `type: Experience`, `immutable: true` and `logged: YYYY-MM-DD`, and add `opponent_race` when it is known. Keep the owner's own account of what happened and do not add advice or conclusions. When the owner later works out how to handle the situation, they record that in a separate `Counter`, `Game Plan` or `Idea` entry that links back to the experience.

An experience is pending until a `Counter` or `Game Plan` entry links to it. To list what is still unsolved, list the experiences that have no such link, and mention any untested `Idea` that already links to one.

# Working rules

- Only the owner confirms a concept. Do not add `verified` unless the owner explicitly confirms it.
- Keep opponent strategies and their counters in separate entries that cite each other. Extra material such as micro or late-game mechanics against a strategy goes in its own entry and links to both.
- Counters are only for cheese strategies: easy for the opponent to play, with a hard answer that wins every time once known. Legitimate strategies get a `Game Plan` instead.
- Every legitimate opponent strategy links to its `Strategy Archetype`, and the archetype links back to all its members and to the shared `Game Plan`. Put what is the same across the group on the archetype and game plan, and only what is specific to one strategy on its own entry.
- Respect the [immutable entries](#immutable-entries) rule in every maintenance pass.
- Keep raw thoughts faithful to what the owner said; do not present an `Idea` as established fact.
