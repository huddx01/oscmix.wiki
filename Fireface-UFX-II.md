# Fireface UFX II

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

### Outputs

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 05A0     | AN 1 volume                | 1/10 fixed point, -65.0dB-6.0dB            |
| 05A1     | AN 1 balance               | -100-100                                   |
| 05A2     | AN 1 mute                  | 0=off 1=on                                 |
| 05A3     | AN 1 fx return             | 1/10 fixed point, -65.0dB-0.0dB            |
| 05A4     | AN 1 stereo                | 0=off 1=on                                 |
| 05A5     | AN 1 record                | 0=off 1=on                                 |
| 05A6     | AN 1 play channel          | 0=off 1=1/2 2=2/3 ... 59=59/60             |
| 05A7     | AN 1 phase invert          | 0=off 1=invert                             |
| 05A8     | AN 1 level                 | 0=-10dBV, 1=+4dBu, 2=Hi Gain 3=+24dBu      |
| 05A9     | AN 1 crossfeed             | 0=off, 1-5                                 |
| 05AA     | AN 1 ?                     |                                            |
| 05AB     | AN 1 volume cal.           | 1/100 fixed point, -24.00dB-3.00dB         |
| 05AC     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 05AD     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 05AE     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 05AF     | AN 1 eq enabled            | 0=off 1=on                                 |
| 05B0     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf 2=High Pass 3=Low Pass  |
| 05B1     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 05B2     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 05B3     | AN 1 eq band 1 q           | 1/10 fixed point, 0.4-9.9                  |
| 05B4     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 05B5     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 05B6     | AN 1 eq band 2 q           | 1/10 fixed point, 0.4-9.9                  |
| 05B7     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass 3=High Pass |
| 05B8     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 05B9     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 05BA     | AN 1 eq band 3 q           | 1/10 fixed point, 0.4-9.9                  |
| 05BB     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 05BC     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 05BD     | AN 1 dynamics attack       | 0-200                                      |
| 05BE     | AN 1 dynamics release      | 100-999                                    |
| 05BF     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 05C0     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 05C1     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 05C2     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 05C3     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 05C4     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 05C5     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 05C6     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |
| 05D0     | AN 2 volume                | 1/10 fixed point, -65.0-6.0                |
| ...      | ...                        | ...                                        |
| 0600     | AN 3                       |                                            |
| 0630     | AN 4                       |                                            |
| 0660     | AN 5                       |                                            |
| 0690     | AN 6                       |                                            |
| 06C0     | AN 7                       |                                            |
| 06F0     | AN 8                       |                                            |
| 0720     | PH 9                       |                                            |
| 0750     | PH 10                      |                                            |
| 0780     | PH 11                      |                                            |
| 07B0     | PH 12                      |                                            |
| 07E0     | AES L                      |                                            |
| 0810     | AES R                      |                                            |
| 0840     | ADAT 1                     |                                            |
| 0870     | ADAT 2                     |                                            |
| 08A0     | ADAT 3                     |                                            |
| 08D0     | ADAT 4                     |                                            |
| 0900     | ADAT 5                     |                                            |
| 0930     | ADAT 6                     |                                            |
| 0960     | ADAT 7                     |                                            |
| 0990     | ADAT 8                     |                                            |
| 09C0     | ADAT 9                     |                                            |
| 09F0     | ADAT 10                    |                                            |
| 0A20     | ADAT 11                    |                                            |
| 0A50     | ADAT 12                    |                                            |
| 0A80     | ADAT 13                    |                                            |
| 0AB0     | ADAT 14                    |                                            |
| 0AE0     | ADAT 15                    |                                            |
| 0B10     | ADAT 16                    |                                            |

### Playbacks

| Register | Description       | Details                         |
| -------- | ----------------- | ------------------------------- |
| 0B40     | AN 1 mute         | 0=off 1=on                      |
| 0B41     | AN 1 fx send      | 1/10 fixed point, -65.0dB-0.0dB |
| 0B42     | AN 1 stereo       | 0=off 1=on                      |
| 0B43     | AN 1 width        | 1/100 fixed point, -1.00-1.00   |
| 0B44     | AN 1 ms proc      | 0=off 1=on                      |
| 0B45     | AN 1 phase invert | 0=off 1=on                      |
| 0B4A     | AN 2              |                                 |
| 0B54     | AN 3              |                                 |
| 0B5E     | AN 4              |                                 |
| 0B68     | AN 5              |                                 |
| 0B72     | AN 6              |                                 |
| 0B7C     | AN 7              |                                 |
| 0B86     | AN 8              |                                 |
| 0B90     | PH 9              |                                 |
| 0B9A     | PH 10             |                                 |
| 0BA4     | PH 11             |                                 |
| 0BAE     | PH 12             |                                 |
| 0BB8     | AES L             |                                 |
| 0BC2     | AES R             |                                 |
| 0BCC     | ADAT 1            |                                 |
| 0BD6     | ADAT 2            |                                 |
| 0BE0     | ADAT 3            |                                 |
| 0BEA     | ADAT 4            |                                 |
| 0BF4     | ADAT 5            |                                 |
| 0BFE     | ADAT 6            |                                 |
| 0C08     | ADAT 7            |                                 |
| 0C12     | ADAT 8            |                                 |

### Channel Names

| Register | Description      | Details |
| -------- | ---------------- | ------- |
|          | **Inputs**       |         |
| 2800     | AN 1 name[0:1]   |         |
| 2801     | AN 1 name[2:3]   |         |
| 2802     | AN 1 name[4:5]   |         |
| 2803     | AN 1 name[6:7]   |         |
| 2804     | AN 1 name[8:9]   |         |
| 2805     | AN 1 name[10:11] |         |
| 2808     | AN 2 name        |         |
| 2810     | AN 3 name        |         |
| 2818     | AN 4 name        |         |
| 2820     | AN 5 name        |         |
| 2828     | AN 6 name        |         |
| 2830     | AN 7 name        |         |
| 2838     | AN 8 name        |         |
| 2940     | Mic 9 name       |         |
| 2948     | Mic 10 name      |         |
| 2950     | Mic 11 name      |         |
| 2958     | Mic 12 name      |         |
| 2960     | AES L name       |         |
| 2968     | AES R name       |         |
| 2970     | ADAT 1           |         |
| 2978     | ADAT 2           |         |
| 2980     | ADAT 3           |         |
| 2988     | ADAT 4           |         |
| 2990     | ADAT 5           |         |
| 2998     | ADAT 6           |         |
| 29A0     | ADAT 7           |         |
| 29A8     | ADAT 8           |         |
| 29B0     | ADAT 9           |         |
| 29B8     | ADAT 10          |         |
| 29C0     | ADAT 11          |         |
| 29C8     | ADAT 12          |         |
| 29D0     | ADAT 13          |         |
| 29D8     | ADAT 14          |         |
| 29E0     | ADAT 15          |         |
| 29E8     | ADAT 16          |         |
|          | **Outputs**      |         |
| 28F0     | AN 1 name        |         |
| 28F8     | AN 2 name        |         |
| 2900     | AN 3 name        |         |
| 2908     | AN 4 name        |         |
| 2910     | AN 5 name        |         |
| 2918     | AN 6 name        |         |
| 2920     | AN 7 name        |         |
| 2928     | AN 8 name        |         |
| 2930     | PH 9 name        |         |
| 2938     | PH 10 name       |         |
| 2940     | PH 11 name       |         |
| 2948     | PH 12 name       |         |
| 2950     | AES L name       |         |
| 2958     | AES R name       |         |
| 2960     | ADAT 1           |         |
| 2968     | ADAT 2           |         |
| 2970     | ADAT 3           |         |
| 2978     | ADAT 4           |         |
| 2980     | ADAT 5           |         |
| 2988     | ADAT 6           |         |
| 2990     | ADAT 7           |         |
| 2998     | ADAT 8           |         |
| 29A0     | ADAT 9           |         |
| 29A8     | ADAT 10          |         |
| 29B0     | ADAT 11          |         |
| 29B8     | ADAT 12          |         |
| 29C0     | ADAT 13          |         |
| 29C8     | ADAT 14          |         |
| 29D0     | ADAT 15          |         |
| 29D8     | ADAT 16          |         |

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

| Register        | Description              | Details                                    |
| --------------- | ------------------------ | ------------------------------------------ |
| 3426[R]/30A0[W] | AN 1 delay               | 1/100 fixed point, 0.00ms-42.50ms          |
| 3427[R]/30A1[W] | AN 1 room EQ enable      | 0=off 1=on                                 |
| 3428[R]/30A2[W] | AN 1 room EQ band 1 type | 0=Bell 1=Low Shelf 2=High Pass 3=Low Pass  |
| 3429[R]/30A3[W] | AN 1 room EQ band 1 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 342A[R]/30A4[W] | AN 1 room EQ band 1 freq | 20Hz-20000Hz                               |
| 342B[R]/30A5[W] | AN 1 room EQ band 1 q    | 0.4-9.9                                    |
| 342C[R]/30A6[W] | AN 1 room EQ band 2 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 342D[R]/30A7[W] | AN 1 room EQ band 2 freq | 20Hz-20000Hz                               |
| 342E[R]/30A8[W] | AN 1 room EQ band 2 q    | 0.4-9.9                                    |
| 342F[R]/30A9[W] | AN 1 room EQ band 3 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3430[R]/30AA[W] | AN 1 room EQ band 3 freq | 20Hz-20000Hz                               |
| 3431[R]/30AB[W] | AN 1 room EQ band 3 q    | 0.4-9.9                                    |
| 3432[R]/30AC[W] | AN 1 room EQ band 4 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3433[R]/30AD[W] | AN 1 room EQ band 4 freq | 20Hz-20000Hz                               |
| 3434[R]/30AE[W] | AN 1 room EQ band 4 q    | 0.4-9.9                                    |
| 3435[R]/30AF[W] | AN 1 room EQ band 5 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3436[R]/30B0[W] | AN 1 room EQ band 5 freq | 20Hz-20000Hz                               |
| 3437[R]/30B1[W] | AN 1 room EQ band 5 q    | 0.4-9.9                                    |
| 3438[R]/30B2[W] | AN 1 room EQ band 6 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3439[R]/30B3[W] | AN 1 room EQ band 6 freq | 20Hz-20000Hz                               |
| 343A[R]/30B4[W] | AN 1 room EQ band 6 q    | 0.4-9.9                                    |
| 343B[R]/30B5[W] | AN 1 room EQ band 7 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 343C[R]/30B6[W] | AN 1 room EQ band 7 freq | 20Hz-20000Hz                               |
| 343D[R]/30B7[W] | AN 1 room EQ band 7 q    | 0.4-9.9                                    |
| 343E[R]/30B8[W] | AN 1 room EQ band 8 type | 0=Bell 1=High Shelf 2=Low Pass 3=High Pass |
| 343F[R]/30B9[W] | AN 1 room EQ band 8 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3440[R]/30BA[W] | AN 1 room EQ band 8 freq | 20Hz-20000Hz                               |
| 3441[R]/30BB[W] | AN 1 room EQ band 8 q    | 0.4-9.9                                    |
| 3442[R]/30BC[W] | AN 1 room EQ band 9 type | 0=Bell 1=High Shelf 2=Low Pass 3=High Pass |
| 3443[R]/30BD[W] | AN 1 room EQ band 9 gain | 1/10 fixed point, -20.0dB-20.0dB           |
| 3444[R]/30BE[W] | AN 1 room EQ band 9 freq | 20Hz-20000Hz                               |
| 3445[R]/30BF[W] | AN 1 room EQ band 9 q    | 0.4-9.9                                    |
| 3446[R]/30C0[W] | AN 2 room EQ             |                                            |
| 3466[R]/30E0[W] | AN 3 room EQ             |                                            |
| 3486[R]/3100[W] | AN 4 room EQ             |                                            |
| 34A6[R]/3120[W] | AN 5 room EQ             |                                            |
| 34C6[R]/3140[W] | AN 6 room EQ             |                                            |
| 34E6[R]/3160[W] | AN 7 room EQ             |                                            |
| 3506[R]/3180[W] | AN 8 room EQ             |                                            |
| 3526[R]/31A0[W] | PH 9 room EQ             |                                            |
| 3546[R]/31C0[W] | PH 10 room EQ            |                                            |
| 3566[R]/31E0[W] | PH 11 room EQ            |                                            |
| 3586[R]/3200[W] | PH 12 room EQ            |                                            |
| 35A6[R]/3220[W] | AES L room EQ            |                                            |
| 35C6[R]/3240[W] | AES R room EQ            |                                            |
| 35E6[R]/3260[W] | ADAT 1 room EQ           |                                            |
| 3606[R]/3280[W] | ADAT 2 room EQ           |                                            |
| 3626[R]/32A0[W] | ADAT 3 room EQ           |                                            |
| 3646[R]/32C0[W] | ADAT 4 room EQ           |                                            |
| 3666[R]/32E0[W] | ADAT 5 room EQ           |                                            |
| 3686[R]/3300[W] | ADAT 6 room EQ           |                                            |
| 36A6[R]/3320[W] | ADAT 7 room EQ           |                                            |
| 36C6[R]/3340[W] | ADAT 8 room EQ           |                                            |
| 36E6[R]/3360[W] | ADAT 9 room EQ           |                                            |
| 3706[R]/3380[W] | ADAT 10 room EQ          |                                            |
| 3726[R]/33A0[W] | ADAT 11 room EQ          |                                            |
| 3746[R]/33C0[W] | ADAT 12 room EQ          |                                            |
| 3766[R]/33E0[W] | ADAT 13 room EQ          |                                            |
| 3786[R]/3400[W] | ADAT 14 room EQ          |                                            |
| 37A6[R]/3420[W] | ADAT 15 room EQ          |                                            |
| 37C6[R]/3440[W] | ADAT 16 room EQ          |                                            |

### Control Room

| Register | Description   | Details                                   |
| -------- | ------------- | ----------------------------------------- |
| 3050     | main out      | 0=off 1=AN 1/2 2=AN 3/4 ... 14=ADAT 15/16 |
| 3051     | mute mono     | 0=off 1=on                                |
| 3052     | mute enable   | 0=off 1=on                                |
| 3053     | main out dim  | 1/10 fixed point, -65.0dB-0.0dB           |
| 3054     | dim           | 0=off 1=on                                |
| 3055     | recall volume | 1/10 fixed point, -65.0dB-0.0dB           |

### Clock

| Register | Description             | Details                                                                    |
| -------- | ----------------------- | -------------------------------------------------------------------------- |
| 3064     | clock source            | 0=Internal 1=Word Clock 2=AES 3=ADAT 1 4=ADAT 2                            |
| 3065     | sample rate             | 0=32000 1=44100 2=48000 3=64000 4=88200 5=96000 6=128000 7=176400 8=192000 |
| 3066     | word clock single speed | 0=off 1=on                                                                 |
| 3067     | word clock term         | 0=off 1=on                                                                 |

### Hardware

| Register                | Description            | Details                                                           |
| ----------------------- | ---------------------- | ----------------------------------------------------------------- |
| 3078                    | AES input              | 0=XLR 1=Optical 2                                                 |
| 3079[R]/3087[W](-E)     | optical out 1          | 0=ADAT 1=SPDIF                                                    |
| 307A[R]/3088[W](-E)     | optical out 2          | 0=ADAT 1=SPDIF 2=AES                                              |
| 307B[R]/307A[W](-1)     | SPDIF Output           | 0=Consumer 1=Professional                                         |
| 307C[R]/307B[W](-1)     | CC (or Interface) Mode | 0=off 1=on                                                        |
| 307D[R]/307C[W](-1)     | CC Routing             | 0=24ch. 1=Phones                                                  |
| 307E[R]/307D[W](-1)     | standalone MIDI        | 0=off 1=MIDI 1 2=MIDI 2                                           |
| 307F[R]/307E[W](-1)     | standalone ARC         | 0=volume 1=1s op 2=normal                                         |
| 3080[R]/307F[W](-1)     | Lock Keys              | 0=off 1=Keys op 2=All                                             |
| 3081[R]/3080[W](-1)     | Remap Keys             | 0=off 1=on                                                        |
| 3082[R]/3081[W](-1)     | MIC / GAIN             | 0=Default 1=Setup ... 0x0021=TotalMix                             |
| 3083[R]/3082[W](-1)     | REC / PLAY             | 0=Default 1=Setup ... 0x0021=TotalMix                             |
| 3084[R]/3083[W](-1)     | CHAN / MIX             | 0=Default 1=Setup ... 0x0021=TotalMix                             |
| 3085[R]/3084[W](-1)     | SETUP / REV            | 0=Default 1=Setup ... 0x0021=TotalMix                             |
| 3086[R]/3085[W](-1)     | LCD contrast           | -20 to 20 (-20=0xFFEC, -1=0xFFFF, 0=0x0000, 1= 0x0001, 20=0x0014) |
| 3200                    | DSP version/load       | [0:7]=DSP load [8:15]=DSP version                                 |
| 3201                    | DSP function available |                                                                   |
| 3202                    | DSP function overload  | [8:15]=channel                                                    |
| 3203                    | ARC encoder delta      |                                                                   |
| 3D43?                   | standalone MIDI        |                                                                   |
| 3D44?                   | CC-mode                | 0=off 1=on                                                        |
| 3D45?                   | standalone ARC         |                                                                   |

### State

| Register | Description    | Details                                                                 |
| -------- | -------------- | ----------------------------------------------------------------------- |
| 3E00     | cue            | FFFF=no cue, [0:7]=cue to [8:15]=cue from                               |
| 3E02     | ARC USB LEDs   |                                                                         |
| 3E03     | dump registers | 234A                                                                    |
| 3E06     | store state    | 0910=slot 1 0911=slot 2 0912=slot 3 0913=slot 4 0914=slot 5 0915=slot 6 |
| 3E07     | ?              | set to 7 by totalmix on startup                                         |
| 3E08     | time           | [0:7]=minute [8:15]=hour                                                |
| 3E09     | date           | [0:4]=day [5:8]=month [9:13]=year - 2000                                |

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
| 4780     | PB AN 1 → AN 1/2     |                                               |
| 47C0     | PB AN 2 → AN 1/2     |                                               |
| 4800     | PB AN 3 → AN 1/2     |                                               |
| 4840     | PB AN 4 → AN 1/2     |                                               |
| 4880     | PB AN 5 → AN 1/2     |                                               |
| 48C0     | PB AN 6 → AN 1/2     |                                               |
| 4900     | PB AN 7 → AN 1/2     |                                               |
| 4940     | PB AN 8 → AN 1/2     |                                               |
| 4980     | PB Mic 9 → AN 1/2    |                                               |
| 49C0     | PB Mic 10 → AN 1/2   |                                               |
| 4A00     | PB Mic 11 → AN 1/2   |                                               |
| 4A40     | PB Mic 12 → AN 1/2   |                                               |
| 4A80     | PB AES L → AN 1/2    |                                               |
| 4AC0     | PB AES R → AN 1/2    |                                               |
| 4B00     | PB ADAT 1 → AN 1/2   |                                               |
| 4B40     | PB ADAT 2 → AN 1/2   |                                               |
| 4B80     | PB ADAT 3 → AN 1/2   |                                               |
| 4BC0     | PB ADAT 4 → AN 1/2   |                                               |
| 4C00     | PB ADAT 5 → AN 1/2   |                                               |
| 4C40     | PB ADAT 6 → AN 1/2   |                                               |
| 4C80     | PB ADAT 7 → AN 1/2   |                                               |
| 4CC0     | PB ADAT 8 → AN 1/2   |                                               |

#### Mixer value format

    [0-13]    vol: 1/10 fixed point, -300.0 for -inf; pan: -100-100
    [14]    0=vol 1=pan
    [15]    channel 2
