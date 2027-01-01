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
| D-31Dec.2 | 31 Dec | **Salsa reads six sensors on the cold gas: a pressure sensor and a temperature sensor on the tank, and one of each just before each of the two valves.** | Asked for by Radion on 31 December. The thrust depends on the pressure in front of the nozzles, and his model needs both numbers | 13 more pins: 63 of the chip's 82, and the last of its 16 analogue inputs, if the three pressure sensors are read as in [06-pt](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/06-pt). It also brings that circuit's 15 V supply, and three thermocouple chips ([07-tc](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/07-tc)) | The plan of 23 November: for the flight, one pressure sensor before the valve and one on the tank. The rest only for tests on the ground | Which sensors they are. The lab's PT5502s read 0 to 100 bar and the tank holds about 300, so the tank needs another one. At 20 bar theirs are good to ±0.8 bar. Radion says how close he needs, and which of the six fly |
| D-31Dec.1 | 31 Dec | **Salsa's processor is an STM32H743VIT6, 100 pins, on an MCU sheet of its own.** The sheet is drawn so that an STM32H723VGT6 fits too. The watchdog, VBAT, crystals, SWD and USB-C stay as on the shared [01-mcu](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/01-mcu) | Radion's control code comes from MATLAB, which works in doubles, and the STM32H563 only does singles in hardware. His file of 30 December takes about 24 s to simulate one firing on the H563, and under half a second on the H743 (calculated in an emulator, not run on a board). Yaw, pitch and TVC will need more. Anav is fine with a second chip family | A second set of drivers beside the H563's. Its own MCU sheet: 32 of the 100 pins differ from the H563's. Up to 0.55 A at 3.3 V when it's hot, against 0.14 A | The STM32H723VGT6: 550 MHz, three CAN ports instead of two and 0.43 A at most, but half the flash and about half the RAM (1 MB and 564 KB), and JLC had 54 on 22 December against 2,818. All 100 pins have the same names on both, and Salsa's 63 signals, the six sensors of D-31Dec.2 included, fit on pins that do the same job on both (ST's pin data), so the choice can wait for the order. Or stay on the H563 with the code in singles: about 1 s for the same file | Time Radion's own code on a Nucleo: H753ZI for the H743, H723ZG for the H723 |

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
