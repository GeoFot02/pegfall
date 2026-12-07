# Evaluation: Pegfall (2026-12-07)

## 1. Verdict
**GO, with one sharpening change.** The genre is clearly in demand (a CrazyGames Plinko idle released May 2026 holds a 9.1 rating), but it is getting crowded, so Pegfall needs a twist that shows in a muted 3-second clip.

## 2. Core loop
Balls drop (auto or tap) → bounce through pegs → land in multiplier buckets → money → upgrades and new tracks → prestige for stars.

## 3. Scorecard
| Criterion | Score | Reason |
|---|---|---|
| Simplicity | 5 | Already built: one HTML file, no backend. |
| Content cost | 4 | Tracks are code-generated layouts; new ones are cheap. |
| Virality | 4 | Plinko chaos is satisfying muted, but looks like every other Plinko clip without a twist. |
| Monetization | 3 | Natural rewarded hook (Frenzy ×2) now exists; no IAP reason yet. |
| Competition gap | 2 | Several direct competitors on CrazyGames and Steam (see below). |
| Trend timing | 3 | Peaking: many Plinko incrementals released or announced in 2025–2026. |
| Creator fit | 5 | Pure code and systems, which is what Claude does well; no art budget needed. |
| **Total** | **26/35** | |

Distance to shippable MVP: about 3–7 days (balance pass, ad SDK, store page). Reusable parts: all code.

## 4. Comparables
| Title | Where | Date | Notes |
|---|---|---|---|
| Plinko Idle (Westeren Games) | CrazyGames | May 2026 | 9.1 rating, HTML5, idle + upgrades |
| PLINKO! | CrazyGames | Updated Jun 2026 | Buckets level up, skins, slots, invest tabs |
| Idle Gumball Machine | Steam | 2025 | Short (~2h) incremental; reviews praise the "dopamine" |
| Pachincro | Steam | Q1 2026 | 50+ upgrade skill tree, several modes, boss |
| PlinkIdle | Steam | 2026 | Pixel art, thematic stages, prestige, achievements |
| Plonkers | Steam | Aug 2026 | Plinko roguelike, 70 abilities, 500 skins |

## 5. Gaps to exploit
1. Most web versions are a single board with flat upgrades; few let the board itself change.
2. Short, finishable incrementals get praised on Steam ("wish it was longer" is a good complaint).
3. Web versions rarely chain effects visibly (splits, cascades), which is what makes clips shareable.

## 6. Sharpen
Make the board the upgrade: special pegs that change balls (multiplier pegs, splitter pegs that clone balls into chain reactions). This is now in v0.2. Next candidates: more peg types (bomb, portal, magnet), a skill tree, and a finishable "ending" for a Steam version.

## 7. Kill switch (to track after launch)
- CrazyGames basic launch: average playtime and D1 retention versus the platform's published benchmarks for the genre.
- galaxy.click / itch.io: rating and comment sentiment after 2 weeks.
- If playtime and retention sit well below comparable Plinko games after two balance updates, stop adding content and move on.

## 8. Assumptions and unknowns
- No creator profile was available; assumed solo developer, zero budget, building with Claude.
- Competitor review complaints were not read in depth; ratings and store pages only.
