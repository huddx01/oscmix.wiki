# OSC Commands - TotalMix FX 2.1-alpha.2 Global OSC

> [!NOTE]
> This document is derived from the official RME documentation.
> Source: [RME Forum – TotalMix FX 2.1 Global OSC](https://forum.rme-audio.de/viewtopic.php?pid=249699#p249699)


**Date:** 2026-02-28  
**Status:** Preliminary – subject to change!!


---

> [!NOTE]
> **L/R:** In stereo channels the value differs for left and right channel. Right channel is addressed by channel number + 1; all other parameters are addressed by the left channel number.
> **(f):** No value necessary.
> Values are received also as T/F (1.0/0.0) and integer.
> Channel settings in Channel Layout are effective for Global OSC too – hidden channels may be received by option.
> Status is sent approximately 1 parameter per second.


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

```
/mix/'input'/in/'output'/fader
/mix/'input'/in/'output'/balpan
/mix/'input'/in/'output'/groupflags
/mix/'input'/in/'output'/solo
/mix/'input'/in/'output'/faderlin

/mix/'playback'/pb/'output'/fader
/mix/'playback'/pb/'output'/balpan
/mix/'playback'/pb/'output'/groupflags
/mix/'playback'/pb/'output'/solo
/mix/'playback'/pb/'output'/faderlin
```

| Parameter    | Type | L/R | Comment                                                          |
| ------------ | ---- | --- | ---------------------------------------------------------------- |
| `fader`      | f    |     | [dB], under-range until -300dB for Off                           |
| `balpan`     | f    |     | -1.0...+1.0                                                      |
| `groupflags` | f    |     | Bit 1..4: Mute 1..4, Bit 6..9: Solo 1..4, Bit 12..16: Fader 1..4 |
| `solo`       | f    |     |                                                                  |
| `faderlin`   | f    |     | Fader position, scaled 0..1, see Fader Curves section            |

---

## Input / Playback / Output Channel Parameters

Applies to `/input/`, `/playback/`, `/output/` prefixes.

| Parameter     | Type | L/R | Comment                                           |
| ------------- | ---- | --- | ------------------------------------------------- |
| `mute`        | f    |     |                                                   |
| `fxsend`      | f    |     |                                                   |
| `stereo`      | f    |     |                                                   |
| `record`      | f    |     |                                                   |
| `name`        | s    |     |                                                   |
| `playchan`    | f    |     | For stereo channels: consecutive channels in file |
| `msproc`      | f    |     |                                                   |
| `phase`       | f    | x   |                                                   |
| `width`       | f    |     |                                                   |
| `pfl`         | f    |     |                                                   |
| `gain`        | f    | x   | On outputs with Room EQ: volume correction        |
| `reflevel`    | f    |     | Index, depends on device                          |
| `48v`         | f    |     |                                                   |
| `instrument`  | f    |     |                                                   |
| `pad`         | f    |     |                                                   |
| `autoset`     | f    |     |                                                   |
| `volume`      | f    |     |                                                   |
| `faderlin`    | f    |     | Fader position, scaled 0..1                       |
| `pan`         | f    |     |                                                   |
| `fxreturn`    | f    |     |                                                   |
| `crossfeed`   | f    |     |                                                   |
| `loopback`    | f    |     |                                                   |
| `talkbacksel` | f    |     |                                                   |
| `delay`       | f    | x   |                                                   |

### Low Cut

| Parameter       | Type | Comment |
| --------------- | ---- | ------- |
| `lowcut/enable` | f    |         |
| `lowcut/freq`   | f    |         |
| `lowcut/slope`  | f    |         |

### EQ

| Parameter      | Type | Comment |
| -------------- | ---- | ------- |
| `eq/enable`    | f    |         |
| `eq/band1gain` | f    |         |
| `eq/band1freq` | f    |         |
| `eq/band1q`    | f    |         |
| `eq/band2gain` | f    |         |
| `eq/band2freq` | f    |         |
| `eq/band2q`    | f    |         |
| `eq/band3gain` | f    |         |
| `eq/band3freq` | f    |         |
| `eq/band3q`    | f    |         |
| `eq/band1type` | f    | Index   |
| `eq/band3type` | f    | Index   |

### Dynamics

| Parameter            | Type | Comment |
| -------------------- | ---- | ------- |
| `dynamics/enable`    | f    |         |
| `dynamics/attack`    | f    |         |
| `dynamics/release`   | f    |         |
| `dynamics/compthres` | f    |         |
| `dynamics/compratio` | f    |         |
| `dynamics/expthres`  | f    |         |
| `dynamics/expratio`  | f    |         |

### Auto Level

| Parameter            | Type | Comment |
| -------------------- | ---- | ------- |
| `autolevel/enable`   | f    |         |
| `autolevel/maxgain`  | f    |         |
| `autolevel/headroom` | f    |         |
| `autolevel/risetime` | f    |         |

### Room EQ (outputs only)

9 bands, each with gain / freq / q. Types for bands 1, 8, 9.

| Parameter          | Type | L/R | Comment |
| ------------------ | ---- | --- | ------- |
| `roomeq/enable`    | f    |     |         |
| `roomeq/band1gain` | f    | x   |         |
| `roomeq/band1freq` | f    | x   |         |
| `roomeq/band1q`    | f    | x   |         |
| `roomeq/band2gain` | f    | x   |         |
| `roomeq/band2freq` | f    | x   |         |
| `roomeq/band2q`    | f    | x   |         |
| `roomeq/band3gain` | f    | x   |         |
| `roomeq/band3freq` | f    | x   |         |
| `roomeq/band3q`    | f    | x   |         |
| `roomeq/band4gain` | f    | x   |         |
| `roomeq/band4freq` | f    | x   |         |
| `roomeq/band4q`    | f    | x   |         |
| `roomeq/band5gain` | f    | x   |         |
| `roomeq/band5freq` | f    | x   |         |
| `roomeq/band5q`    | f    | x   |         |
| `roomeq/band6gain` | f    | x   |         |
| `roomeq/band6freq` | f    | x   |         |
| `roomeq/band6q`    | f    | x   |         |
| `roomeq/band7gain` | f    | x   |         |
| `roomeq/band7freq` | f    | x   |         |
| `roomeq/band7q`    | f    | x   |         |
| `roomeq/band8gain` | f    | x   |         |
| `roomeq/band8freq` | f    | x   |         |
| `roomeq/band8q`    | f    | x   |         |
| `roomeq/band9gain` | f    | x   |         |
| `roomeq/band9freq` | f    | x   |         |
| `roomeq/band9q`    | f    | x   |         |
| `roomeq/band1type` | f    | x   | Index   |
| `roomeq/band8type` | f    | x   | Index   |
| `roomeq/band9type` | f    | x   | Index   |

---

## Reverb FX

| Parameter           | Type | Comment |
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

| Parameter        | Type | Comment |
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

| Address                     | Type | Comment |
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

| Address           | Type | Comment                                                                            |
| ----------------- | ---- | ---------------------------------------------------------------------------------- |
| `/durec/play`     | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/pause`    | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/stop`     | (f)  | Receive only; ignored if value < 0.5; to stop record: send 2 times or value > 10.0 |
| `/durec/record`   | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/next`     | (f)  | Receive only; ignored if value < 0.5                                               |
| `/durec/previous` | (f)  | Receive only; ignored if value < 0.5                                               |

---

## Global Controls

| Address       | Type | Comment                              |
| ------------- | ---- | ------------------------------------ |
| `/globalmute` | f    |                                      |
| `/globalsolo` | f    |                                      |
| `/undo`       | (f)  | Receive only; ignored if value < 0.5 |
| `/redo`       | (f)  | Receive only; ignored if value < 0.5 |
| `/sendall`    | (f)  | Receive only; ignored if value < 0.5 |

---

## Groups

| Address                | Type | Comment |
| ---------------------- | ---- | ------- |
| `/mutegroup/'number'`  | f    | on/off  |
| `/sologroup/'number'`  | f    | on/off  |
| `/fadergroup/'number'` | f    | on/off  |

---

## Send Channel (Receive Only)

| Address                   | Type | Comment                              |
| ------------------------- | ---- | ------------------------------------ |
| `/sendchan/in/'channel'`  | (f)  | Receive only; ignored if value < 0.5 |
| `/sendchan/pb/'channel'`  | (f)  | Receive only; ignored if value < 0.5 |
| `/sendchan/out/'channel'` | (f)  | Receive only; ignored if value < 0.5 |

---

## Snapshots

| Address                   | Type | Comment                              |
| ------------------------- | ---- | ------------------------------------ |
| `/snapshot/'number'/load` | (f)  | Receive only; ignored if value < 0.5 |
| `/snapshot/'number'/save` | (f)  | Receive only; ignored if value < 0.5 |

---

## Level Meters (Send Only)

| Address                | Type | Comment                    |
| ---------------------- | ---- | -------------------------- |
| `/level/in/'channel'`  | f    | Peak level [dB], send only |
| `/level/pb/'channel'`  | f    | Peak level [dB], send only |
| `/level/out/'channel'` | f    | Peak level [dB], send only |

---

## Status (Send Only)

| Address              | Type | Comment                         |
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
