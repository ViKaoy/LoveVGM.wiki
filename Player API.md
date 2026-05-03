`vgm/player.lua` is the main entry point for playback. It owns the audio thread, the Löve audio source, and all the state that goes with them.

## Creating a player

```lua
local Player = require("vgm.player")
local player = Player.new(data)
```

`data` is the raw VGM or VGZ file contents as a Lua string - just `love.filesystem.read("file.vgm")`. The constructor parses the header and GD3 immediately, spins up the audio thread, and starts buffering. It does not start playback.

Two fields are available right after construction:

- `player.header` - the parsed VGM header (see below)
- `player.gd3` - GD3 tag table, or `nil` if the file has none

## The update loop

```lua
function love.update(dt)
	player:update(dt)
end
```

`update` must be called every frame. It drains the audio chunk queue, keeps the `QueueableSource` topped up, and handles seek completion. Nothing else works correctly without it.

---

## Playback

### `player:play(opts)`

Starts playback. If the player is paused, it resumes instead. Calling it while already playing does nothing.

`opts` is optional. The one supported key is `loop_start` - if set to `true` and the file has a loop point, playback begins from the loop start rather than the beginning of the file. Handy if you want to skip the intro on repeat.

```lua
player:play()
player:play({ loop_start = true })
```

### `player:pause()`

Pauses playback. The audio thread keeps running in the background. Calling `play()` afterwards resumes from where it stopped.

### `player:stop()`

Stops playback and resets to the beginning. Restarts the audio thread.

### `player:seek(sample)`

Seeks to a position given in samples (44100 = 1 second). The audio thread fast-forwards by re-running commands from the start without rendering audio, so it's accurate but not instant on long seeks. If the player was playing before the seek it continues playing from the new position.

```lua
player:seek(44100 * 30)
```

### `player:tell()`

Returns the current playback position in samples. Accounts for how much audio is buffered ahead, so it should stay reasonably in sync with what's actually audible. Wraps correctly at loop points.

### `player:setLooping(value)`

Pass `true` or `false`. When looping is off and the file ends, `player.finished` is set and playback stops. Default is `true`.

---

## Info and state

### `player:info()`

Returns a snapshot table:

```lua
{
	gd3              = { track, game, system, author, date, ... },
	version_str      = "1.50",
	duration_sec     = 142.3,
	total_samples    = 6275430,
	loop_offset      = 882000,   -- nil if no loop
	clocks           = { ym2612_clock = 7670454, sn76489_clock = 3579545 },
	finished         = false,
	loop_count       = 2,
	samples_rendered = 441000,
	looping          = true,
	paused           = false,
	seeking          = false,
}
```

`clocks` only includes chips that were actually used in the file, with the dual-chip flag stripped out. `gd3` is `nil` if the file has no GD3 tag.

### `player:waveforms()`

Returns the current waveform snapshot from the front of the audio buffer - what's actually playing right now. This is the same data that [[Waveform Display]] uses. The return value is a table of per-chip snapshot objects, or `nil` if nothing is buffered yet.

### `player.finished`

`true` once the file has ended and looping is off. Check this to know when to load the next track.

---

## Cleanup

### `player:destroy()`

Stops the audio thread and releases everything. Call this when you're done with a player - especially before creating a new one for a different file, since the thread and channels persist otherwise.

---

## Header fields

`player.header` has the raw parsed header. The fields you're most likely to need:

|Field|Type|Notes|
|---|---|---|
|`version_str`|string|e.g. `"1.50"`|
|`total_samples`|number|total length in samples at 44100hz|
|`loop_offset`|number|absolute file offset of loop point, 0 if none|
|`loop_samples`|number|length of the loop region in samples|
|`duration_sec`|number|`total_samples / 44100`|
|`*_clock`|number|one field per chip, e.g. `ym2612_clock`|

Clock fields include the raw value with flags. Use `bit.band(v, 0x3FFFFFFF)` if you need the actual Hz.