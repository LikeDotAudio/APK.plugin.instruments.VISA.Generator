# Manual: Generator instruments

← [Manual and Artifacts](INDEX.md) · [Repo README](../../README.md)

## Purpose

This repository describes 24 function and arbitrary waveform generators for the APK.audio bench. It holds their panel, their records and their command specifications.

## Before you start

- You need a running APK.audio system with the VISA plugin.
- The function generator must be reachable over LAN, GPIB, USB or serial.
- Command tables in this family: 33210A, 33220A.

## Install and start

The family is data. You do not start it on its own.

1. Clone the parent repository with its submodules.
2. Keep this folder at `INSTRUMENT.Generator/` below the parent.
3. Start the APK.audio stacks that copy the instrument library.
4. Open the OS in a browser.

The node image and the OS API image hold a copy of the library. A change shows only after you build those images again.

## Operate

1. Find the generator in the OS Instruments tab.
2. Open its touch panel.
3. Select the waveform with the WAVEFORM dial.
4. Set the frequency with the control or with a preset button.
5. Set the amplitude and the offset.
6. Check the OUTPUT LOAD setting before you read the amplitude.

> **CAUTION:** Check the load on the output before you switch the output on.

7. Push OUTPUT to switch the output on.
8. Push READ SETTINGS to read the state back from the generator.

## Screen description

The tabs are OUTPUT, OFFSETS, MODULATION and SYSTEM. Long tabs continue on a second or third page.

![The 33220A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.](../%F0%9F%93%B8Shots/panel-33220A.png)

*The 33220A panel template, drawn by the Touch Panel runner from its BIM part. The picture has no connected unit.*

![Also a template with no unit: the MODULATION tab of the 33220A panel.](../%F0%9F%93%B8Shots/panel-33220A-modulation.png)

*Also a template with no unit: the MODULATION tab of the 33220A panel.*

The red NO BUS mark and the TEMPLATE mark show that the page sends nothing.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The voltage at the load is double the set value | The amplitude figures are for 50 ohm, and the load is high impedance | Set OUTPUT LOAD to match the load |
| A modulation command returns -113 | The header lost its root path in a chained message | Use the current table; each statement starts at the root |
| A square or ramp frequency is clamped | The frequency range is the sine and square ceiling | Accept the lower limit that the instrument applies |
| The panel does not appear | The node holds an older copy of the library | Build the node image again |
| A new panel edit disappears | The panels are generated from the BIM library | Edit the BIM part, then run the panel generator |

## Limits

- Only the 33210A and 33220A have their own `.komand` tables.
- The 33210A range stops at 10 MHz; the 33220A range stops at 20 MHz.
- Commands borrowed by the other models are not proven on them.
