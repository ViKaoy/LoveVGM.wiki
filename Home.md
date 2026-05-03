LoveVGM is a VGM player for Löve2D, written in pure Lua. No external dependencies beyond what Löve ships with (LuaJIT, FFI, bit).

VGM files log register writes to real sound hardware, so playing them back means actually emulating the chips rather than decoding audio. This project covers the Sega side - Genesis, Master System, 32X, Mega CD. Other systems aren't planned.

Both `.vgm` and `.vgz` (gzip-compressed vgm) work.

## Pages

- [[Architecture]] - how the pieces connect
- [[Player API]] - creating and controlling a player instance
- [[Commands]] - the command step machine and its callbacks
- [[Adding a Chip]] - writing and registering a new chip emulator
- [[Descriptor Reference]] - every field in the chip descriptor table
- [[Waveform Display]] - hooking into the oscilloscope view

## The vgm/ folder

That's the actual library. Everything outside it (`main.lua`, the UI code) is just a frontend for this project and isn't something I'm actively cleaning up. If you want to use LoveVGM in your own project, `vgm/` is what you copy.

## Requirements

Löve2D 11.5 or the upcoming 12. Not tested on older versions.