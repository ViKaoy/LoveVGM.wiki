Two steps: write the chip file, register it. If you want the full breakdown of every descriptor field, that's in [[Descriptor Reference]]. For hooking into the oscilloscope view, see [[Waveform Display]].

## 1. Write the chip file

Drop it in `vgm/chips/`. The file needs to return a table that has a `descriptor` field on it - that's how the registry picks it up. Everything else is up to you.

The bare minimum that won't crash:

```lua
local MyChip = {}
MyChip.__index = MyChip

function MyChip.new(clock)
	local self = setmetatable({}, MyChip)
	self.clock = clock
	return self
end

function MyChip:write(reg, val)
end

function MyChip:render(buf, off, n)
	off = off or 0
	for i = 0, n - 1 do
		local li = (off + i) * 2
		buf[li]     = 0
		buf[li + 1] = 0
	end
end

MyChip.descriptor = {
	id          = "mychip",
	clock_field = "mychip_clock",
	gain        = 1.0,
	new = function(clock, hdr)
		return MyChip.new(clock)
	end,
	commands = {
		mychip = function(chip, reg, val)
			chip:write(reg, val)
		end,
	},
	render = function(chip, buf, off, n)
		chip:render(buf, off, n)
	end,
}

return MyChip
```

From here, fill in `write()` with your register handling and `render()` with the actual audio generation.

## 2. Register it

Add your module path to `CHIP_MODULES` in `registry.lua`:

```lua
local CHIP_MODULES = {
	"vgm.chips.ym2612",
	"vgm.chips.sn76489",
	"vgm.chips.rf5c164",
	"vgm.chips.pwm",
	"vgm.chips.mychip",
}
```

That's all the registry needs. It handles loading, instantiation, and wiring automatically.

## Finding your command name

VGM write commands map to name strings in the `CHIP_WRITE` table inside `commands.lua`. The full table is in [[Commands#Chip write names]]. Find your chip's command byte there to get the name string you need in `descriptor.commands`. If it's not listed, add it to `CHIP_WRITE`.

Some chips have two ports (two separate command bytes). Just add both names as separate entries in `commands`:

```lua
commands = {
	mychip_p0 = function(chip, reg, val) chip:write(0, reg, val) end,
	mychip_p1 = function(chip, reg, val) chip:write(1, reg, val) end,
}
```

## The clock value

The value passed to `new()` sometimes has flags packed into the high bits. Bit 30 (`0x40000000`) signals a second chip instance in dual-chip VGMs. If you need the actual clock frequency, mask it:

```lua
local actual_clock = bit.band(clock, 0x3FFFFFFF)
```

## Reference chips

In order of complexity, if you want something to read before writing your own:

- `sn76489.lua` - tone generator, no sample playback, clean and readable
- `rf5c164.lua` - PCM chip, shows data block handling and RAM writes
- `pwm.lua` + `stream_control.lua` - DAC stream system, more involved

For a broader picture of how chips fit into playback, see [[Architecture]].