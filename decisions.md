# Salsa decisions

One row per decision, newest first. **Decided** rows override older text
anywhere in this repository. **Proposed** rows wait for the owner. **Open**
rows need an answer and someone to give it. **Replaced** rows are kept so old
references still resolve. Only Nooner (Seán Noone) moves a row to Decided.

IDs: `D-<day><month>.<n>`, as in Ogma2 (D-2Dec.1 is the first decision of
2 December).

Decisions about the core that bind Salsa live in [Ogma2's decisions](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md);
[current-system.md](current-system.md) lists them.

## Decided

| ID | Date | Decision | Why | Still to check |
| --- | --- | --- | --- | --- |

## Proposed

| ID | Date | Proposal | Why | Downside | Alternative | Smallest test |
| --- | --- | --- | --- | --- | --- | --- |

## Open

| ID | Question | Who answers | Note |
| --- | --- | --- | --- |
| O-1 | LV-0690: does roll control need two fully redundant sets? The officials' answer in writing decides one board or two | Jay |  |
| O-2 | Servo position: the servo's own feedback, Hall-effect sensors, or current | Alex, Anav |  |
| O-3 | The stale timeout, and when Active ends | Nooner |  |
| O-4 | Loads and the loop; what the magnetometer must deliver | Radion |  |
| O-5 | The quantum magnetometer payload sits close by | Arnav |  |
| O-6 | The drogue joint must sit above the module | James |  |
| O-7 | Can both RCS solenoids open at once? The pipes allow it, and nothing on Salsa stops it yet | Nooner | Proposed: one at a time, held by hardware. One line picks the valve, one opens it, and a logic gate joins them. The feed then peaks at 27 A instead of 38 A, and the boost is half the size (Ogma2 D-28Dec.1). Radion says whether the loop ever needs both |

## Replaced

| ID | Was | Replaced by |
| --- | --- | --- |
