# Clessidra

A real-time granular sampler for stretching, freezing and slicing time, for the Synthux Simple Touch 2.

<img src="faceplate/clessidra-faceplate.png" alt="Clessidra faceplate" width="400"/>

[Website](https://francescodimaggio.nl/clessidra/) • [Controls](https://francescodimaggio.nl/clessidra/controls/) • [Manual](https://francescodimaggio.nl/clessidra/clessidra-manual.pdf) • [YouTube](https://www.youtube.com/playlist?list=PLet_6OMIyPXI) • [Feedback](https://francescodimaggio.nl/clessidra/feedback/)

## Install

Download the [latest firmware](https://github.com/francesco-di-maggio/clessidra/releases/latest/download/clessidra.bin) and flash it with the [Daisy Web Programmer](https://flash.daisy.audio/). No bootloader needed.

## Controls

| Control | Function | P11 held |
|---|---|---|
| S36 | Speed 0–4×, stops at ¼ ½ 1 2 4 | Mix: dry to wet |
| S37 | Density 0–320/s, stops at 1 5 20 80 | Jitter: regular to random |
| S30 | Position: where the loop starts | Filter: low-pass / off / high-pass |
| S35 | Length: a share of the rest | Reverb |
| S31 | Spray: scattered round the playhead | Spread: each grain's pan |
| S32 | Size: 5 ms – 2 s, 100 ms at the centre | Grit: random size |
| S33 | Shape: square, decay, bell, reverse | Flux: random shape |
| S34 | Pitch ±24 semitones, musical stops | Shimmer: up free, down octaves |
| S09 | Forward / freeze / reverse | |
| S07 | End: loop / turn over / once | |
| P10 | Record. Tap: the last 8 s. Hold: up to 30 s | Listen: the input alone. Let go of P11: record |
| P11 | Hold: the second layer | |
| P00 | Stop: light slows, firm halts | |
| P01 | Reset: both layers to defaults | |
| P02 | Trigger: the loop from its start | |
| P03–P09 | Slices: hold, firmer is louder | |

## Build

Needs the [Daisy Toolchain](https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment).

```shell
git clone --recurse-submodules https://github.com/francesco-di-maggio/clessidra.git
cd clessidra
make libs
make
```

Hold BOOT, press and release RESET, release BOOT, then:

```shell
make program-dfu
```
