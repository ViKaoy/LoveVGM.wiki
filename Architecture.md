## Data flow

A `Player` object owns everything. When you create one, it spins up a background thread (`thread.lua`) and passes the raw VGM data to it over a Löve channel. The thread does all the heavy lifting - parsing, emulation, mixing - and pushes finished audio chunks back to the main thread, which feeds them into a `QueueableSource`.

The main thread only calls `player:update(dt)` every frame to keep the queue topped up.

<table> <tr> <th>main thread</th> <th></th> <th>audio thread</th> </tr> <tr> <td><code>Player:update(dt)</code><br>→ drain data channel<br>→ queue into source</td> <td align="center">⟵ chunks</td> <td> <code>render_chunk()</code><br> &nbsp;&nbsp;↳ <code>commands:step()</code> &nbsp;<em>parse + dispatch</em><br> &nbsp;&nbsp;↳ registry callbacks &nbsp;<em>route to chips</em><br> &nbsp;&nbsp;↳ <code>mix()</code> &nbsp;<em>render + combine</em> </td> </tr> </table>

## Inside the thread

`thread.lua` sets up three things and then loops:

- a `Parser` to read the VGM binary
- a `Commands` object that steps through VGM commands and fires callbacks
- a `Registry` that holds all the chip instances and owns the callbacks

Each iteration of the loop calls `render_chunk()`, which advances the command stream until it has filled 2048 frames of audio, then pushes the result to the main thread. See [[Commands]] for the full callback list, and [[Player API]] for how the main thread side works.

## Registry

`registry.lua` loads chip modules from the `CHIP_MODULES` list at the top of the file. For each one it checks the VGM header for that chip's clock - if it's zero, the chip wasn't used in this file and gets skipped. Otherwise the registry instantiates the chip and wires its commands and events into two internal maps:

- `_cmd_map` - keyed by VGM command name (e.g. `"sn76489"`, `"ym2612_p0"`), routes `on_chip_write` to the right chip
- `_ev_lists` - keyed by event name, a list of handlers for things like `on_data_block` or `on_dac_start`

On seek, `registry:reset_chips()` tears down all instances and rebuilds them fresh. See [[Adding a Chip]] for how chips plug into this, and [[Descriptor Reference]] for the full list of fields the registry reads.

## Mixing

Each chip gets its own `int16_t` buffer. After all chips render into their buffers, `mix()` in the thread sums everything together, applies per-chip gain values (set in the [[Descriptor Reference|Descriptor reference]]), runs a low-pass filter, and clamps to 16-bit. The result goes into `mix_buf` which gets copied into a `SoundData` and pushed to the main thread.

## Seeking

Seeking is done by fast-forwarding - the thread re-parses the VGM from the start and runs commands without rendering audio until it reaches the target sample. Chips are reset before the fast-forward so state is clean. It's not instant on very long seeks but it's accurate.