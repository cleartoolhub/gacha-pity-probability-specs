# Gacha Pity Curves, Guarantee Rules & Recurring Income Baselines (6 Major Titles)

Machine-readable, leak-free mathematical rule specifications and **43 permanent recurring F2P/pass currency income baselines** (part of 150 live sources tracked on the web workbench) for **6 major live-service gacha games**: **Genshin Impact**, **Honkai: Star Rail**, **Zenless Zone Zero**, **Wuthering Waves**, **Arknights: Endfield**, and **Umamusume: Pretty Derby Global**.

> **Interactive Multi-Banner Monte Carlo Planner:** Need exact cumulative probability curves across consecutive banners, patch currency budgeting, active redeem codes, or multi-copy (C0-C6 / MLB) simulations? Use **[PullForge](https://gacha.cleartoolhub.com)** ([Technical Dossier](https://cleartoolhub.com/workbenches/pullforge/)).

## Why Static Rules & Recurring Baselines Only (Zero Ephemeral Noise)

This repository intentionally stores **only deterministic probability mechanics** (base rates, piecewise soft-pity slopes, hard pity caps, Capturing Radiance counters, 120-pull non-carrying featured guarantees, and 200-pull spark exchange rules) alongside **permanent recurring income structures** (daily/weekly/biweekly/monthly resets). Time-sensitive patch events and expiring redeem codes stay on the live web workbench so this dataset remains evergreen and cleanly verifiable.

## Dataset Inventory

| File | Records | Format | Contents |
| --- | :---: | :---: | --- |
| `data/pity-rules.json` | 6 | JSON | Full nested probability state-machine parameters for character & weapon/support banners across all 6 games |
| `data/banner-mechanics-flat.json` / `.csv` | 12 | JSON + CSV | Side-by-side tabular comparison of pull cost, base rates, soft/hard pity thresholds, pity carry rules, and special guarantees |
| `data/recurring-income-baselines.json` / `.csv` | 43 | JSON + CSV | Permanent daily, weekly, biweekly, and monthly F2P/endgame/pass currency reward structures across all 6 titles |

## Side-by-Side Mechanics Comparison

| Game | Banner | Pull Cost | Base Rate | Soft / Hard Pity | Featured Rate | Pity Carries | Special Guarantee |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Genshin Impact | character | 160 | 0.6% | 74 / 90 | 50% | Yes | Capturing Radiance (~55% effective) |
| Genshin Impact | weapon_or_support | 160 | 0.7% | 63 / 80 | 37.5% | Yes | 1 Fate Point / Featured Guarantee |
| Honkai: Star Rail | character | 160 | 0.6% | 74 / 90 | 50% | Yes | Standard 50/50 guarantee |
| Honkai: Star Rail | weapon_or_support | 160 | 0.8% | 66 / 80 | 75% | Yes | Standard guarantee |
| Zenless Zone Zero | character | 160 | 0.6% | 74 / 90 | 50% | Yes | Standard 50/50 guarantee |
| Zenless Zone Zero | weapon_or_support | 160 | 1% | 65 / 80 | 75% | Yes | Standard guarantee |
| Wuthering Waves | character | 160 | 0.8% | 66 / 80 | 50% | Yes | Standard 50/50 guarantee |
| Wuthering Waves | weapon_or_support | 160 | 0.8% | 66 / 80 | 100% | Yes | 100% Guaranteed Featured (No 50/50) |
| Arknights: Endfield | character | 500 | 0.8% | 66 / 80 | 50% | Yes | 120-pull spark (endfield_120_guarantee) |
| Arknights: Endfield | weapon_or_support | 500 | 4% | None / 40 | 25% | No | 80-pull spark (endfield_arsenal_80) |
| Umamusume: Pretty Derby Global | character | 150 | 3% | None / 200 | 25% | No | 200-pull spark (umamusume_spark_exchange) |
| Umamusume: Pretty Derby Global | weapon_or_support | 150 | 3% | None / 200 | 25% | No | 200-pull spark (umamusume_spark_exchange) |

## Quick Start

```bash
npm test
```

```javascript
import fs from 'node:fs';
const { records } = JSON.parse(fs.readFileSync('./data/pity-rules.json', 'utf8'));
for (const g of records) {
  console.log(g.name, 'hard pity:', g.characterBanner.hardPity, 'soft:', g.characterBanner.softPityStart);
}
```

## Disclaimer

This is an independent mathematical reference repository unaffiliated with HoYoverse, Kuro Games, Gryphline/Hypergryph, or Cygames. Always verify against current in-game published rate notices if a publisher updates banner rules in a major version release.

## Report a Rule Change

If a game officially modifies its pity cap, soft-pity curve, or weapon banner guarantee, open a **[Data Correction Issue](https://github.com/cleartoolhub/gacha-pity-probability-specs/issues/new/choose)** citing the official in-game announcement.

---
Maintained by **[ClearToolHub](https://cleartoolhub.com)** | Live Probability Planner: **[https://gacha.cleartoolhub.com](https://gacha.cleartoolhub.com)**
