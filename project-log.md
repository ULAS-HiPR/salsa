# Project Log

Append-only; oldest to newest. Add a dated correction instead of rewriting an
earlier entry. Spelling and broken links may be corrected in place.

[`current-system.md`](current-system.md) is the canonical snapshot. This log
preserves how it changes.

## 22 November 2026: repository created

- Seán made this repository in ULAS-HiPR and asked for it to be set up the way
  Ogma2 is arranged.
- Seeded from the [Notion brief](https://app.notion.com/p/3e3cc5f72fe28132960ad0d28a1006ff) and Ogma2's decisions as of 22 Nov: purpose,
  what it must demonstrate, interfaces, external rules, the parts one person
  can own, and the open questions (as Open rows in `decisions.md`).
- Owner: Nooner (Seán Noone). Helpers: Anav, Richard.
- Discussion lives in the Salsa post in Discord's avionics-projects forum.

## 22 November 2026: Notion brief brought in line

- The Notion brief disagreed with Ogma2's decisions (see the entry above's
  seed). Fixed in Notion the same evening, so the "Known discrepancy" section
  leaves `current-system.md`.

## 22 November 2026: brought in line with Ogma2's later decisions

- Seán asked for every avionics brief to match the latest decisions. Checked
  the Notion brief and this repository against Ogma2's decisions up to
  D-22Nov.30 and fixed what had gone stale: USB-C stays at the av-bay, not the
  panel (D-21Nov.4); the arm-switch headers (D-21Nov.12); the umbilical's
  Churro end, J801 (D-22Nov.6); the PROP and ACT branches retry after a fault
  and limit at 19.4 A minimum (D-22Nov.4), whichever of these applies here.

## 28 December 2026: 2S straight from the pack, and new dates

- The page still said 6S through Churro. Since 14 December the ACT feed leaves the 2S actuator pack through its own
  fuse and Salsa's arm key, in the harness (Ogma2 D-14Dec.5, D-14Dec.10).
- Salsa's connector is sized for 40 A, for the lab's 80 W solenoids (Ogma2 D-28Dec.1).
- New open question: whether both solenoids can open at once (O-7).
- The timeline now matches the avionics page on Notion: schematics reviewed by 5 January, boards laid out by
  19 January, design review on 2 February, order on 15 February, boards in hand around 8 March.
