# Fireface UFX+

## USB-mode (not verified yet)

In USB-mode, registers are set by the host through bulk endpoint 5, and the device notifies the host of updates through bulk endpoint 10. Levels are sent from the unit through bulk endpoint 4.
URB control requests are used for hardware related settings.


## Registers

### Inputs

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 0000     | AN 1 mute                  | 0=off 1=on                                 |
| 0001     | AN 1 fx send               | 1/10 fixed point, -65.0dB-0.0dB            |
| 0002     | AN 1 stereo                | 0=off 1=on                                 |
| 0003     | AN 1 record                | 0=off 1=on                                 |
| 0004     | AN 1 play channel          | 0=off 1=1/2 2=2/3 ... 59=59/60             |
| 0005     | AN 1 width                 | 1/100 fixed point, -1.00-1.00              |
| 0006     | AN 1 msproc                | 0=off 1=on                                 |
| 0007     | AN 1 phase invert          | 0=off 1=on                                 |
| 0008     | AN 1 gain                  | 1/10 fixed point, 0.0dB-12.0dB             |
| 0009     | AN 1 level                 | 0=+4dBu 1=Lo Gain                          |
| 000C     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 000D     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 000E     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 000F     | AN 1 eq enabled            | 0=off 1=on                                 |
| 0010     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf 2=High Pass 3=Low Pass  |
| 0011     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 0012     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 0013     | AN 1 eq band 1 q           | 1/10 fixed point, 0.4-9.9                  |
| 0014     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 0015     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 0016     | AN 1 eq band 2 q           | 1/10 fixed point, 0.4-9.9                  |
| 0017     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass 3=High Pass |
| 0018     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 0019     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 001A     | AN 1 eq band 3 q           | 1/10 fixed point, 0.4-9.9                  |
| 001B     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 001C     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 001D     | AN 1 dynamics attack       | 0-200                                      |
| 001E     | AN 1 dynamics release      | 100-999                                    |
| 001F     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 0020     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 0021     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 0022     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 0023     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 0024     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 0025     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 0026     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |
| 0030     | AN 2 mute                  | 0=off 1=on                                 |
| ...      | ...                        | ...                                        |
| 0060     | AN 3                       |                                            |
| 0090     | AN 4                       |                                            |
| 00C0     | AN 5                       |                                            |
| 00F0     | AN 6                       |                                            |
| 0120     | AN 7                       |                                            |
| 0150     | AN 8                       |                                            |
| 0180     | Mic 9                      |                                            |
| 0189     | Mic 9 48v                  | 0=off 1=on                                 |
| 018A     | Mic 9 hi-z                 | 0=off 1=on                                 |
| 018B     | Mic 9 autoset              | 0=off 1=on                                 |
| 01B0     | Mic 10                     |                                            |
| 01E0     | Mic 11                     |                                            |
| 0210     | Mic 12                     |                                            |
| 0240     | AES L                      |                                            |
| 0270     | AES R                      |                                            |
| 02A0     | ADAT 1                     |                                            |
| 02D0     | ADAT 2                     |                                            |
| 0300     | ADAT 3                     |                                            |
| 0330     | ADAT 4                     |                                            |
| 0360     | ADAT 5                     |                                            |
| 0390     | ADAT 6                     |                                            |
| 03C0     | ADAT 7                     |                                            |
| 03F0     | ADAT 8                     |                                            |
| 0420     | ADAT 9                     |                                            |
| 0450     | ADAT 10                    |                                            |
| 0480     | ADAT 11                    |                                            |
| 04B0     | ADAT 12                    |                                            |
| 04E0     | ADAT 13                    |                                            |
| 0510     | ADAT 14                    |                                            |
| 0540     | ADAT 15                    |                                            |
| 0570     | ADAT 16                    |                                            |
| 05A0     | MA 1                       |                                            |
| 05D0     | MA 2                       |                                            |
| 0600     | MA 3                       |                                            |
| 0630     | MA 4                       |                                            |
| 0660     | MA 5                       |                                            |
| 0690     | MA 6                       |                                            |
| 06C0     | MA 7                       |                                            |
| 06F0     | MA 8                       |                                            |
| 0720     | MA 9                       |                                            |
| 0750     | MA 10                      |                                            |
| 0780     | MA 11                      |                                            |
| 07B0     | MA 12                      |                                            |
| 07E0     | MA 13                      |                                            |
| 0810     | MA 14                      |                                            |
| 0840     | MA 15                      |                                            |
| 0870     | MA 16                      |                                            |
| 08A0     | MA 17                      |                                            |
| 08D0     | MA 18                      |                                            |
| 0900     | MA 19                      |                                            |
| 0930     | MA 20                      |                                            |
| 0960     | MA 21                      |                                            |
| 0990     | MA 22                      |                                            |
| 09C0     | MA 23                      |                                            |
| 09F0     | MA 24                      |                                            |
| 0A20     | MA 25                      |                                            |
| 0A50     | MA 26                      |                                            |
| 0A80     | MA 27                      |                                            |
| 0AB0     | MA 28                      |                                            |
| 0AE0     | MA 29                      |                                            |
| 0B10     | MA 30                      |                                            |
| 0B40     | MA 31                      |                                            |
| 0B70     | MA 32                      |                                            |
| 0BA0     | MA 33                      |                                            |
| 0BD0     | MA 34                      |                                            |
| 0C00     | MA 35                      |                                            |
| 0C30     | MA 36                      |                                            |
| 0C60     | MA 37                      |                                            |
| 0C90     | MA 38                      |                                            |
| 0CC0     | MA 39                      |                                            |
| 0CF0     | MA 40                      |                                            |
| 0D20     | MA 41                      |                                            |
| 0D50     | MA 42                      |                                            |
| 0D80     | MA 43                      |                                            |
| 0DB0     | MA 44                      |                                            |
| 0DE0     | MA 45                      |                                            |
| 0E10     | MA 46                      |                                            |
| 0E40     | MA 47                      |                                            |
| 0E70     | MA 48                      |                                            |
| 0EA0     | MA 49                      |                                            |
| 0ED0     | MA 50                      |                                            |
| 0F00     | MA 51                      |                                            |
| 0F30     | MA 52                      |                                            |
| 0F60     | MA 53                      |                                            |
| 0F90     | MA 54                      |                                            |
| 0FC0     | MA 55                      |                                            |
| 0FF0     | MA 56                      |                                            |
| 1020     | MA 57                      |                                            |
| 1050     | MA 58                      |                                            |
| 1080     | MA 59                      |                                            |
| 10B0     | MA 60                      |                                            |
| 10E0     | MA 61                      |                                            |
| 1110     | MA 62                      |                                            |
| 1140     | MA 63                      |                                            |
| 1170     | MA 64                      |                                            |

### Outputs

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 11A0     | AN 1 volume                | 1/10 fixed point, -65.0dB-6.0dB            |
| 11A1     | AN 1 balance               | -100-100                                   |
| 11A2     | AN 1 mute                  | 0=off 1=on                                 |
| 11A3     | AN 1 fx return             | 1/10 fixed point, -65.0dB-0.0dB            |
| 11A4     | AN 1 stereo                | 0=off 1=on                                 |
| 11A5     | AN 1 record                | 0=off 1=on                                 |
| 11A6     | AN 1 play channel          | 0=off 1=1/2 2=2/3 ... 59=59/60             |
| 11A7     | AN 1 phase invert          | 0=off 1=invert                             |
| 11A8     | AN 1 level                 | 0=-10dBV, 1=+4dBu, 2=Hi Gain 3=+24dBu      |
| 11A9     | AN 1 crossfeed             | 0=off, 1-5                                 |
| 11AA     | AN 1 ?                     |                                            |
| 11AB     | AN 1 volume cal.           | 1/100 fixed point, -24.00dB-3.00dB         |
| 11AC     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 11AD     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 11AE     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 11AF     | AN 1 eq enabled            | 0=off 1=on                                 |
| 11B0     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf 2=High Pass 3=Low Pass  |
| 11B1     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 11B2     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 11B3     | AN 1 eq band 1 q           | 1/10 fixed point, 0.4-9.9                  |
| 11B4     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 11B5     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 11B6     | AN 1 eq band 2 q           | 1/10 fixed point, 0.4-9.9                  |
| 11B7     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass 3=High Pass |
| 11B8     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 11B9     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 11BA     | AN 1 eq band 3 q           | 1/10 fixed point, 0.4-9.9                  |
| 11BB     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 11BC     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 11BD     | AN 1 dynamics attack       | 0-200                                      |
| 11BE     | AN 1 dynamics release      | 100-999                                    |
| 11BF     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 11C0     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 11C1     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 11C2     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 11C3     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 11C4     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 11C5     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 11C6     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |
| 11D0     | AN 2 volume                | 1/10 fixed point, -65.0-6.0                |
| ...      | ...                        | ...                                        |
| 1200     | AN 3                       |                                            |
| 1230     | AN 4                       |                                            |
| 1260     | AN 5                       |                                            |
| 1290     | AN 6                       |                                            |
| 12C0     | AN 7                       |                                            |
| 12F0     | AN 8                       |                                            |
| 1320     | PH 9                       |                                            |
| 1350     | PH 10                      |                                            |
| 1380     | PH 11                      |                                            |
| 13B0     | PH 12                      |                                            |
| 13E0     | AES L                      |                                            |
| 1410     | AES R                      |                                            |
| 1440     | ADAT 1                     |                                            |
| 1470     | ADAT 2                     |                                            |
| 14A0     | ADAT 3                     |                                            |
| 14D0     | ADAT 4                     |                                            |
| 1500     | ADAT 5                     |                                            |
| 1530     | ADAT 6                     |                                            |
| 1560     | ADAT 7                     |                                            |
| 1590     | ADAT 8                     |                                            |
| 15C0     | ADAT 9                     |                                            |
| 15F0     | ADAT 10                    |                                            |
| 1620     | ADAT 11                    |                                            |
| 1650     | ADAT 12                    |                                            |
| 1680     | ADAT 13                    |                                            |
| 16B0     | ADAT 14                    |                                            |
| 16E0     | ADAT 15                    |                                            |
| 1710     | ADAT 16                    |                                            |
| 1740     | MA 1                       |                                            |
| 1770     | MA 2                       |                                            |
| 17A0     | MA 3                       |                                            |
| 17D0     | MA 4                       |                                            |
| 1800     | MA 5                       |                                            |
| 1830     | MA 6                       |                                            |
| 1860     | MA 7                       |                                            |
| 1890     | MA 8                       |                                            |
| 18C0     | MA 9                       |                                            |
| 18F0     | MA 10                      |                                            |
| 1920     | MA 11                      |                                            |
| 1950     | MA 12                      |                                            |
| 1980     | MA 13                      |                                            |
| 19B0     | MA 14                      |                                            |
| 19E0     | MA 15                      |                                            |
| 1A10     | MA 16                      |                                            |
| 1A40     | MA 17                      |                                            |
| 1A70     | MA 18                      |                                            |
| 1AA0     | MA 19                      |                                            |
| 1AD0     | MA 20                      |                                            |
| 1B00     | MA 21                      |                                            |
| 1B30     | MA 22                      |                                            |
| 1B60     | MA 23                      |                                            |
| 1B90     | MA 24                      |                                            |
| 1BC0     | MA 25                      |                                            |
| 1BF0     | MA 26                      |                                            |
| 1C20     | MA 27                      |                                            |
| 1C50     | MA 28                      |                                            |
| 1C80     | MA 29                      |                                            |
| 1CB0     | MA 30                      |                                            |
| 1CE0     | MA 31                      |                                            |
| 1D10     | MA 32                      |                                            |
| 1D40     | MA 33                      |                                            |
| 1D70     | MA 34                      |                                            |
| 1DA0     | MA 35                      |                                            |
| 1DD0     | MA 36                      |                                            |
| 1E00     | MA 37                      |                                            |
| 1E30     | MA 38                      |                                            |
| 1E60     | MA 39                      |                                            |
| 1E90     | MA 40                      |                                            |
| 1EC0     | MA 41                      |                                            |
| 1EF0     | MA 42                      |                                            |
| 1F20     | MA 43                      |                                            |
| 1F50     | MA 44                      |                                            |
| 1F80     | MA 45                      |                                            |
| 1FB0     | MA 46                      |                                            |
| 1FE0     | MA 47                      |                                            |
| 2010     | MA 48                      |                                            |
| 2040     | MA 49                      |                                            |
| 2070     | MA 50                      |                                            |
| 20A0     | MA 51                      |                                            |
| 20D0     | MA 52                      |                                            |
| 2100     | MA 53                      |                                            |
| 2130     | MA 54                      |                                            |
| 2160     | MA 55                      |                                            |
| 2190     | MA 56                      |                                            |
| 21C0     | MA 57                      |                                            |
| 21F0     | MA 58                      |                                            |
| 2220     | MA 59                      |                                            |
| 2250     | MA 60                      |                                            |
| 2280     | MA 61                      |                                            |
| 22B0     | MA 62                      |                                            |
| 22E0     | MA 63                      |                                            |
| 2310     | MA 64                      |                                            |

### Playbacks

| Register | Description       | Details                         |
| -------- | ----------------- | ------------------------------- |
| 2340     | AN 1 mute         | 0=off 1=on                      |
| 2341     | AN 1 fx send      | 1/10 fixed point, -65.0dB-0.0dB |
| 2342     | AN 1 stereo       | 0=off 1=on                      |
| 2343     | AN 1 width        | 1/100 fixed point, -1.00-1.00   |
| 2344     | AN 1 ms proc      | 0=off 1=on                      |
| 2345     | AN 1 phase invert | 0=off 1=on                      |
| 234A     | AN 2              |                                 |
| 2354     | AN 3              |                                 |
| 235E     | AN 4              |                                 |
| 2368     | AN 5              |                                 |
| 2372     | AN 6              |                                 |
| 237C     | AN 7              |                                 |
| 2386     | AN 8              |                                 |
| 2390     | PH 9              |                                 |
| 239A     | PH 10             |                                 |
| 23A4     | PH 11             |                                 |
| 23AE     | PH 12             |                                 |
| 23B8     | AES L             |                                 |
| 23C2     | AES R             |                                 |
| 23CC     | ADAT 1            |                                 |
| 23D6     | ADAT 2            |                                 |
| 23E0     | ADAT 3            |                                 |
| 23EA     | ADAT 4            |                                 |
| 23F4     | ADAT 5            |                                 |
| 23FE     | ADAT 6            |                                 |
| 2408     | ADAT 7            |                                 |
| 2412     | ADAT 8            |                                 |
| 241C     | ADAT 9            |                                 |
| 2426     | ADAT 10           |                                 |

### Reverb

| Register | Description       | Details                                                                                                                                                              |
| -------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3000     | reverb enabled    | 0=off 1=on                                                                                                                                                           |
| 3001     | reverb type       | 0=Small Room 1=Medium Room 2=Large Room 3=Walls 4=Shorty 5=Attack 6=Swagger 7=Old School 8=Echoistic 9=8plus9 10=Grand Wide 11=Thicker 12=Envelope 13=Gated 14=Space |
| 3002     | reverb predelay   | 0-999                                                                                                                                                                |
| 3003     | reverb low cut    | 20Hz-500Hz                                                                                                                                                           |
| 3004     | reverb room scale | 1/100 fixed point, 0.50-2.00 (type 0-11 only)                                                                                                                        |
| 3005     | reverb attack     | 5-400 (envelope only)                                                                                                                                                |
| 3006     | reverb hold       | 5-400 (envelope, gated only)                                                                                                                                         |
| 3007     | reverb release    | 5-500 (envelope, gated only)                                                                                                                                         |
| 3008     | reverb high cut   | 2000Hz-20000Hz                                                                                                                                                       |
| 3009     | reverb time       | 1/10 fixed point 0.1-4.9 (classic only)                                                                                                                              |
| 300A     | reverb high damp  | 2000Hz-20000Hz (classic only)                                                                                                                                        |
| 300B     | reverb smooth     | 0-100                                                                                                                                                                |
| 300C     | reverb volume     | 1/10 fixed point, -65.0dB-6.0dB                                                                                                                                      |
| 300D     | reverb width      | 1/100 fixed point, 0.00-1.00                                                                                                                                         |

### Echo

| Register | Description     | Details                                  |
| -------- | --------------- | ---------------------------------------- |
| 3014     | echo enabled    | 0=off 1=on                               |
| 3015     | echo type       | 0=Stereo Echo 1=Stereo Cross 2=Pong Echo |
| 3016     | echo delay time | 1/100 fixed point, 0.00-2.00             |
| 3017     | echo feedback   | 0-100                                    |
| 3018     | echo high cut   | 0=off 1=16k 2=12k 3=8k 4=4k 5=2k         |
| 3019     | echo volume     | 1/10 fixed point, -65.0dB-6.0dB          |
| 301A     | echo width      | 1/100 fixed point, 0.00-1.00             |

### Room EQ

| Register            | Description              | Details                                    | Notes                   |
| ------------------- | ------------------------ | ------------------------------------------ | ----------------------- |
| 3426[R]/30A0[W]     | AN 1 delay               | 1/100 fixed point, 0.00ms–42.50ms          | 1F(31) Regs per Channel |
| 3427[R]/30A1[W]     | AN 1 room EQ enable      | 0=off 1=on                                 |                         |
| 3428[R]/30A2[W]     | AN 1 room EQ band 1 type | 0=Bell 1=Low Shelf 2=High Pass 3=Low Pass  |                         |
| 3429[R]/30A3[W]     | AN 1 room EQ band 1 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 342A[R]/30A4[W]     | AN 1 room EQ band 1 freq | 20Hz–20000Hz                               |                         |
| 342B[R]/30A5[W]     | AN 1 room EQ band 1 q    | 0.4–9.9                                    |                         |
| 342C[R]/30A6[W]     | AN 1 room EQ band 2 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 342D[R]/30A7[W]     | AN 1 room EQ band 2 freq | 20Hz–20000Hz                               |                         |
| 342E[R]/30A8[W]     | AN 1 room EQ band 2 q    | 0.4–9.9                                    |                         |
| 342F[R]/30A9[W]     | AN 1 room EQ band 3 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3430[R]/30AA[W]     | AN 1 room EQ band 3 freq | 20Hz–20000Hz                               |                         |
| 3431[R]/30AB[W]     | AN 1 room EQ band 3 q    | 0.4–9.9                                    |                         |
| 3432[R]/30AC[W]     | AN 1 room EQ band 4 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3433[R]/30AD[W]     | AN 1 room EQ band 4 freq | 20Hz–20000Hz                               |                         |
| 3434[R]/30AE[W]     | AN 1 room EQ band 4 q    | 0.4–9.9                                    |                         |
| 3435[R]/30AF[W]     | AN 1 room EQ band 5 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3436[R]/30B0[W]     | AN 1 room EQ band 5 freq | 20Hz–20000Hz                               |                         |
| 3437[R]/30B1[W]     | AN 1 room EQ band 5 q    | 0.4–9.9                                    |                         |
| 3438[R]/30B2[W]     | AN 1 room EQ band 6 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3439[R]/30B3[W]     | AN 1 room EQ band 6 freq | 20Hz–20000Hz                               |                         |
| 343A[R]/30B4[W]     | AN 1 room EQ band 6 q    | 0.4–9.9                                    |                         |
| 343B[R]/30B5[W]     | AN 1 room EQ band 7 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 343C[R]/30B6[W]     | AN 1 room EQ band 7 freq | 20Hz–20000Hz                               |                         |
| 343D[R]/30B7[W]     | AN 1 room EQ band 7 q    | 0.4–9.9                                    |                         |
| 343E[R]/30B8[W]     | AN 1 room EQ band 8 type | 0=Bell 1=High Shelf 2=Low Pass 3=High Pass |                         |
| 343F[R]/30B9[W]     | AN 1 room EQ band 8 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3440[R]/30BA[W]     | AN 1 room EQ band 8 freq | 20Hz–20000Hz                               |                         |
| 3441[R]/30BB[W]     | AN 1 room EQ band 8 q    | 0.4–9.9                                    |                         |
| 3442[R]/30BC[W]     | AN 1 room EQ band 9 type | 0=Bell 1=High Shelf 2=Low Pass 3=High Pass |                         |
| 3443[R]/30BD[W]     | AN 1 room EQ band 9 gain | 1/10 fixed point, -20.0dB–20.0dB           |                         |
| 3444[R]/30BE[W]     | AN 1 room EQ band 9 freq | 20Hz–20000Hz                               |                         |
| 3445[R]/30BF[W]     | AN 1 room EQ band 9 q    | 0.4–9.9                                    |                         |
| ...                 | ...                      | ...                                        |                         |
| 3446[R]/30C0[W]     | AN 2 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3447[R]/30C1[W]     | AN 2 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3466[R]/30E0[W]     | AN 3 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3467[R]/30E1[W]     | AN 3 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3486[R]/3100[W]     | AN 4 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3487[R]/3101[W]     | AN 4 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 34A6[R]/3120[W]     | AN 5 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 34A7[R]/3121[W]     | AN 5 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 34C6[R]/3140[W]     | AN 6 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 34C7[R]/3141[W]     | AN 6 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 34E6[R]/3160[W]     | AN 7 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 34E7[R]/3161[W]     | AN 7 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3506[R]/3180[W]     | AN 8 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3507[R]/3181[W]     | AN 8 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3526[R]/31A0[W]     | PH 9 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3527[R]/31A1[W]     | PH 9 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3546[R]/31C0[W]     | PH 10 delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3547[R]/31C1[W]     | PH 10 room EQ enable     | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3566[R]/31E0[W]     | PH 11 delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3567[R]/31E1[W]     | PH 11 room EQ enable     | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3586[R]/3200[W]     | PH 12 delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3587[R]/3201[W]     | PH 12 room EQ enable     | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 35A6[R]/3220[W]     | AES L delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 35A7[R]/3221[W]     | AES L room EQ enable     | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 35C6[R]/3240[W]     | AES R delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 35C7[R]/3241[W]     | AES R room EQ enable     | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 35E6[R]/3260[W]     | ADAT 1 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 35E7[R]/3261[W]     | ADAT 1 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3606[R]/3280[W]     | ADAT 2 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3607[R]/3281[W]     | ADAT 2 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3626[R]/32A0[W]     | ADAT 3 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3627[R]/32A1[W]     | ADAT 3 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3646[R]/32C0[W]     | ADAT 4 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3647[R]/32C1[W]     | ADAT 4 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3666[R]/32E0[W]     | ADAT 5 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3667[R]/32E1[W]     | ADAT 5 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3686[R]/3300[W]     | ADAT 6 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3687[R]/3301[W]     | ADAT 6 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 36A6[R]/3320[W]     | ADAT 7 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 36A7[R]/3321[W]     | ADAT 7 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 36C6[R]/3340[W]     | ADAT 8 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 36C7[R]/3341[W]     | ADAT 8 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 36E6[R]/3360[W]     | ADAT 9 delay             | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 36E7[R]/3361[W]     | ADAT 9 room EQ enable    | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3706[R]/3380[W]     | ADAT 10 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3707[R]/3381[W]     | ADAT 10 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3726[R]/33A0[W]     | ADAT 11 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3727[R]/33A1[W]     | ADAT 11 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3746[R]/33C0[W]     | ADAT 12 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3747[R]/33C1[W]     | ADAT 12 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3766[R]/33E0[W]     | ADAT 13 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3767[R]/33E1[W]     | ADAT 13 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3786[R]/3400[W]     | ADAT 14 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3787[R]/3401[W]     | ADAT 14 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 37A6[R]/3420[W]     | ADAT 15 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 37A7[R]/3421[W]     | ADAT 15 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 37C6[R]/3440[W]     | ADAT 16 delay            | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 37C7[R]/3441[W]     | ADAT 16 room EQ enable   | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 37E6[R]/3460[W]     | MA 1 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 37E7[R]/3461[W]     | MA 1 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ...                      | ...                                        |                         |
| 3806[R]/3480[W]     | MA 2 delay               | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3807[R]/3481[W]     | MA 2 room EQ enable      | 0=off 1=on                                 |                         |
| ...                 | ... (MA 3 ... MA 63)     | ...                                        |                         |
| 3FC6[R]/3C40[W]     | MA 64 delay              | 1/100 fixed point, 0.00ms–42.50ms          |                         |
| 3FC7[R]/3C41[W]     | MA 64 room EQ enable     | 0=off 1=on                                 |                         |
| **3FE5[R]/3C5F[W]** | MA 64 room EQ band 9 q   | 0.4–9.9                                    | **Last room EQ Reg**    |

### Control Room

| Register | Description   | Details                                 |
| -------- | ------------- | --------------------------------------- |
| 3050     | main out      | 0=off 1=AN 1/2 2=AN 3/4 ... 46=MA 63/64 |
| 3051     | mute mono     | 0=off 1=on                              |
| 3052     | mute enable   | 0=off 1=on                              |
| 3053     | main out dim  | 1/10 fixed point, -65.0dB-0.0dB         |
| 3054     | dim           | 0=off 1=on                              |
| 3055     | recall volume | 1/10 fixed point, -65.0dB-0.0dB         |

### Clock

| Register | Description             | Details                                                                    |
| -------- | ----------------------- | -------------------------------------------------------------------------- |
| 3064     | clock source            | 0=Internal 1=Word Clock 2=AES 3=ADAT 1 4=ADAT 2 5=MADI O 6=MADI C          |
| 3065     | sample rate             | 0=32000 1=44100 2=48000 3=64000 4=88200 5=96000 6=128000 7=176400 8=192000 |
| 3066     | word clock single speed | 0=off 1=on                                                                 |
| 3067     | word clock term         | 0=off 1=on                                                                 |

### Hardware

| Register | Description            | Details                                   |
| -------- | ---------------------- | ----------------------------------------- |
| 3078     | AES input              | 0=XLR 1=Optical 2                         |
| 307A     | AES channel status     | 0=Consumer 1=Professional                 |
| 307E     | standalone MIDI        | 0=off 1=MIDI 1 2=MIDI 2 3=MIDI O 4=MIDI C |
| 307F     | standalone ARC         | 0=volume 1=1s op 2=normal                 |
| 3080     | lock keys              |                                           |
| 3081     | remap keys             |                                           |
| 3082     | program key 01         |                                           |
| 3083     | program key 02         |                                           |
| 3084     | program key 03         |                                           |
| 3085     | program key 04         |                                           |
| 3086     | LCD contrast           |                                           |
| 3087     | optical out 1          | 0=ADAT 1=SPDIF                            |
| 3088     | optical out 2          | 0=ADAT 1=SPDIF 2=AES                      |
| 308C     | MADI input             | 0=Optical 1=Coaxial 2=Auto 3=Split        |
| 308D     | MADI output            | 0=Optical 1=Mirror 2=Split                |
| 308E     | MADI frames            | 0=96k 1=48k                               |
| 308F     | MADI format            | 0=64 channels 1=56 channels               |
| 3200     | DSP version/load       | [0:7]=DSP load [8:15]=DSP version         |
| 3201     | DSP function available |                                           |
| 3202     | DSP function overload  | [8:15]=channel                            |
| 3203     | ARC encoder delta      |                                           |
| 3D43?    | standalone MIDI        |                                           |
| 3D44?    | CC-mode                | 0=off 1=on                                |
| 3D45?    | standalone ARC         |                                           |

### State

| Register | Description    | Details                                                                 |
| -------- | -------------- | ----------------------------------------------------------------------- |
| 3E00     | cue            | FFFF=no cue, [0:7]=cue to [8:15]=cue from                               |
| 3E02     | ARC USB LEDs   |                                                                         |
| 3E04     | dump registers | 67CD                                                                    |
| 3E06     | store state    | 0910=slot 1 0911=slot 2 0912=slot 3 0913=slot 4 0914=slot 5 0915=slot 6 |
| 3E07     | ?              | set to 3 by totalmix on startup                                         |
| 3E08     | time           | [0:7]=minute [8:15]=hour                                                |
| 3E09     | date           | [0:4]=day [5:8]=month [9:13]=year - 2000                                |

### DUREC [W] - guess for now

| Register | Description     | Details                                                                                                          |
| -------- | --------------- | ---------------------------------------------------------------------------------------------------------------- |
| 3E9A     | Play Control    | 0x8120=STOP RECORD, 0x8121=STOP, 0x8122=RECORD, 0x8123=PLAY/PAUSE                                                |
| 3E9B     | Delete          | INT, INDEX WITH HIGH BIT SET                                                                                     |
| 3E9C     | Track Select    | INT                                                                                                              |
| 3E9D     | Seek            | INT, SECONDS                                                                                                     |
| 3E9E     | Track Next/Prev | 0=PREVIOUS, 1=NEXT                                                                                               |
| 3E9F     | Next Track      | 0xFFFF=STOP, 0x8000=TRACK 1, 0x8001=TRACK 2, ...                                                                 |
| 3EA0     | Play Mode       | 0x8000=SINGLE, 0x8001=UFX SINGLE, 0x8002=CONTINUOUS, 0x8003=SINGLE NEXT, 0x8004=REPEAT SINGLE, 0x8005=REPEAT ALL |


### DUREC STATUS [R] - guess for now

| Register | Description              | Details                                                                                                                             |
| -------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| 3580     | System State             | [0:3] 0=NO MEDIA, 2=INITIALIZING, 3=DELETING?, 5=STOPPED, 6=RECORDING, A=PLAYING  [4:7] ?  [8:15] PROGRESS BAR, 00=0%, 41=100%      |
| 3581     | Playback/Record Position | —                                                                                                                                   |
| 3582     | Unknown                  | —                                                                                                                                   |
| 3583     | USB Load/Errors          | [0:7] ERRORS  [8:15] LOAD %                                                                                                         |
| 3584     | Total Space              | GB * 16                                                                                                                             |
| 3585     | Free Space               | GB * 16                                                                                                                             |
| 3586     | Total Tracks             | —                                                                                                                                   |
| 3587     | Selected Track           | —                                                                                                                                   |
| 3588     | Next Track / Play Mode   | [0:11] NEXT TRACK (FFF=NONE)  [12:15] PLAY MODE: 0=SINGLE, 1=UFX SINGLE, 2=CONTINUOUS, 3=SINGLE NEXT, 4=REPEAT SINGLE, 5=REPEAT ALL |
| 3589     | Remaining Record Time    | —                                                                                                                                   |
| 358A     | Track Info               | 0xFFFF=NAME OF LAST PLAYED TRACK AND PENDING RECORD TRACKS / SAMPLE RATE                                                            |
| 358B     | Filename [0:1]           | —                                                                                                                                   |
| 358C     | Filename [2:3]           | —                                                                                                                                   |
| 358D     | Filename [4:5]           | —                                                                                                                                   |
| 358E     | Filename [6:7]           | —                                                                                                                                   |
| 358F     | Sample Rate / Channels   | [0:7]=SAMPLE RATE ENUM, [8:15]=CHANNELS                                                                                             |
| 3590     | Track Length             | —                                                                                                                                   |

---


### Mixer

| Register | Description          | Details                                       |
| -------- | -------------------- | --------------------------------------------- |
| 4000     | IN AN 1 → AN 1/2     | see [Mixer value format](#mixer-value-format) |
| 4001     | IN AN 1 → AN 3/4     |                                               |
| 4002     | IN AN 1 → AN 5/6     |                                               |
| 4003     | IN AN 1 → AN 7/8     |                                               |
| 4004     | IN AN 1 → PH 9/10    |                                               |
| 4005     | IN AN 1 → PH 11/12   |                                               |
| 4006     | IN AN 1 → AES L/R    |                                               |
| 4007     | IN AN 1 → ADAT 1/2   |                                               |
| 4008     | IN AN 1 → ADAT 3/4   |                                               |
| 4009     | IN AN 1 → ADAT 5/6   |                                               |
| 400A     | IN AN 1 → ADAT 7/8   |                                               |
| 400B     | IN AN 1 → ADAT 9/10  |                                               |
| 400C     | IN AN 1 → ADAT 11/12 |                                               |
| 400D     | IN AN 1 → ADAT 13/14 |                                               |
| 400E     | IN AN 1 → ADAT 15/16 |                                               |
| 400F     | IN AN 1 → MA 1/2     |                                               |
| 4010     | IN AN 1 → MA 3/4     |                                               |
| 4011     | IN AN 1 → MA 5/6     |                                               |
| 4012     | IN AN 1 → MA 7/8     |                                               |
| 4013     | IN AN 1 → MA 9/10    |                                               |
| 4014     | IN AN 1 → MA 11/12   |                                               |
| 4015     | IN AN 1 → MA 13/14   |                                               |
| 4016     | IN AN 1 → MA 15/16   |                                               |
| 4017     | IN AN 1 → MA 17/18   |                                               |
| 4018     | IN AN 1 → MA 19/20   |                                               |
| 4019     | IN AN 1 → MA 21/22   |                                               |
| 401A     | IN AN 1 → MA 23/24   |                                               |
| 401B     | IN AN 1 → MA 25/26   |                                               |
| 401C     | IN AN 1 → MA 27/28   |                                               |
| 401D     | IN AN 1 → MA 29/30   |                                               |
| 401E     | IN AN 1 → MA 31/32   |                                               |
| 401F     | IN AN 1 → MA 33/34   |                                               |
| 4020     | IN AN 1 → MA 35/36   |                                               |
| 4021     | IN AN 1 → MA 37/38   |                                               |
| 4022     | IN AN 1 → MA 39/40   |                                               |
| 4023     | IN AN 1 → MA 41/42   |                                               |
| 4024     | IN AN 1 → MA 43/44   |                                               |
| 4025     | IN AN 1 → MA 45/46   |                                               |
| 4026     | IN AN 1 → MA 47/48   |                                               |
| 4027     | IN AN 1 → MA 49/50   |                                               |
| 4028     | IN AN 1 → MA 51/52   |                                               |
| 4029     | IN AN 1 → MA 53/54   |                                               |
| 402A     | IN AN 1 → MA 55/56   |                                               |
| 402B     | IN AN 1 → MA 57/58   |                                               |
| 402C     | IN AN 1 → MA 59/60   |                                               |
| 402D     | IN AN 1 → MA 61/62   |                                               |
| 402E     | IN AN 1 → MA 63/64   |                                               |
| 4040     | IN AN 2 → AN 1/2     |                                               |
| 4080     | IN AN 3 → AN 1/2     |                                               |
| 40C0     | IN AN 4 → AN 1/2     |                                               |
| 4100     | IN AN 5 → AN 1/2     |                                               |
| 4140     | IN AN 6 → AN 1/2     |                                               |
| 4180     | IN AN 7 → AN 1/2     |                                               |
| 41C0     | IN AN 8 → AN 1/2     |                                               |
| 4200     | IN Mic 9 → AN 1/2    |                                               |
| 4240     | IN Mic 10 → AN 1/2   |                                               |
| 4280     | IN Mic 11 → AN 1/2   |                                               |
| 42C0     | IN Mic 12 → AN 1/2   |                                               |
| 4300     | IN AES L → AN 1/2    |                                               |
| 4340     | IN AES R → AN 1/2    |                                               |
| 4380     | IN ADAT 1 → AN 1/2   |                                               |
| 43C0     | IN ADAT 2 → AN 1/2   |                                               |
| 4400     | IN ADAT 3 → AN 1/2   |                                               |
| 4440     | IN ADAT 4 → AN 1/2   |                                               |
| 4480     | IN ADAT 5 → AN 1/2   |                                               |
| 44C0     | IN ADAT 6 → AN 1/2   |                                               |
| 4500     | IN ADAT 7 → AN 1/2   |                                               |
| 4540     | IN ADAT 8 → AN 1/2   |                                               |
| 4580     | IN ADAT 9 → AN 1/2   |                                               |
| 45C0     | IN ADAT 10 → AN 1/2  |                                               |
| 4600     | IN ADAT 11 → AN 1/2  |                                               |
| 4640     | IN ADAT 12 → AN 1/2  |                                               |
| 4680     | IN ADAT 13 → AN 1/2  |                                               |
| 46C0     | IN ADAT 14 → AN 1/2  |                                               |
| 4700     | IN ADAT 15 → AN 1/2  |                                               |
| 4740     | IN ADAT 16 → AN 1/2  |                                               |
| 4780     | IN MA 1 → AN 1/2     |                                               |
| 47C0     | IN MA 2 → AN 1/2     |                                               |
| 4800     | IN MA 3 → AN 1/2     |                                               |
| 4840     | IN MA 4 → AN 1/2     |                                               |
| 4880     | IN MA 5 → AN 1/2     |                                               |
| 48C0     | IN MA 6 → AN 1/2     |                                               |
| 4900     | IN MA 7 → AN 1/2     |                                               |
| 4940     | IN MA 8 → AN 1/2     |                                               |
| 4980     | IN MA 9 → AN 1/2     |                                               |
| 49C0     | IN MA 10 → AN 1/2    |                                               |
| 4A00     | IN MA 11 → AN 1/2    |                                               |
| 4A40     | IN MA 12 → AN 1/2    |                                               |
| 4A80     | IN MA 13 → AN 1/2    |                                               |
| 4AC0     | IN MA 14 → AN 1/2    |                                               |
| 4B00     | IN MA 15 → AN 1/2    |                                               |
| 4B40     | IN MA 16 → AN 1/2    |                                               |
| 4B80     | IN MA 17 → AN 1/2    |                                               |
| 4BC0     | IN MA 18 → AN 1/2    |                                               |
| 4C00     | IN MA 19 → AN 1/2    |                                               |
| 4C40     | IN MA 20 → AN 1/2    |                                               |
| 4C80     | IN MA 21 → AN 1/2    |                                               |
| 4CC0     | IN MA 22 → AN 1/2    |                                               |
| 4D00     | IN MA 23 → AN 1/2    |                                               |
| 4D40     | IN MA 24 → AN 1/2    |                                               |
| 4D80     | IN MA 25 → AN 1/2    |                                               |
| 4DC0     | IN MA 26 → AN 1/2    |                                               |
| 4E00     | IN MA 27 → AN 1/2    |                                               |
| 4E40     | IN MA 28 → AN 1/2    |                                               |
| 4E80     | IN MA 29 → AN 1/2    |                                               |
| 4EC0     | IN MA 30 → AN 1/2    |                                               |
| 4F00     | IN MA 31 → AN 1/2    |                                               |
| 4F40     | IN MA 32 → AN 1/2    |                                               |
| 4F80     | IN MA 33 → AN 1/2    |                                               |
| 4FC0     | IN MA 34 → AN 1/2    |                                               |
| 5000     | IN MA 35 → AN 1/2    |                                               |
| 5040     | IN MA 36 → AN 1/2    |                                               |
| 5080     | IN MA 37 → AN 1/2    |                                               |
| 50C0     | IN MA 38 → AN 1/2    |                                               |
| 5100     | IN MA 39 → AN 1/2    |                                               |
| 5140     | IN MA 40 → AN 1/2    |                                               |
| 5180     | IN MA 41 → AN 1/2    |                                               |
| 51C0     | IN MA 42 → AN 1/2    |                                               |
| 5200     | IN MA 43 → AN 1/2    |                                               |
| 5240     | IN MA 44 → AN 1/2    |                                               |
| 5280     | IN MA 45 → AN 1/2    |                                               |
| 52C0     | IN MA 46 → AN 1/2    |                                               |
| 5300     | IN MA 47 → AN 1/2    |                                               |
| 5340     | IN MA 48 → AN 1/2    |                                               |
| 5380     | IN MA 49 → AN 1/2    |                                               |
| 53C0     | IN MA 50 → AN 1/2    |                                               |
| 5400     | IN MA 51 → AN 1/2    |                                               |
| 5440     | IN MA 52 → AN 1/2    |                                               |
| 5480     | IN MA 53 → AN 1/2    |                                               |
| 54C0     | IN MA 54 → AN 1/2    |                                               |
| 5500     | IN MA 55 → AN 1/2    |                                               |
| 5540     | IN MA 56 → AN 1/2    |                                               |
| 5580     | IN MA 57 → AN 1/2    |                                               |
| 55C0     | IN MA 58 → AN 1/2    |                                               |
| 5600     | IN MA 59 → AN 1/2    |                                               |
| 5640     | IN MA 60 → AN 1/2    |                                               |
| 5680     | IN MA 61 → AN 1/2    |                                               |
| 56C0     | IN MA 62 → AN 1/2    |                                               |
| 5700     | IN MA 63 → AN 1/2    |                                               |
| 5740     | IN MA 64 → AN 1/2    |                                               |
| 5780     | PB AN 1 → AN 1/2     |                                               |
| 57C0     | PB AN 2 → AN 1/2     |                                               |
| 5800     | PB AN 3 → AN 1/2     |                                               |
| 5840     | PB AN 4 → AN 1/2     |                                               |
| 5880     | PB AN 5 → AN 1/2     |                                               |
| 58C0     | PB AN 6 → AN 1/2     |                                               |
| 5900     | PB AN 7 → AN 1/2     |                                               |
| 5940     | PB AN 8 → AN 1/2     |                                               |
| 5980     | PB Mic 9 → AN 1/2    |                                               |
| 59C0     | PB Mic 10 → AN 1/2   |                                               |
| 5A00     | PB Mic 11 → AN 1/2   |                                               |
| 5A40     | PB Mic 12 → AN 1/2   |                                               |
| 5A80     | PB AES L → AN 1/2    |                                               |
| 5AC0     | PB AES R → AN 1/2    |                                               |
| 5B00     | PB ADAT 1 → AN 1/2   |                                               |
| 5B40     | PB ADAT 2 → AN 1/2   |                                               |
| 5B80     | PB ADAT 3 → AN 1/2   |                                               |
| 5BC0     | PB ADAT 4 → AN 1/2   |                                               |
| 5C00     | PB ADAT 5 → AN 1/2   |                                               |
| 5C40     | PB ADAT 6 → AN 1/2   |                                               |
| 5C80     | PB ADAT 7 → AN 1/2   |                                               |
| 5CC0     | PB ADAT 8 → AN 1/2   |                                               |
| 5D00     | PB ADAT 9 → AN 1/2   |                                               |
| 5D40     | PB ADAT 10 → AN 1/2  |                                               |

#### Mixer value format

    [0-13]    vol: 1/10 fixed point, -300.0 for -inf; pan: -100-100
    [14]    0=vol 1=pan
    [15]    channel 2
