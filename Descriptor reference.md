Every chip file must return a table with a `descriptor` field. The registry reads this at startup to know how to instantiate and hook up the chip. For a walkthrough of writing a chip from scratch, see [[Adding a Chip]].

---

### `id` _(string, required)_

Unique identifier for this chip. Used as a key in the registry's internal tables and in waveform snapshots. Lowercase, no spaces.

---

### `clock_field` _(string)_

Name of the header field that holds this chip's clock rate, e.g. `"sn76489_clock"` or `"rf5c164_clock"`. If the value in the header is zero, the chip is considered inactive and won't be instantiated at all.

Leave this out if your chip doesn't have a clock field in the VGM header, though that's an uncommon case.

---

### `gain` _(number)_

Linear volume scalar applied during mixing. The raw output of most chips would clip badly if mixed at full volume, so this is where you compensate. Most chips land between 0.15 and 0.65. Tune by ear.

---

### `new(clock, hdr)` _(function, required)_

Constructor. `clock` is the value from the header field named by `clock_field`. `hdr` is the full parsed header table in case you need anything else from it. Must return your chip instance.

This gets called once when playback starts, and again every time the player seeks (chips are fully reset on seek).

---

### `commands` _(table)_

Maps VGM command name strings to handler functions. When the command parser hits a chip write, it calls `on_chip_write(name, reg, val)`, and the registry forwards that to whichever handler matches `name`.

```lua
commands = {
	sn76489 = function(chip, reg, val)
		chip:write(val)
	end,
}
```

The handler receives the chip instance as the first argument, then `reg` and `val`. Command names come from the `CHIP_WRITE` table in `commands.lua`.

---

### `events` _(table)_

Same idea as `commands` but for non-write events. You only need the ones your chip actually uses.

|Event|Arguments|When it fires|
|---|---|---|
|`on_data_block`|`block_type, ptr, len`|A `0x67` data block command|
|`on_pcm_ram_write`|`chip_type, read_off, write_off, size`|A `0x68` PCM RAM write|
|`on_dac_setup_chip`|`sid, chip_type, port, command`|`0x90` stream chip setup|
|`on_dac_setup_data`|`sid, bank_id, step_size, step_base`|`0x91` stream data setup|
|`on_dac_setup_freq`|`sid, frequency`|`0x92` stream frequency|
|`on_dac_start`|`sid, data_start, length_mode, data_length`|`0x93` start stream|
|`on_dac_stop`|`sid`|`0x94` stop stream|
|`on_dac_start_fast`|`sid, block_id, flags`|`0x95` start stream (fast)|

`ptr` in `on_data_block` is a raw FFI pointer into the VGM data. Don't hold onto it past the callback.

---

### `render(chip, buf, off, n)` _(function, required)_

Called every chunk to fill audio output. `buf` is a LuaJIT `int16_t` array, `off` is the starting frame index, `n` is the number of frames to fill. Stereo interleaved, so frame `i` goes at indices `(off + i) * 2` (left) and `(off + i) * 2 + 1` (right).

In practice this is almost always just a one-liner that calls into the chip object:

```lua
render = function(chip, buf, off, n)
	chip:render(buf, off, n)
end,
```

---

### `wave_active(chip)` _(function, optional)_

Return `true` if the chip should appear in the waveform display right now. If absent, the chip is always shown. Useful when a chip is technically active but silent - PWM uses this to hide the display when no DAC streams are running. See [[Waveform Display]] for the full setup.

---

### `wave_extra(chip)` _(function, optional)_

Return a table of extra fields to merge into the waveform snapshot for this chip. RF5C164 uses it to pass per-channel active flags so the UI knows which channels to draw. Anything you put in this table ends up on the snapshot object the main thread reads. See [[Waveform Display]] for details.