---
icon: material/sine-wave
description: The R2's 40 MHz reference was disturbed whenever nothing was plugged into 10M_IN. What that looked like, the fix (patch 0025), and how to lock to a 10 MHz source.
---

# The R2's reference clock

**In short:** on an R2 with nothing plugged into `10M_IN`, the FPGA design up to
release v0.3 disturbs the board's 40 MHz reference, and with it every frequency
the radio makes. Patch `0025` lets the oscillator run free instead. It is in
this repository's patch series from 2026-12-03 and **not yet in a release**: to
have it today, [build the FPGA design](build/build-from-source.md#1-the-fpga-design)
and [flash `BOOT.bin`](build/flash-your-build.md).

The R1 is not affected: its reference is a free-running oscillator with no PLL.

## What was wrong

The R2 has an ADF4001 PLL between the `10M_IN` socket and its 40 MHz
oscillator. The FPGA programs it once at power-up to lock the oscillator to
10 MHz (R = 1, N = 4, charge pump active). Nothing checks that a 10 MHz signal
is there. Without one the loop has no reference to compare with, and its
charge pump keeps pushing the oscillator's control voltage about.

Every local oscillator and sample clock in the AD9361 is derived from that
40 MHz, so the error scales with the carrier:

| Carrier | Frequency noise between an R1 and the R2, in 0.1 ms steps |
|---|---|
| 150 MHz | about 90 Hz rms, dips to -1 kHz |
| 2.4 GHz | about 1.3 kHz rms, jumps of ±5 kHz, a dip every 22 ms |

![Two traces of a carrier's frequency at 2.4 GHz over 200 ms, on the same scale. Before the fix the frequency wanders by about a kilohertz and jumps by up to five kilohertz roughly every 22 milliseconds; after the fix the trace is a flat line.](img/r2-reference-clock-light.svg#only-light)
![Two traces of a carrier's frequency at 2.4 GHz over 200 ms, on the same scale. Before the fix the frequency wanders by about a kilohertz and jumps by up to five kilohertz roughly every 22 milliseconds; after the fix the trace is a flat line.](img/r2-reference-clock-dark.svg#only-dark)

### How you would notice

- A carrier from another board (or to one) is unsteady: a narrowband signal
  smears, and a constellation spins or tears however good the signal level is.
- Coherent modulation between an R2 and anything else fails at 2.4 GHz and
  above, and is marginal lower down.
- **A single R2 looping its own transmitter into its own receiver looks
  perfect.** Both synthesisers follow the same reference, so the error cancels.
  That is why the board's own self-test does not show it.

## The fix

Patch [`0025-r2-reference-runs-free-without-10m-in.patch`](https://github.com/matsvandamme/plutosky-r2-fpga-devkit/blob/main/firmware/revs/r2/patches/0025-r2-reference-runs-free-without-10m-in.patch)
sets the ADF4001's charge pump to three-state. The PLL then leaves the
oscillator alone and it runs free, like the R1's.

| At 2.4 GHz, R2 sending to an R1 over a cable | Before | After |
|---|---|---|
| Frequency noise, 0.1 ms steps | about 1.3 kHz rms | 5 Hz rms |
| Largest excursion | ±5 kHz | ±30 Hz |
| Offset between the two boards | - | 0.16 ppm |

Measured on one R2 and one R1 on 2026-12-03, design built with Vivado 2022.2.
The "before" recording was made the day before with the R1 sending and at a
different sample rate, so read its figures as approximate; the difference is
far larger than that uncertainty.

!!! note "What is not measured"
    How far a free-running R2 sits from 40 MHz in absolute terms (only its
    distance from one R1 is known), how that moves with temperature, and
    whether other R2s behave the same. One board, one day.

## Does my board have it?

There is no register to read: the FPGA writes to the ADF4001 and nothing reads
it back. What tells you is which design the board booted:

| The board runs | Reference |
|---|---|
| the vendor's firmware, or this repository's releases up to v0.3 | PLL active: disturbed unless 10 MHz is connected |
| a design built from this repository after patch `0025` (2026-12-03) | free-running |

## Using a 10 MHz reference

With a real 10 MHz source on `10M_IN` you want the PLL back on. That is a
build-time setting for now:

1. In `firmware/src/hdl/projects/pluto/system_top.v`, give the instance the
   parameter: `ADF4001_init #(.LOCK_TO_10M(1)) ADF4001_INIT_U (`.
2. Delete the Vivado project and rebuild, as for any HDL change:
   [add your own logic to the FPGA](build/add-fpga-logic.md).

!!! warning "Locking to 10 MHz has not been tested here"
    `LOCK_TO_10M = 1` programs exactly what the vendor's design programs, but
    no 10 MHz source has been connected to this board. The level and waveform
    `10M_IN` expects are in the
    [vendor's schematic](https://github.com/OpenSourceSDRLab/PlutoSky-R2).
    A switch that can be changed on a running board does not exist yet.

## A second effect that looks similar, and is not the clock

After the fix a carrier at **150 MHz** still shows a regular wobble in level
and frequency, at a rate of four times the frequency offset between the two
boards (about 100 Hz for a 25 Hz offset). It is not the reference. The
AD9361's mixers also work on the harmonics of the local oscillator, so the
transmitter emits a copy of the signal at five times the carrier (750 MHz) and
the receiver converts it back on top of the wanted one, here 14 dB below it.
Retuning the receiver by 200 Hz moved the wobble by 800 Hz, which is what a
fifth harmonic does and a clock fault does not.

A low-pass filter in the cable, or a carrier high enough that the fifth
harmonic is out of range, removes it. At 2.4 GHz it is absent.
