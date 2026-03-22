# oscmix OSC-API

> [!WARNING]
> 
> The oscmix OSC-API is not yet final and may change without notice.

> [!IMPORTANT]
> 
> Main difference:
> - TotalMix FX uses 0-based channel indices.
> - oscmix uses 1-based indices.

> [!NOTE]
> 
> - Sub-trees marked with `[...]` have additional nodes documented further below.
> - **R** = read-only (oscmix sends, client receives) · **W** = write-only · default = read/write
> - `→` = client → oscmix · `←` = oscmix → client · enum nodes: client sends `i` (integer index), oscmix sends back `is` (integer index + string name)

### Device

All `/device/*` paths are **R** (read-only). They are sent automatically on connect and on `/refresh`.

| Method | Arguments | Description |
| --- | --- | --- |
| `/device/id` | `s` **R** | Short device identifier string (e.g. `ffufxii`) |
| `/device/name` | `s` **R** | Full device name (e.g. `Fireface UCX II`) |
| `/device/uid` | `s` **R** | Device name with serial number (e.g. `Fireface UCX II (12345678)`). If no serial number can be derived from the MIDI port name, a deterministic 8-character hex hash of the port string is used as a fallback. Always sent. |
| `/device/flags` | `i` **R** | Device capability bitmask (see [Device Flags](#device-flags)) |
| `/device/inputs` | `i` **R** | Number of input channels |
| `/device/outputs` | `i` **R** | Number of output channels |

#### Device Flags

| Bit | Value | Constant | Description |
| --- | --- | --- | --- |
| 0 | `0x01` | `DEVICE_HAS_DUREC` | Device supports DURec (direct USB recording) |
| 1 | `0x02` | `DEVICE_HAS_ROOMEQ` | Device supports Room EQ on outputs |

### Inputs

Per-channel capability info is sent on connect and on `/refresh`, before the channel parameter values.

| Method | Arguments | Description |
| --- | --- | --- |
| `/input/{n}/flags` | `i` **R** | Channel capability bitmask (see [Input Channel Flags](#input-channel-flags)) |
| `/input/{n}/gainrange` | `ii` **R** | Gain range `min max` in dB (only sent if `INPUT_HAS_GAIN` is set) |
| `/input/{n}/reflevels` | `s` **R** | Comma-separated list of reference level names (only sent if `INPUT_HAS_REFLEVEL` is set) |
| `/input/{n}/mute` | `i` 0/1 | Mute |
| `/input/{n}/fx` | `f` dB (-65.0–0.0) | FX send level |
| `/input/{n}/stereo` | `i` 0/1 | Stereo pair |
| `/input/{n}/record` | `i` 0/1 | Record enable |
| `/input/{n}/playchan` | `i` 1–60 | Play channel assign |
| `/input/{n}/msproc` | `i` 0/1 | M/S processing |
| `/input/{n}/phase` | `i` 0/1 | Phase invert |
| `/input/{n}/gain` | `f` dB | Preamp gain (range given by `/input/{n}/gainrange`) |
| `/input/{n}/reflevel` | `→ i  ← is` | Reference level (names given by `/input/{n}/reflevels`) |
| `/input/{n}/48v` | `i` 0/1 | Phantom power |
| `/input/{n}/autoset` | `i` 0/1 | Auto-set gain |
| `/input/{n}/hi-z` | `i` 0/1 | Instrument / Hi-Z mode |
| `/input/{n}/name` | `s` | Channel name |
| `/input/{n}/lowcut` | `i` 0/1 | Low cut enable `[lowcut]` |
| `/input/{n}/eq` | `i` 0/1 | EQ enable `[eq]` |
| `/input/{n}/dynamics` | `i` 0/1 | Dynamics enable `[dynamics]` |
| `/input/{n}/autolevel` | `i` 0/1 | AutoLevel enable `[autolevel]` |

#### Input Channel Flags

| Bit | Value | Constant | Description |
| --- | --- | --- | --- |
| 0 | `0x01` | `INPUT_HAS_GAIN` | Channel has software-controllable preamp gain |
| 1 | `0x02` | `INPUT_HAS_AUTOSET` | Channel supports auto-set gain |
| 2 | `0x04` | `INPUT_HAS_REFLEVEL` | Channel has a selectable reference level |
| 3 | `0x08` | `INPUT_HAS_48V` | Channel has phantom power (+48V) |
| 4 | `0x10` | `INPUT_HAS_HIZ` | Channel has Hi-Z / instrument input mode |

### Outputs

Per-channel capability info is sent on connect and on `/refresh`, before the channel parameter values.

| Method | Arguments | Description |
| --- | --- | --- |
| `/output/{n}/flags` | `i` **R** | Channel capability bitmask (see [Output Channel Flags](#output-channel-flags)) |
| `/output/{n}/reflevels` | `s` **R** | Comma-separated list of reference level names (only sent if `OUTPUT_HAS_REFLEVEL` is set) |
| `/output/{n}/volume` | `f` dB (-65.0–6.0) | Output volume |
| `/output/{n}/pan` | `i` -100–100 | Pan |
| `/output/{n}/mute` | `i` 0/1 | Mute |
| `/output/{n}/fx` | `f` dB (-65.0–0.0) | FX return level |
| `/output/{n}/stereo` | `i` 0/1 | Stereo pair |
| `/output/{n}/record` | `i` 0/1 | Record enable |
| `/output/{n}/playchan` | `i` | Play channel assign |
| `/output/{n}/phase` | `i` 0/1 | Phase invert |
| `/output/{n}/reflevel` | `→ i  ← is` | Reference level (names given by `/output/{n}/reflevels`) |
| `/output/{n}/crossfeed` | `i` | Crossfeed |
| `/output/{n}/volumecal` | `f` dB | Volume calibration offset |
| `/output/{n}/loopback` | `i` 0/1 | Loopback |
| `/output/{n}/name` | `s` | Channel name |
| `/output/{n}/lowcut` | `i` 0/1 | Low cut enable `[lowcut]` |
| `/output/{n}/eq` | `i` 0/1 | EQ enable `[eq]` |
| `/output/{n}/dynamics` | `i` 0/1 | Dynamics enable `[dynamics]` |
| `/output/{n}/autolevel` | `i` 0/1 | AutoLevel enable `[autolevel]` |
| `/output/{n}/roomeq` | `i` 0/1 | Room EQ enable `[roomeq]` (only on devices with `DEVICE_HAS_ROOMEQ`) |

#### Output Channel Flags

| Bit | Value | Constant | Description |
| --- | --- | --- | --- |
| 0 | `0x01` | `OUTPUT_HAS_REFLEVEL` | Channel has a selectable reference level |

### Mixer

| Method | Arguments | Description |
| --- | --- | --- |
| `/mix/{out}/{type}/{in}` | `f` dB | Mix level for input `in` of type `input`/`playback` into output `out` |
| `/playback/{n}/mute` | `i` 0/1 | Playback channel mute |
| `/playback/{n}/stereo` | `i` 0/1 | Playback channel stereo pair |

### Reverb

| Method | Arguments | Description |
| --- | --- | --- |
| `/reverb` | `i` 0/1 | Reverb enable |
| `/reverb/type` | `→ i  ← is` | Reverb type (15 presets, e.g. `Small Room`, `Large Room`, `Space`, ...) |
| `/reverb/predelay` | `i` ms | Pre-delay |
| `/reverb/lowcut` | `i` Hz | Low cut frequency |
| `/reverb/roomscale` | `f` | Room scale |
| `/reverb/attack` | `i` ms | Attack |
| `/reverb/hold` | `i` ms | Hold |
| `/reverb/release` | `i` ms | Release |
| `/reverb/highcut` | `i` Hz | High cut |
| `/reverb/time` | `f` s | Reverb time |
| `/reverb/highdamp` | `i` | High damping |
| `/reverb/smooth` | `i` | Smooth |
| `/reverb/volume` | `f` dB | Return volume |
| `/reverb/width` | `f` | Stereo width |

### Echo

| Method | Arguments | Description |
| --- | --- | --- |
| `/echo` | `i` 0/1 | Echo enable |
| `/echo/type` | `→ i  ← is` | `Stereo Echo`, `Stereo Cross`, `Pong Echo` |
| `/echo/delay` | `f` 0.000–2.000 s | Delay time |
| `/echo/feedback` | `i` % | Feedback |
| `/echo/highcut` | `→ i  ← is` | High cut (`Off`, `16kHz`, `12kHz`, `8kHz`, `4kHz`, `2kHz`) |
| `/echo/volume` | `f` dB (-65.0–6.0) | Return volume |
| `/echo/width` | `f` | Stereo width |

### Control Room

| Method | Arguments | Description |
| --- | --- | --- |
| `/controlroom/mainout` | `→ i  ← is` | Main output assignment (channel pair, e.g. `1/2`) |
| `/controlroom/mainmono` | `i` 0/1 | Main mono |
| `/controlroom/muteenable` | `i` 0/1 | Mute enable |
| `/controlroom/dimreduction` | `f` dB (-65.0–0.0) | DIM reduction amount |
| `/controlroom/dim` | `i` 0/1 | DIM |
| `/controlroom/recallvolume` | `f` dB (-65.0–0.0) | Recall volume |

### Clock

| Method | Arguments | Description |
| --- | --- | --- |
| `/clock/source` | `→ i  ← is` | Clock source (`Internal`, `Word Clock`, `AES`, `Opt. 1`, `Opt. 2`, ...) |
| `/clock/samplerate` | `i` **R** | Current sample rate |
| `/clock/wckout` | `i` 0/1 | Word clock output enable |
| `/clock/wcksingle` | `i` 0/1 | Word clock single speed |
| `/clock/wckterm` | `i` 0/1 | Word clock termination |

### Hardware / Setup

| Method | Arguments | Description |
| --- | --- | --- |
| `/hardware/aesin` | `→ i  ← is` | AES input source (`XLR`, `Opt. 2`) |
| `/hardware/opticalin` | `→ i  ← is` | Optical input 1 (`ADAT`, `SPDIF`) |
| `/hardware/opticalin2` | `→ i  ← is` | Optical input 2 (`ADAT 2`, `SPDIF`) |
| `/hardware/opticalout` | `→ i  ← is` | Optical output 1 (`ADAT`, `SPDIF`) |
| `/hardware/opticalout2` | `→ i  ← is` | Optical output 2 (`ADAT 2`, `SPDIF`, `AES`) |
| `/hardware/spdifout` | `→ i  ← is` | S/PDIF output format (`Consumer`, `Professional`) |
| `/hardware/ccmode` | `i` **R** | Class-compliant mode active |
| `/hardware/ccmix` | `→ i  ← is` | CC mix mode (`TotalMix App`, `6ch + phones`, `8ch`, `20ch`) |
| `/hardware/ccrouting` | `→ i  ← is` | CC routing (`All Ch.`, `Phones`) |
| `/hardware/interfacemode` | `→ i  ← is` | Interface mode (`Auto`, `USB2`, `USB3`, `CC`) |
| `/hardware/standalonemidi` | `→ i  ← is` | Standalone MIDI (`Off`, `MIDI 1`, `MIDI 2`, `MADI Opt.`, `MADI Coax.`) |
| `/hardware/standalonearc` | `→ i  ← is` | Standalone ARC mode (`Volume`, `1s Op`, `Normal`) |
| `/hardware/lockkeys` | `→ i  ← is` | Key lock (`Off`, `Keys`, `All`) |
| `/hardware/remapkeys` | `i` 0/1 | Remap hardware keys |
| `/hardware/programkey0{1..4}` | `→ i  ← is` | Hardware key assignment (34 options) |
| `/hardware/lcdcontrast` | `i` | LCD contrast |
| `/hardware/madiinput` | `→ i  ← is` | MADI input (`Optical`, `Coaxial`, `Auto`, `Split`) |
| `/hardware/madioutput` | `→ i  ← is` | MADI output (`Optical`, `Mirror`, `Split`) |
| `/hardware/madiframe` | `→ i  ← is` | MADI frame rate (`96K Frame`, `48K Frame`) |
| `/hardware/madiformat` | `→ i  ← is` | MADI channel format (`56 (28) ch`, `64 (32 ch)`) |
| `/hardware/dspload` | `i` **R** | DSP load (0–100%) |
| `/hardware/dspvers` | `i` **R** | DSP firmware version |
| `/hardware/arcdelta` | `i` **R** | ARC encoder delta (relative rotation) |
| `/hardware/arcbuttons` | `i` **R** | ARC button state bitmask |
| `/hardware/eqdrecord` | none | **W** Apply EQ to DURec signal |
| `/setup/store` | `→ i` | **W** Store current setup to slot (`Slot 1`–`Slot 6`) |
| `/setup/arcleds` | `→ i` | **W** Set ARC LED (`LED 1`–`LED 15`) |

### DURec

Only available on devices with `DEVICE_HAS_DUREC` set in `/device/flags`.

| Method | Arguments | Description |
| --- | --- | --- |
| `/durec/play` | none | **W** Start playback |
| `/durec/stop` | none | **W** Stop |
| `/durec/record` | none | **W** Start recording |
| `/durec/delete` | none | **W** Delete current file |
| `/durec/file` | `i` | Select file by index |
| `/durec/status` | `s` **R** | Status (`No Media`, `Stopped`, `Recording`, `Playing`, `Paused`, ...) |
| `/durec/position` | `i` **R** | Playback position (0–100%) |
| `/durec/time` | `i` **R** | Playback time (ms) |
| `/durec/usbload` | `i` **R** | USB load (%) |
| `/durec/usberrors` | `i` **R** | USB error count |
| `/durec/totalspace` | `f` **R** | Total storage (MB) |
| `/durec/freespace` | `f` **R** | Free storage (MB) |
| `/durec/numfiles` | `i` **R** | Number of files on storage |
| `/durec/next` | `i` **R** | Index of next file |
| `/durec/playmode` | `s` **R** | Play mode (`Single`, `UFX Single`, `Continuous`, `Single Next`, `Repeat Single`, `Repeat All`) |
| `/durec/recordtime` | `i` **R** | Remaining record time (s) |
| `/durec/name` | `is` **R** | File index + name |
| `/durec/samplerate` | `ii` **R** | File index + sample rate |
| `/durec/channels` | `ii` **R** | File index + channel count |
| `/durec/length` | `ii` **R** | File index + length (ms) |

### General

| Method | Arguments | Description |
| --- | --- | --- |
| `/refresh` | none | **W** Re-send all current values |

### Sub-trees

#### `[lowcut]`
| Sub-path | Arguments | Description |
| --- | --- | --- |
| `/freq` | `i` 20–500 Hz | Low cut frequency |
| `/slope` | `i` enum | Filter slope |

#### `[eq]`
| Sub-path | Arguments | Description |
| --- | --- | --- |
| `/band1freq` | `i` 20–20000 Hz | Band 1 frequency |
| `/band1gain` | `f` -20.0–20.0 dB | Band 1 gain |
| `/band1q` | `f` 0.4–9.9 | Band 1 Q |
| `/band1type` | `→ i  ← is` | `Peak`, `Low Shelf`, `High Pass`, `Low Pass` |
| `/band2freq` | `i` 20–20000 Hz | Band 2 frequency |
| `/band2gain` | `f` -20.0–20.0 dB | Band 2 gain |
| `/band2q` | `f` 0.4–9.9 | Band 2 Q |
| `/band3freq` | `i` 20–20000 Hz | Band 3 frequency |
| `/band3gain` | `f` -20.0–20.0 dB | Band 3 gain |
| `/band3q` | `f` 0.4–9.9 | Band 3 Q |
| `/band3type` | `→ i  ← is` | `Peak`, `High Shelf`, `Low Pass`, `High Pass` |

#### `[dynamics]`
| Sub-path | Arguments | Description |
| --- | --- | --- |
| `/gain` | `f` -30.0–30.0 dB | Make-up gain |
| `/attack` | `i` 0–200 ms | Attack |
| `/release` | `i` 100–999 ms | Release |
| `/compthres` | `f` -60.0–0.0 dB | Compressor threshold |
| `/compratio` | `f` 1.0–10.0 | Compressor ratio |
| `/expthres` | `f` -99.0–20.0 dB | Expander threshold |
| `/expratio` | `f` 1.0–10.0 | Expander ratio |
| `/meter` | `i` **R** | Dynamics gain reduction meter (sent as two packed 8-bit values for channel pair) |

#### `[autolevel]`
| Sub-path | Arguments | Description |
| --- | --- | --- |
| `/maxgain` | `f` 0.0–18.0 dB | Maximum gain |
| `/headroom` | `f` 3.0–12.0 dB | Headroom |
| `/risetime` | `f` 0.1–9.9 s | Rise time |
| `/meter` | `i` **R** | AutoLevel gain meter (sent as two packed 8-bit values for channel pair) |

#### `[roomeq]`

Only available on outputs of devices with `DEVICE_HAS_ROOMEQ` set in `/device/flags`.

| Sub-path | Arguments | Description |
| --- | --- | --- |
| `/delay` | `f` 0–425 ms | Delay |
| `/band1type` | `→ i  ← is` | `Peak`, `Low Shelf`, `High Pass`, `Low Pass` |
| `/band1freq` | `i` 20–20000 Hz | Band 1 frequency |
| `/band1gain` | `f` -20.0–20.0 dB | Band 1 gain |
| `/band1q` | `f` 0.4–9.9 | Band 1 Q |
| `/band{2..7}freq` | `i` 20–20000 Hz | Band 2–7 frequency |
| `/band{2..7}gain` | `f` -20.0–20.0 dB | Band 2–7 gain |
| `/band{2..7}q` | `f` 0.4–9.9 | Band 2–7 Q |
| `/band8type` | `→ i  ← is` | `Peak`, `High Shelf`, `Low Pass`, `High Pass` |
| `/band8freq` | `i` 20–20000 Hz | Band 8 frequency |
| `/band8gain` | `f` -20.0–20.0 dB | Band 8 gain |
| `/band8q` | `f` 0.4–9.9 | Band 8 Q |
| `/band9type` | `→ i  ← is` | `Peak`, `High Shelf`, `Low Pass`, `High Pass` |
| `/band9freq` | `i` 20–20000 Hz | Band 9 frequency |
| `/band9gain` | `f` -20.0–20.0 dB | Band 9 gain |
| `/band9q` | `f` 0.4–9.9 | Band 9 Q |
