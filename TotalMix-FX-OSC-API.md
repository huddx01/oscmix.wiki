# OSC Commands - TotalMix FX 2.1 Global OSC

> [!WARNING]
> This document is derived from the official RME documentation and my own interpretation.
> 
> Source: [RME Forum - TotalMix FX 2.1 Global OSC](https://forum.rme-audio.de/viewtopic.php?pid=249699#p249699)

> [!NOTE]
> TotalMix FX uses 0-based channel indices while oscmix uses 1-based channel indices.
---

**Date:** 2026-02-28
**Status:** Preliminary - subject to change


> [!NOTE]
> 
> - **L/R:** In stereo channels the value differs for left and right channel. Right channel is addressed by channel number + 1; all other parameters are addressed by the left channel number.
> - **(f):** No value necessary.
> - Values are received also as T/F (1.0/0.0) and integer.
> - Channel settings in Channel Layout are effective for Global OSC too - hidden channels may be received by option.
> - Status is sent approximately 1 parameter per second.

> [!IMPORTANT]
> "Follow Submix" should be disabled when using Global OSC.

---

## OSC Value Types

| Symbol | Meaning                                |
| ------ | -------------------------------------- |
| `f`    | float                                  |
| `s`    | string                                 |
| `(f)`  | float, no value necessary              |
| L/R    | stereo channel, value differs per side |
| x      | L/R applies                            |

---

## Mix (Channel Strip)

### Input

| Path                                      | Type | L/R | Comment                                                          |
| ----------------------------------------- | ---- | --- | ---------------------------------------------------------------- |
| `/mix/in/{input n}/{submix n}/fader`      | f    |     | [dB], under-range until -300dB for Off                           |
| `/mix/in/{input n}/{submix n}/balpan`     | f    |     | -1.0...+1.0                                                      |
| `/mix/in/{input n}/{submix n}/groupflags` | f    |     | Bit 1..4: Mute 1..4, Bit 6..9: Solo 1..4, Bit 12..16: Fader 1..4 |
| `/mix/in/{input n}/{submix n}/solo`       | f    |     |                                                                  |
| `/mix/in/{input n}/{submix n}/faderlin`   | f    |     | Fader position, scaled 0..1, see Fader Curves section            |

### Playback

| Path                                         | Type | L/R | Comment                                                          |
| -------------------------------------------- | ---- | --- | ---------------------------------------------------------------- |
| `/mix/pb/{playback n}/{submix n}/fader`      | f    |     | [dB], under-range until -300dB for Off                           |
| `/mix/pb/{playback n}/{submix n}/balpan`     | f    |     | -1.0...+1.0                                                      |
| `/mix/pb/{playback n}/{submix n}/groupflags` | f    |     | Bit 1..4: Mute 1..4, Bit 6..9: Solo 1..4, Bit 12..16: Fader 1..4 |
| `/mix/pb/{playback n}/{submix n}/solo`       | f    |     |                                                                  |
| `/mix/pb/{playback n}/{submix n}/faderlin`   | f    |     | Fader position, scaled 0..1, see Fader Curves section            |

---

## Input Channel Parameters

| Path                            | Type | L/R | Comment                                           |
| ------------------------------- | ---- | --- | ------------------------------------------------- |
| `/input/{n}/mute`               | f    |     |                                                   |
| `/input/{n}/fxsend`             | f    |     |                                                   |
| `/input/{n}/stereo`             | f    |     |                                                   |
| `/input/{n}/record`             | f    |     |                                                   |
| `/input/{n}/name`               | s    |     |                                                   |
| `/input/{n}/playchan`           | f    |     | For stereo channels: consecutive channels in file |
| `/input/{n}/msproc`             | f    |     |                                                   |
| `/input/{n}/phase`              | f    | x   |                                                   |
| `/input/{n}/width`              | f    |     |                                                   |
| `/input/{n}/pfl`                | f    |     |                                                   |
| `/input/{n}/gain`               | f    | x   |                                                   |
| `/input/{n}/reflevel`           | f    |     | Index, depends on device                          |
| `/input/{n}/48v`                | f    |     |                                                   |
| `/input/{n}/instrument`         | f    |     |                                                   |
| `/input/{n}/pad`                | f    |     |                                                   |
| `/input/{n}/autoset`            | f    |     |                                                   |
| `/input/{n}/delay`              | f    | x   |                                                   |
| `/input/{n}/lowcut/enable`      | f    |     |                                                   |
| `/input/{n}/lowcut/freq`        | f    |     |                                                   |
| `/input/{n}/lowcut/slope`       | f    |     |                                                   |
| `/input/{n}/eq/enable`          | f    |     |                                                   |
| `/input/{n}/eq/band1gain`       | f    |     |                                                   |
| `/input/{n}/eq/band1freq`       | f    |     |                                                   |
| `/input/{n}/eq/band1q`          | f    |     |                                                   |
| `/input/{n}/eq/band2gain`       | f    |     |                                                   |
| `/input/{n}/eq/band2freq`       | f    |     |                                                   |
| `/input/{n}/eq/band2q`          | f    |     |                                                   |
| `/input/{n}/eq/band3gain`       | f    |     |                                                   |
| `/input/{n}/eq/band3freq`       | f    |     |                                                   |
| `/input/{n}/eq/band3q`          | f    |     |                                                   |
| `/input/{n}/eq/band1type`       | f    |     | Index                                             |
| `/input/{n}/eq/band3type`       | f    |     | Index                                             |
| `/input/{n}/dynamics/enable`    | f    |     |                                                   |
| `/input/{n}/dynamics/attack`    | f    |     |                                                   |
| `/input/{n}/dynamics/release`   | f    |     |                                                   |
| `/input/{n}/dynamics/compthres` | f    |     |                                                   |
| `/input/{n}/dynamics/compratio` | f    |     |                                                   |
| `/input/{n}/dynamics/expthres`  | f    |     |                                                   |
| `/input/{n}/dynamics/expratio`  | f    |     |                                                   |
| `/input/{n}/autolevel/enable`   | f    |     |                                                   |
| `/input/{n}/autolevel/maxgain`  | f    |     |                                                   |
| `/input/{n}/autolevel/headroom` | f    |     |                                                   |
| `/input/{n}/autolevel/risetime` | f    |     |                                                   |

---

## Playback Channel Parameters

| Path                               | Type | L/R | Comment                                           |
| ---------------------------------- | ---- | --- | ------------------------------------------------- |
| `/playback/{n}/mute`               | f    |     |                                                   |
| `/playback/{n}/stereo`             | f    |     |                                                   |
| `/playback/{n}/record`             | f    |     |                                                   |
| `/playback/{n}/name`               | s    |     |                                                   |
| `/playback/{n}/playchan`           | f    |     | For stereo channels: consecutive channels in file |
| `/playback/{n}/phase`              | f    | x   |                                                   |
| `/playback/{n}/width`              | f    |     |                                                   |
| `/playback/{n}/pfl`                | f    |     |                                                   |
| `/playback/{n}/delay`              | f    | x   |                                                   |
| `/playback/{n}/eq/enable`          | f    |     |                                                   |
| `/playback/{n}/eq/band1gain`       | f    |     |                                                   |
| `/playback/{n}/eq/band1freq`       | f    |     |                                                   |
| `/playback/{n}/eq/band1q`          | f    |     |                                                   |
| `/playback/{n}/eq/band2gain`       | f    |     |                                                   |
| `/playback/{n}/eq/band2freq`       | f    |     |                                                   |
| `/playback/{n}/eq/band2q`          | f    |     |                                                   |
| `/playback/{n}/eq/band3gain`       | f    |     |                                                   |
| `/playback/{n}/eq/band3freq`       | f    |     |                                                   |
| `/playback/{n}/eq/band3q`          | f    |     |                                                   |
| `/playback/{n}/eq/band1type`       | f    |     | Index                                             |
| `/playback/{n}/eq/band3type`       | f    |     | Index                                             |
| `/playback/{n}/dynamics/enable`    | f    |     |                                                   |
| `/playback/{n}/dynamics/attack`    | f    |     |                                                   |
| `/playback/{n}/dynamics/release`   | f    |     |                                                   |
| `/playback/{n}/dynamics/compthres` | f    |     |                                                   |
| `/playback/{n}/dynamics/compratio` | f    |     |                                                   |
| `/playback/{n}/dynamics/expthres`  | f    |     |                                                   |
| `/playback/{n}/dynamics/expratio`  | f    |     |                                                   |
| `/playback/{n}/autolevel/enable`   | f    |     |                                                   |
| `/playback/{n}/autolevel/maxgain`  | f    |     |                                                   |
| `/playback/{n}/autolevel/headroom` | f    |     |                                                   |
| `/playback/{n}/autolevel/risetime` | f    |     |                                                   |

---

## Output Channel Parameters

| Path                             | Type | L/R | Comment                                    |
| -------------------------------- | ---- | --- | ------------------------------------------ |
| `/output/{n}/mute`               | f    |     |                                            |
| `/output/{n}/fxreturn`           | f    |     |                                            |
| `/output/{n}/stereo`             | f    |     |                                            |
| `/output/{n}/record`             | f    |     |                                            |
| `/output/{n}/name`               | s    |     |                                            |
| `/output/{n}/msproc`             | f    |     |                                            |
| `/output/{n}/phase`              | f    | x   |                                            |
| `/output/{n}/width`              | f    |     |                                            |
| `/output/{n}/pfl`                | f    |     |                                            |
| `/output/{n}/gain`               | f    | x   | On outputs with Room EQ: volume correction |
| `/output/{n}/reflevel`           | f    |     | Index, depends on device                   |
| `/output/{n}/volume`             | f    |     |                                            |
| `/output/{n}/faderlin`           | f    |     | Fader position, scaled 0..1                |
| `/output/{n}/pan`                | f    |     |                                            |
| `/output/{n}/crossfeed`          | f    |     |                                            |
| `/output/{n}/loopback`           | f    |     |                                            |
| `/output/{n}/talkbacksel`        | f    |     |                                            |
| `/output/{n}/delay`              | f    | x   |                                            |
| `/output/{n}/lowcut/enable`      | f    |     |                                            |
| `/output/{n}/lowcut/freq`        | f    |     |                                            |
| `/output/{n}/lowcut/slope`       | f    |     |                                            |
| `/output/{n}/eq/enable`          | f    |     |                                            |
| `/output/{n}/eq/band1gain`       | f    |     |                                            |
| `/output/{n}/eq/band1freq`       | f    |     |                                            |
| `/output/{n}/eq/band1q`          | f    |     |                                            |
| `/output/{n}/eq/band2gain`       | f    |     |                                            |
| `/output/{n}/eq/band2freq`       | f    |     |                                            |
| `/output/{n}/eq/band2q`          | f    |     |                                            |
| `/output/{n}/eq/band3gain`       | f    |     |                                            |
| `/output/{n}/eq/band3freq`       | f    |     |                                            |
| `/output/{n}/eq/band3q`          | f    |     |                                            |
| `/output/{n}/eq/band1type`       | f    |     | Index                                      |
| `/output/{n}/eq/band3type`       | f    |     | Index                                      |
| `/output/{n}/dynamics/enable`    | f    |     |                                            |
| `/output/{n}/dynamics/attack`    | f    |     |                                            |
| `/output/{n}/dynamics/release`   | f    |     |                                            |
| `/output/{n}/dynamics/compthres` | f    |     |                                            |
| `/output/{n}/dynamics/compratio` | f    |     |                                            |
| `/output/{n}/dynamics/expthres`  | f    |     |                                            |
| `/output/{n}/dynamics/expratio`  | f    |     |                                            |
| `/output/{n}/autolevel/enable`   | f    |     |                                            |
| `/output/{n}/autolevel/maxgain`  | f    |     |                                            |
| `/output/{n}/autolevel/headroom` | f    |     |                                            |
| `/output/{n}/autolevel/risetime` | f    |     |                                            |
| `/output/{n}/roomeq/enable`      | f    |     |                                            |
| `/output/{n}/roomeq/band1gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band1freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band1q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band2gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band2freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band2q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band3gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band3freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band3q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band4gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band4freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band4q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band5gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band5freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band5q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band6gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band6freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band6q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band7gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band7freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band7q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band8gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band8freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band8q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band9gain`   | f    | x   |                                            |
| `/output/{n}/roomeq/band9freq`   | f    | x   |                                            |
| `/output/{n}/roomeq/band9q`      | f    | x   |                                            |
| `/output/{n}/roomeq/band1type`   | f    | x   | Index                                      |
| `/output/{n}/roomeq/band8type`   | f    | x   | Index                                      |
| `/output/{n}/roomeq/band9type`   | f    | x   | Index                                      |

---

## Reverb FX

| Path                | Type | Comment |
| ------------------- | ---- | ------- |
| `/reverb/enable`    | f    |         |
| `/reverb/type`      | f    | Index   |
| `/reverb/predelay`  | f    |         |
| `/reverb/lowcut`    | f    |         |
| `/reverb/roomscale` | f    |         |
| `/reverb/attack`    | f    |         |
| `/reverb/hold`      | f    |         |
| `/reverb/release`   | f    |         |
| `/reverb/highcut`   | f    |         |
| `/reverb/time`      | f    |         |
| `/reverb/highdamp`  | f    |         |
| `/reverb/smooth`    | f    |         |
| `/reverb/volume`    | f    |         |
| `/reverb/width`     | f    |         |

---

## Echo FX

| Path             | Type | Comment |
| ---------------- | ---- | ------- |
| `/echo/enable`   | f    |         |
| `/echo/type`     | f    | Index   |
| `/echo/delay`    | f    |         |
| `/echo/feedback` | f    |         |
| `/echo/highcut`  | f    |         |
| `/echo/volume`   | f    |         |
| `/echo/width`    | f    |         |

---

## Control Room

| Path                        | Type | Comment |
| --------------------------- | ---- | ------- |
| `/controlroom/mainout`      | f    |         |
| `/controlroom/mainoutb`     | f    |         |
| `/controlroom/phones1`      | f    |         |
| `/controlroom/phones2`      | f    |         |
| `/controlroom/phones3`      | f    |         |
| `/controlroom/phones4`      | f    |         |
| `/controlroom/mainmono`     | f    |         |
| `/controlroom/dimreduction` | f    |         |
| `/controlroom/dim`          | f    |         |
| `/controlroom/recallvolume` | f    |         |
| `/controlroom/recall`       |      |         |
| `/controlroom/talkback`     | f    |         |
| `/controlroom/cuechan`      | f    |         |
| `/controlroom/externalin`   | f    |         |
| `/controlroom/linkab`       | f    |         |
| `/controlroom/speakerb`     | f    |         |
| `/controlroom/mutefx`       | f    |         |

---

## DURec

| Path              | Type | Comment                                                                            |
| ----------------- | ---- | ---------------------------------------------------------------------------------- |
| `/durec/play`     | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/pause`    | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/stop`     | (f)  | Receive only; ignored if value < 0.5; to stop record: send 2 times or value > 10.0 |
| `/durec/record`   | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/next`     | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/previous` | (f)  | Receive only; ignored if value < 0.5                                               |

---

## Global Controls

| Path          | Type | Comment                              |
| ------------- | ---- | ------------------------------------ |
| `/globalmute` | f    |                                      |
| `/globalsolo` | f    |                                      |
| `/undo`       | (f)  | Receive only; ignored if value < 0.5 |
| `/redo`       | (f)  | Receive only; ignored if value < 0.5 |
| `/sendall`    | (f)  | Receive only; ignored if value < 0.5 |

---

## Groups

| Path              | Type | Comment |
| ----------------- | ---- | ------- |
| `/mutegroup/{n}`  | f    | on/off  |
| `/sologroup/{n}`  | f    | on/off  |
| `/fadergroup/{n}` | f    | on/off  |

---

## Send Channel (Receive Only)

| Path                | Type | Comment                              |
| ------------------- | ---- | ------------------------------------ |
| `/sendchan/in/{n}`  | (f)  | Receive only; ignored if value < 0.5 |
| `/sendchan/pb/{n}`  | (f)  | Receive only; ignored if value < 0.5 |
| `/sendchan/out/{n}` | (f)  | Receive only; ignored if value < 0.5 |

---

## Snapshots

| Path                 | Type | Comment                                                                 |
| -------------------- | ---- | ----------------------------------------------------------------------- |
| `/snapshot/{n}/load` | (f)  | Receive only; ignored if value < 0.5                                    |
| `/snapshot/{n}/save` | (f)  | Receive only; ignored if value < 0.5? <mark> not implemented yet</mark> |

---

## Level Meters (Send Only)

| Path             | Type | Comment                    |
| ---------------- | ---- | -------------------------- |
| `/level/in/{n}`  | f    | Peak level [dB], send only |
| `/level/pb/{n}`  | f    | Peak level [dB], send only |
| `/level/out/{n}` | f    | Peak level [dB], send only |

---

## Status (Send Only)

| Path                 | Type | Comment                         |
| -------------------- | ---- | ------------------------------- |
| `/status/device`     | s    | Device name                     |
| `/status/connection` | f    | 0 = disconnected, 1 = connected |
| `/status/dsp`        | f    | DSP load                        |

---

## Fader Curves for `faderlin`

```c
float CalcFaderDB(float inValue)
{
    float faderPos = inValue * 1023.0f;
    float dBValue;
    if (faderPos >= 649.0f)
        dBValue = faderPos * 0.0320855615f - 26.8235294118f;
    else
        dBValue = (faderPos * faderPos) * (-1.0f / 11033.0f) + faderPos * 0.1497326203f - 65.0f;
    if (dBValue < -64.9f)
        dBValue = GAINSUBMIXOFF;
    return dBValue;
}

float CalcFaderLin(float inValueDB)
{
    float faderPos;
    if (inValueDB >= -6.0f)
        faderPos = ((inValueDB + 26.8235294118f) * (1.0f / 0.0320855615f));
    else
        faderPos = (826.0f - sqrtf(-34869.0f - 11033.0f * inValueDB));
    return __minmax(0.0f, faderPos * (1.0f / 1023.0f), 1.0f);
}
```
