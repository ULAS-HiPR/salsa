# Salsa's MCU

The processor and what it needs to run: supplies, clocks, reset, debug and USB-C. One sheet, [mcu.kicad_sch](mcu.kicad_sch), in KiCad 10.

**Drawn by Claude on 1 January 2027, for Nooner to check. Nothing here is decided:** the chip is D-31Dec.1 and the six sensors D-31Dec.2, both proposed.

It isn't the shared [01-mcu](https://github.com/ULAS-HiPR/shared-circuits/tree/main/circuits/01-mcu) because 32 of the 100 pins are in another place on an STM32H7. The circuit round the chip is the same one.

## What to check

1. **Does every label have a job on your board?** If one doesn't, delete it and put a cross on the pin. Nothing else changes.
2. **Is a job missing?** 18 pins are spare.
3. **The valves, the path to neutral and what comes back from the servos are yours to design.** The sheet only keeps pins for them.

## The labels

54 signals, `+3V3`, `GND` and `NRST` leave the sheet. "In the chip" is the STM32H743's name for what the pin does; a dash is a plain on/off pin.

| Job | Label | Pin | Port | In the chip | Way | |
|---|---|---|---|---|---|---|
| **Fin servos and the lock** | `FIN1_PWM` | 63 | PC6 | TIM3_CH1 | out | Pulses, to 11-servo-out. On Ériú the four fins are the nose canards |
|  | `FIN2_PWM` | 64 | PC7 | TIM3_CH2 | out |  |
|  | `FIN3_PWM` | 65 | PC8 | TIM3_CH3 | out |  |
|  | `FIN4_PWM` | 66 | PC9 | TIM3_CH4 | out |  |
|  | `LOCK_PWM` | 67 | PA8 | TIM1_CH1 | out |  |
| **What comes back from the servos and the valves** | `FIN1_SENSE` | 30 | PA6 | ADC1_INP3 | in | Analogue. Position or current: your O-2 |
|  | `FIN2_SENSE` | 31 | PA7 | ADC1_INP7 | in |  |
|  | `FIN3_SENSE` | 32 | PC4 | ADC1_INP4 | in |  |
|  | `FIN4_SENSE` | 33 | PC5 | ADC1_INP8 | in |  |
|  | `LOCK_SENSE` | 17 | PC2_C | ADC3_INP0 | in |  |
|  | `RCS1_SENSE` | 34 | PB0 | ADC1_INP9 | in |  |
|  | `RCS2_SENSE` | 35 | PB1 | ADC1_INP5 | in |  |
| **Cold-gas valves** | `BOOST_EN` | 57 | PD10 | – | out | `RCS_SEL` picks the valve and `RCS_OPEN` opens it, as your O-7 proposes. `BOOST_EN` is there in case the valves need 24 V |
|  | `RCS_OPEN` | 61 | PD14 | TIM4_CH3 | out |  |
|  | `RCS_SEL` | 62 | PD15 | TIM4_CH4 | out |  |
| **Your hardware path to neutral** | `ACT_EN` | 40 | PE10 | – | out | Three pins kept for it. `ACT_EN`: the firmware allows movement. `ALIVE`: the control loop toggles it, so the path notices when the code hangs. `NEUTRAL_N`: low when the path is holding everything at neutral |
|  | `ALIVE` | 41 | PE11 | – | out |  |
|  | `NEUTRAL_N` | 42 | PE12 | EXTI12 | in |  |
| **Supplies, measured** | `BOOST_SENSE` | 29 | PA5 | ADC1_INP19 | in | `SERVO_SENSE` from 02-power-in. `BOOST_SENSE`: the 24 V, divided down |
|  | `SERVO_SENSE` | 18 | PC3_C | ADC3_INP1 | in |  |
| **Pressure, three sensors** | `PT1_SIG` | 15 | PC0 | ADC1_INP10 | in | From 06-pt and 04-loop-supply. All on ADC1, because `VREF_3V0` corrects the other six |
|  | `PT1_SUPPLY` | 16 | PC1 | ADC1_INP11 | in |  |
|  | `PT2_SIG` | 22 | PA0 | ADC1_INP16 | in |  |
|  | `PT2_SUPPLY` | 23 | PA1 | ADC1_INP17 | in |  |
|  | `PT3_SIG` | 24 | PA2 | ADC1_INP14 | in |  |
|  | `PT3_SUPPLY` | 25 | PA3 | ADC1_INP15 | in |  |
|  | `VREF_3V0` | 28 | PA4 | ADC1_INP18 | in |  |
| **Temperature, three thermocouples** | `TC1_CS` | 77 | PA15 | – | out | To 07-tc, one chip select each |
|  | `TC2_CS` | 83 | PD2 | – | out |  |
|  | `TC3_CS` | 84 | PD3 | – | out |  |
|  | `TC_MISO` | 79 | PC11 | SPI3_MISO | in |  |
|  | `TC_MOSI` | 80 | PC12 | SPI3_MOSI | out |  |
|  | `TC_SCK` | 78 | PC10 | SPI3_SCK | out |  |
| **IMU** | `IMU_CS` | 51 | PB12 | – | out | SPI, alone on its bus |
|  | `IMU_INT` | 55 | PD8 | EXTI8 | in |  |
|  | `IMU_MISO` | 53 | PB14 | SPI2_MISO | in |  |
|  | `IMU_MOSI` | 54 | PB15 | SPI2_MOSI | out |  |
|  | `IMU_SCK` | 52 | PB13 | SPI2_SCK | out |  |
| **Magnetometer** | `MAG_INT` | 97 | PE0 | EXTI0 | in | I²C. Its pull-ups go on its own sheet |
|  | `MAG_SCL` | 95 | PB8 | I2C1_SCL | out |  |
|  | `MAG_SDA` | 96 | PB9 | I2C1_SDA | both |  |
| **Flash memory for the log** | `FLASH_CLK` | 36 | PB2 | QUADSPI_CLK | out | Four data lines, as on Burrito |
|  | `FLASH_IO0` | 58 | PD11 | QUADSPI_BK1_IO0 | both |  |
|  | `FLASH_IO1` | 59 | PD12 | QUADSPI_BK1_IO1 | both |  |
|  | `FLASH_IO2` | 1 | PE2 | QUADSPI_BK1_IO2 | both |  |
|  | `FLASH_IO3` | 60 | PD13 | QUADSPI_BK1_IO3 | both |  |
|  | `FLASH_NCS` | 46 | PB10 | QUADSPI_BK1_NCS | out |  |
| **CAN to Burrito** | `CAN_RX` | 81 | PD0 | FDCAN1_RX | in | To 05-can. The same pins as Burrito's own first bus |
|  | `CAN_STB` | 85 | PD4 | – | out |  |
|  | `CAN_TX` | 82 | PD1 | FDCAN1_TX | out |  |
| **LEDs, and a pin to time the code** | `LED_ACTIVE` | 3 | PE4 | – | out | The LEDs and their resistors go on your main sheet. `TP_STROBE` goes to a yellow loop (09-test-points) |
|  | `LED_FAULT` | 4 | PE5 | – | out |  |
|  | `LED_STATUS` | 2 | PE3 | – | out |  |
|  | `TP_STROBE` | 45 | PE15 | – | out |  |

`NRST` goes out so that a part outside the chip can reset it. The watchdog is the one inside the chip, like the other boards (Ogma2's [D-30Dec.4](https://github.com/ULAS-HiPR/Ogma2/blob/main/decisions.md)).

## Rules for the sheets round it

- **All 16 analogue inputs take 3.6 V at most, and 4.0 V in a fault.** Nine of them sit on pins that never take more: `LOCK_SENSE` (PC2_C), `SERVO_SENSE` (PC3_C), `VREF_3V0` (PA4), `BOOST_SENSE` (PA5), `FIN2_SENSE` (PA7), `FIN3_SENSE` (PC4), `FIN4_SENSE` (PC5), `RCS1_SENSE` (PB0) and `RCS2_SENSE` (PB1). PB0 and PB1 swap between the two chips, so both count. The other seven, `FIN1_SENSE` (PA6) and the six `PT` pins, take 5 V as digital pins, but not while the ADC uses them (AN4899, section 5.2.2; DS12110 table 109, note 5).
- **06-pt isn't ready for this chip.** When its return wire touches 8.4 V it lets `PT_SIG` reach about 4 V, and 4.2 V at worst (calculated). It needs a lower clamp first, such as the Schottky diode ST suggests (AN4899, section 5.3.6). Ask Serafina.
- **The digital pins here take 5 V while the board is powered,** and 4.0 V while it isn't.
- **No clamp may push current into an analogue input.** PA4 and PA5 take none at all, in either direction, so they have `VREF_3V0` and `BOOST_SENSE`, two signals that never leave the board: don't swap a cable's signal onto them. On PA0, PA1, PC2_C and PC3_C (`PT2_SIG`, `PT2_SUPPLY`, `LOCK_SENSE`, `SERVO_SENSE`) any current at all can upset the chip or its readings (DS12110 table 146, DS13313 table 50).
- **At reset every output floats, except `TC1_CS`** (PA15), which the chip pulls up. Each sheet holds the line it gets in its safe state: `RCS_OPEN`, `BOOST_EN` and `ACT_EN` low, the servo pulses off, the chip selects high.
- **`ALIVE` is toggled by the control loop, never by a timer.** A timer keeps running when the code hangs.
- `RCS_OPEN` and `RCS_SEL` are two channels of one timer. If you'd rather give each valve its own line, the same two pins do it.

## Spare pins

PE6 (5), PC13 (7), PE7 (37), PE8 (38), PE9 (39), PE13 (43), PE14 (44), PB11 (47), PD9 (56), PA10 (69), PD5 (86), PD6 (87), PD7 (88), PB4 (90), PB5 (91), PB6 (92), PB7 (93), PE1 (98). PD5 and PD6 make a serial port, PB5 and PB6 a second CAN port. PE7, PE8 and PE9 take 3.6 V at most.

## If it's the STM32H723

The same pads, and every pin used here does the same job. Three things change in the firmware: the flash runs from OCTOSPI instead of QUADSPI, the USB block is OTG_HS in full-speed mode, and ADC3 has 12 bits instead of 16 (`LOCK_SENSE` and `SERVO_SENSE`).

## Parts

| Ref | Part | Why | JLC |
|---|---|---|---|
| U1 | STM32H743VIT6 | The chip | C114409 |
| C1–C5 | 100 nF | One at each VDD pin | C307331 |
| C6 | 100 nF | At VBAT, which goes straight to 3.3 V: no battery here (Ogma2's D-30Dec.5) | C307331 |
| C7 | 4.7 µF | One for the whole chip | C22399629 |
| C8, C9 | 2.2 µF | One at each VCAP pin, joined. That's the chip's own core supply, never 3.3 V | C99228 |
| R1 | 0 Ω | Joins VDDA to 3.3 V. A ferrite fits, if the readings turn out noisy | C21189 |
| C10–C13 | 1 µF and 100 nF, twice | At VDDA and at VREF+ | C59302, C307331 |
| Y1, C14, C15 | 16 MHz, 15 pF | The main clock. Trim the capacitors on the first board | C2449898, C1548 |
| Y2, C16, C17 | 32.768 kHz, 9.1 pF | See below | C276424, C526972 |
| J1 | TC2030-NL | Debug cable. The pins of Burrito's comms side, SWO on 6 | no part |
| C18 | 100 nF | At NRST. The pull-up is inside the chip | C307331 |
| R2, TP1 | 10 kΩ and a pad | BOOT0 low. Join the pad to 3.3 V at power-up for the USB bootloader | C25744 |
| J2, D1 | USB4105-GF-A, USBLC6-2SC6 | USB-C, data only, and its protection. No resistors in the data lines: ST says its chips already have them inside. Burrito has 22 Ω there | C3020560, C2827654 |
| R3, R4 | 5.1 kΩ | One on each CC contact, so the laptop sees a device | C23186 |
| C19, C20 | 100 nF | On the laptop's 5 V | C307331 |
| R5, R6 | 15 kΩ, 20 kΩ | Tell the chip a laptop is there: 5 V becomes 2.9 V. The firmware reads it as a plain input, with the USB block's own VBUS sensing off (AN4879) | C326733, C49196669 |

The library is `hipr-salsa-mcu`, in `lib/`. The four footprints are Burrito's; the chip's is KiCad's own.

## Open

- **Y2 may have no job.** It keeps time while the board is off, and without a battery nothing is kept. The watchdog has its own clock, and USB runs from the 16 MHz one. If it stays, the firmware sets its drive to medium-high: it needs about 0.8 µA/V, and medium-low gives 0.75. The same question is open for the shared 01-mcu: leave it off both or keep it on both.

## How we'll know it works

1. First power-up, before any firmware: 3.3 V at the five VDD pins, and about 1.0 V at VCAP.
2. The debugger connects and reads the chip's ID: 0x450 for the 743, 0x483 for the 723.
3. The 16 MHz clock starts cold and warm, 20 times out of 20.
4. A laptop sees the USB port. With the BOOT0 pad at 3.3 V at power-up, it sees ST's bootloader.
5. Each output moves the right thing, one at a time, with its own sheet fitted. Each input reads what was put on it.
6. Hang the code on purpose: `ALIVE` stops at once, and the watchdog resets the chip.

## Checked on 1 January 2027

- KiCad's electrical check: 0 errors, on a test board round the sheet (KiCad 9.0.8, from a converted copy). Not opened in KiCad 10 yet.
- KiCad's own netlist against the plan: all 100 pins and 21 nets.
- Every function against ST's pin data, on both chips (its CubeMX files, as the modm project publishes them).
- The capacitors against ST's advice: [AN4938](https://www.st.com/resource/en/application_note/an4938-getting-started-with-stm32h74xig-and-stm32h75xig-mcu-hardware-development-stmicroelectronics.pdf) rev 7 (sections 2.2 and 7.4) for the 743, AN5419 rev 3 (table 2) for the 723.
- The 16 MHz crystal needs 0.73 mA/V to start, and both chips allow 1.5 (DS12110 table 131, DS13313 table 33). It's Burrito's crystal and Burrito's sum.
- 100 nF at NRST is what ST draws for both chips. USB needs no series resistors ([AN4879](https://www.st.com/resource/en/application_note/an4879-introduction-to-usb-hardware-and-pcb-guidelines-using-stm32-mcus-stmicroelectronics.html), questions and answers).
- What each pin can take: ST's datasheets, DS12110 rev 11 for the 743 (tables 9, 109, 110, 112 and 146) and DS13313 rev 3 for the 723 (tables 7, 9, 10, 12 and 50). For a pin the ADC uses: [AN4899](https://www.st.com/resource/en/application_note/an4899-stm32-gpio-configuration-for-hardware-settings-and-lowpower-consumption-stmicroelectronics.pdf) rev 4 (sections 5.2.2 and 5.3.6).
- Nothing is built.
