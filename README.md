# arcboard-stm32-mk2
![Render](images/header-v1.1.png)
Next iteration of the [STM32F405 mainboard](https://github.com/christrotter/arcboard-stm32).
## Changelog
### v1.1 - July 2026
- Fixed power plane issues (VDDA, VREF)
- Fixed crystal capacitor issues (12mhz/10pF crystal -> 12pF; 32khz/6pF crystal -> 6.8pF)
- Removed fancy DFU config entirely; just normal boot/reset buttons now
- Moved to 2 dual-row JST PHD connectors (*from 3 single-row JST PH connectors*)
- Moved SWD to a 2.0mm-pitch 5-pin header that includes reset
- Moved audio, boot, reset to the harness
- Moved to TPS22918DB power switching for: haptic, RGB_5V, amplifier, lcd
- Removed spare pins/pads
- Going solderless!
  - PCBA connectors
  - Replaced solder pad w. physical switch

### v1.0 - June 2026
- First iteration
- Could not boot QMK, probably due to bad crystal capacitor sizing, VDDA/VREF not being wired up

## Features
- STM32F407 w. 12mHz HSE crystal
- 60x60mm footprint
- **Two-layer** PCB & PCBA design for more affordable manufacturing
- **60-pin FFC connector** for [the bespoke FFC loom](https://github.com/christrotter/arcboard-mk22-ffc)
  - Connects: 3x encoders, 4x6 keywell & 5 thumb keys, dpad, 3x paddle buttons, LCD, indicator LED PCBs, PMW3360
- **onboard button** for reset(*momentary*) and boot(*hold*) (*remote output also*)
- 128mb external **flash** via SPI (16MB) ()
- DRV2605L **haptic** driver via I2C, with PWM trigger (LRA or ERM)
- PAM8302A 2.5w **amplifier & piezo** (*or outputs*)
- 32kHz LSE crystal & **VBAT** wiring (*via external 1.8-3.3v battery*)
- Both USB connections have **ESD & power protection**
- Designed for **remote-mount** USB ports and boot/reset button
- **Split hand** GPIO via solder jumper
- **VBUS detection** via GPIO
- RGB-5v and LCD-3.3v supplies through MOSFET w. GPIO triggers
- WS2812 signal **level-shifted** to 5v
- Optional outputs
  - I2C (via 2-pin header)
  - Debug (via 5-pin header)
  - Haptic
  - Amplifier out
  - Ground + RGB-5v + WS2812 chain (*continuing from main loom*) for adding more LEDs (*e.g. aesthetic, underglow, etc*)
  - **Limit switch** (pull-up) output

## Improvements
- 100-pin CPU package offers much more flexibility, more options when wiring up the board
- The only soldering required is for JST-PH connectors (*2.0mm pin spacing*)
- Smaller diode package and setup saves space, keeps us on two-layer
- Actually working DFU system this time (*bad LCD pcb caused problems*)
- Fixed a number of issues, including mysterious overheating caused by a poor quality Schottky diode (*and bad spec choice on my part*)
- Inkscape-designed back silkscreen

## Pin assignments

| Funcion | Pin |
|---|---|
| Audio | A4 & A5; shutdown A6; power C7 |
| Haptic | pwm D14; power C8 |
| RGB LED | TBD |
| VBUS detec | B15 |
| Split-hand  | B12 |
| Limit switch | C6 |
| RGB LEDs | WS2812 C9; power D1  |
| I2C | SCL B10; SDA B11 |
| SPI | Clock B3; MISO B4; MOSI B5  |
| LCD | CS C4; DC A7; Reset E9; Backlight pwm B1; power B14 |
| PMW | CS E8; motion D15  |
| Flash | CS B0  |
| LSE | Clock in C14; clock out C15  |
| USART Serial | TX A9; RX A10  |
| Rows | D3-D7, B6-B9, E0-E1  |
| Cols |  E10-E15 |

## QMK notes
- I'm using `ROW2COL` because the Cyboard pcb's are designed this way.

## PCB/PCBA cost
My costs (*excluding shipping/duties*) for getting the board made and assembled by JLC, to give you an idea of what this would cost to have built for you.
- v1.0 - ~C$230
- v1.1 - ~C$300

The price increase for v1.1 driven by a new power switching architecture and higher quality (*extended*) parts.

## Bill of Materials (BOM)

| Designator | Footprint | Quantity | Value | LCSC Part # |
|---|---|---:|---|---|
| C1, C10, C20, C23 | 0805 | 4 | 4.7uF | C1779 |
| C11, C12, C14, C17, C18, C19, C26, C28, C31, C32, C5, C7, C8, C9 | 0402 | 14 | 100nF | C1525 |
| C13, C2, C24, C27, C33, C4 | 0402 | 6 | 1uF | C52923 |
| C15, C30, C35, C37 | C0603 | 4 | CL10B105KA8NNNC | C29936 |
| C16, C21 | 0402 | 2 | 2.2uF | C12530 |
| C22 | C0603 | 1 | CC0603KRX7R9BB472 | C106218 |
| C25 | C0805 | 1 | GCM21BR70J106KE22L | C126230 |
| C29, C6 | C0402 | 2 | CL05C6R8CB5NNNC | C318598 |
| C3, C39 | C0402 | 2 | GCM1555C1H120FA16D | C393682 |
| C34, C36, C38 | C0603 | 3 | CC0603KRX7R9BB682 | C107097 |
| D1 | SMA_L4.3-W2.6-LS5.2-RD | 1 | SS34 | C8678 |
| D10, D2, D3, D6, D8, D9 | X1-DFN1006-2_L1.0-W0.6-RD | 6 | CDSQC4148-HF | C6341459 |
| D11, D5 | SOT-666-6_L1.6-W1.2-P0.50-LS1.6-BR | 2 | USBLC6-2P6 | C15999 |
| D4 | SOD-123FL_L2.8-W1.8-LS3.7-BI | 1 | SMF5_0CA_C364279 | C364279 |
| F2 | F1206 | 1 | 1206L150SLYR | C207037 |
| F3 | F1206 | 1 | MF-NSMF075-2 | C89653 |
| KEY1 | SW-SMD_SSSS811101 | 1 | SSSS811101 | C109335 |
| L1 | L0805 | 1 | MPZ2012S101AT000 | C15957 |
| MOSFET1 | SOT-23_L2.9-W1.3-P1.90-LS2.4-BR | 1 | AO3401A | C15127 |
| R1, R16, R21, R3 | R0603 | 4 | AC0603FR-07100KL | C116674 |
| R10 | 0402 | 1 | 5.1k | C25905 |
| R12, R14, R15, R17, R19, R5 | R0402 | 6 | ERJ-2RKF1002X | C191123 |
| R18, R22, R6, R9 | R0402 | 4 | RC0402FR-071KL | C106235 |
| R4, R7, R8 | R0402 | 3 | 0402WGF4701TCE | C25900 |
| U1 | SOT-23-5 | 1 | XC6210B332MR-G | C82942 |
| U10 | CONN-TH_S18B-PHDSS-LF-SN | 1 | S18B-PHDSS(LF)(SN) | C161671 |
| U11 | CRYSTAL-SMD_4P-L2.5-W2.0-BL-A | 1 | 2TJ412000HYGBC | C2149204 |
| U12, U16 | KEY-SMD_4P-L4.2-W3.2-P2.20-LS4.6 | 2 | SKRPACE010 | C139797 |
| U13 | CONN-TH_S8B-PHDSS-LF-SN | 1 | S8B-PHDSS(LF)(SN) | C161676 |
| U14 | SOIC-8_L5.3-W5.3-P1.27-LS8.0-BL | 1 | W25Q128JVSIQTR | C97521 |
| U15, U4, U7, U9 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BR | 4 | TPS22918DBVR | C131941 |
| U17 | CRYSTAL-SMD_L3.2-W1.5 | 1 | ABS07-120-32_768KHZ-T | C1985240 |
| U18 | SOT-563_L1.6-W1.2-P0.50-LS1.6-BR | 1 | SN74LVC1T45DRL | C352970 |
| U2 | LQFP-100_14x14mm_P0.5mm | 1 | STM32F407VGTx | C12345 |
| U3 | FPC-SMD_FH52-60S-0.5SH | 1 | FH52-60S-0_5SH | C224193 |
| U5 | VSSOP-10_L3.0-W3.0-P0.50-LS4.9-BL | 1 | DRV2605LDGSR | C527464 |
| U6 | MSOP-8_L3.0-W3.0-P0.65-LS5.0-BL | 1 | PAM8302AASCR | C113367 |

Total line items: 37  
Total component quantity: 89

## Renders

![Render](images/pcb-top-v1.1.png)

![Render](images/pcb-back-v1.1.png)

## PCB layout
![PCB Layout](images/pcb-layout-v1.1.png)

## Schematic
![Schematic](images/schematic-v1.1.png)
