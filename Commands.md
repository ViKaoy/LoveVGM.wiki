`vgm/commands.lua` is a step machine that reads through the VGM command stream and fires callbacks. The registry sits on top of it and routes those callbacks to chips, but you can also use it directly if you need lower-level access.

## Basic usage

```lua
local Commands = require("vgm.commands")
local cmd = Commands.new(parser, header, cbs)

while cmd:step() do end
```

`cbs` is a plain table of callback functions. Any key can be nil - callbacks are always checked before being called, so you only need to supply the ones you care about.

## Methods

### `Commands.new(parser, header, cbs)`

`parser` is a `Parser` instance already seeked to the data offset. `header` is the parsed header from `parser:parse_header()`. `cbs` is your callback table.

### `cmd:step()`

Reads and processes one command. Returns `true` if there are more commands to process, `false` if the stream has ended (either by hitting `0x66` end-of-track with looping off, or by reaching the end of the data region). After it returns `false`, `cmd.done` is set to `true`.

### `cmd:run(n)`

Runs commands until `n` samples worth of waits have accumulated, then stops. Returns the actual number of samples consumed, which may be slightly more than `n` since it can't stop mid-wait. Temporarily replaces `cbs.on_wait` internally and restores it afterwards.

Useful for fast-forward / seek implementations.

## State fields

- `cmd.done` - `true` once the stream is finished
- `cmd.looping` - controls whether `0x66` loops or ends; defaults to `true`
- `cmd.samples_waited` - running total of all samples accumulated via wait commands

## Callbacks

All callbacks are optional. The arguments are exactly what the VGM spec defines for each command.

### Audio timing

|Callback|Arguments|When|
|---|---|---|
|`on_wait(n)`|`n: number`|any wait command - `0x61`, `0x62`, `0x63`, `0x64`, `0x7n`|
|`on_loop()`|-|`0x66` end-of-track when looping is on|
|`on_end()`|-|`0x66` when looping is off, or actual end of data|

`0x62` always passes 735 (one NTSC frame), `0x63` always passes 882 (one PAL frame). `0x7n` passes 1–16 samples depending on the low nibble.

### Chip writes

|Callback|Arguments|When|
|---|---|---|
|`on_chip_write(name, reg, val)`|`name: string`, `reg, val: number`|any chip register write|
|`on_dac_write(val)`|`val: number`|YM2612 port 0 register `0x2A` write specifically|
|`on_dac_bank_write(wait_n)`|`wait_n: number`|`0x8n` - YM2612 DAC write from data bank + optional wait|

`on_chip_write` is the main one. `name` is a string key from the table below. For single-byte commands (like SN76489), `reg` is always `0x00`.

### Data and streams

| Callback                                                  | Arguments        | When                 |
| --------------------------------------------------------- | ---------------- | -------------------- |
| `on_data_block(block_type, ptr, len)`                     |                  | `0x67` data block    |
| `on_seek(offset)`                                         | `offset: number` | `0xE0` PCM seek      |
| `on_pcm_ram_write(chip_type, read_off, write_off, size)`  |                  | `0x68` PCM RAM write |
| `on_dac_setup_chip(sid, chip_type, port, command)`        |                  | `0x90`               |
| `on_dac_setup_data(sid, bank_id, step_size, step_base)`   |                  | `0x91`               |
| `on_dac_setup_freq(sid, frequency)`                       |                  | `0x92`               |
| `on_dac_start(sid, data_start, length_mode, data_length)` |                  | `0x93`               |
| `on_dac_stop(sid)`                                        |                  | `0x94`               |
| `on_dac_start_fast(sid, block_id, flags)`                 |                  | `0x95`               |

`ptr` in `on_data_block` is a raw FFI pointer into the VGM data buffer. Don't hold onto it after the callback returns.

## Chip write names

These are the `name` values passed to `on_chip_write`. If you're writing a chip and need to know what string to use in your [[descriptor's|Descriptor Reference]] `commands` table, find your command byte here.

|Byte|Name|Bytes|
|---|---|---|
|`0x4F`|`psg_gg_stereo`|1|
|`0x50`|`sn76489`|1|
|`0x51`|`ym2413`|2|
|`0x52`|`ym2612_p0`|2|
|`0x53`|`ym2612_p1`|2|
|`0x54`|`ym2151`|2|
|`0x55`|`ym2203`|2|
|`0x56`|`ym2608_p0`|2|
|`0x57`|`ym2608_p1`|2|
|`0x58`|`ym2610_p0`|2|
|`0x59`|`ym2610_p1`|2|
|`0x5A`|`ym3812`|2|
|`0x5B`|`ym3526`|2|
|`0x5C`|`y8950`|2|
|`0x5D`|`ymz280b`|2|
|`0x5E`|`ymf262_p0`|2|
|`0x5F`|`ymf262_p1`|2|
|`0xA0`|`ay8910`|2|
|`0xB0`|`rf5c68`|2|
|`0xB1`|`rf5c164`|2|
|`0xB2`|`pwm32x`|2|
|`0xB3`–`0xBF`|`chip_bXX`|2|
|`0xC0`–`0xC8`, `0xD0`–`0xD6`|`chip_XX`|3 (two-byte address)|

The `0xB3`–`0xBF` range uses the format `chip_b%02X` (e.g. `chip_bB3`). The two-address range uses `chip_%02X` with a 16-bit address instead of separate reg/val bytes.