Chips can optionally feed into the oscilloscope view. Nothing breaks if you skip this - it's purely cosmetic. The wave_active and wave_extra descriptor fields covered in Descriptor Reference are also part of this system.

## What you need on the chip instance

Three fields:

```lua
self.wave_bufs   = {}
self.wave_labels = { "Ch1", "Ch2" }
self.wave_pos    = 0
```

`wave_bufs` is an array of ring buffers, one per channel you want to display. Each one is a plain Lua table of 256 numbers initialized to zero. `wave_labels` are the display names shown above each trace. `wave_pos` is the current write head.

Initialization looks like this:

```lua
local WAVE_SIZE = 256

self.wave_labels = { "L", "R" }
self.wave_pos    = 0
self.wave_bufs   = {}
for i = 1, 2 do
	local t = {}
	for j = 1, WAVE_SIZE do t[j] = 0 end
	self.wave_bufs[i] = t
end
```

## Writing samples

Inside your render loop, after computing each output sample, write the amplitude (normalized to −1..1) into the ring buffer:

```lua
local wp = self.wave_pos % WAVE_SIZE + 1
self.wave_bufs[1][wp] = left_sample  / 32767
self.wave_bufs[2][wp] = right_sample / 32767
self.wave_pos = wp
```

`wave_pos` advances by 1 each frame and wraps around. The display reads the whole buffer starting from `wave_pos + 1` so it always gets a continuous window of recent output.

## Per-channel active flags

If some channels can be silent and you don't want them drawn, use `wave_extra` in your descriptor to pass active flags:

```lua
wave_extra = function(chip)
	local active = {}
	for i = 1, 8 do
		active[i] = chip.channels[i - 1].enabled
	end
	return { active = active }
end,
```

The `active` table ends up on the snapshot object. Whether the UI actually uses it depends on the frontend - the `vgm/` library just passes it through.

## How snapshots work

`registry:waveform_snapshot()` is called once per rendered chunk. It walks the render list, checks for `wave_bufs` and `wave_labels` on each chip, copies the buffer contents, and returns a table of snapshot objects. If `wave_bufs` isn't present on a chip, it's skipped. The snapshot is passed to the main thread alongside the audio data. For context on how the render list is built, see [[Architecture]].