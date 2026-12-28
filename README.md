CD1 is this game, i didn't test it with CD2 yet, you do need full RAM Mode.

## Features
- Native Nintendo Switch port (`REDriverNX.nro`) built with `libnx` and `SDL2`
- Hardware-accelerated OpenGL ES 3.2 rendering
- OpenAL Soft audio and full Joy-Con / Pro Controller support
- Built-in English frontend menus and HQ fonts

## Installation
Download `REDriverNX-v1.0.zip` from the [Releases](https://github.com/Dex793/REDriver2NX/) releases page.
Extract the `switch` folder onto the root of your Nintendo Switch SD card (`sdmc:/switch/REDriverNX/`).
Dump your own legally owned PS1 copy of **Driver 2 (CD1)** as a raw 2352-byte/sector `.bin` image.
Rename it to `DRIVER2.bin` and place it inside `sdmc:/switch/REDriverNX/DRIVER2.bin`.
Launch `REDriverNX` from the Homebrew Menu in **full RAM mode** (Title Override — hold `R` while launching any installed game, or use an NSP forwarder).

## Controls (Default)
- **Drive / Accelerate:** `A` (Cross)
- **Brake / Reverse:** `X` (Square)
- **Handbrake:** `B` (Circle)
- **Exit / Enter Car:** `Y` (Triangle)
- **Steer:** Left Stick or D-Pad
- **Pause:** `+` (Start)

## Building from Source
Requires `devkitPro` with `devkitA64`, `libnx`, `switch-sdl2`, `switch-openal-soft`, `switch-mesa`, and `switch-libjpeg-turbo`:

```bash
cd src_rebuild
make -f Makefile.switch
```

## Credits & Disclaimer
- **Nintendo Switch Port (`REDriver2NX`):** [DexRavestein (Dex793)](https://github.com/Dex793)
- **Original Decompilation (`REDRIVER2`):** OpenDriver2 contributors

This repository contains **no copyrighted game assets**. You must supply your own legally obtained copy of *Driver 2*.
