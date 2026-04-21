# Fireface UFX

## USB-mode

In USB-mode, registers are set by the host through bulk endpoint 12, and the device notifies the host of updates through bulk endpoint 13. Levels are sent from the unit through bulk endpoint 5.
URB control requests are used for hardware related settings.

## Registers

### Inputs

#### Analog (Line)

##### In 1

| Register | Description                | Details                                    | Flags |
| -------- | -------------------------- | ------------------------------------------ | ----- |
| 0000     | AN 1 mute                  | 0=off 1=on                                 |       |
| 0001     | AN 1 fx send               | 1/10 fixed point, -65.0dB-0.0dB            |       |
| 0002     | AN 1 stereo                | 0=off 1=on                                 |       |
| 0003     | AN 1 record                | 0=off 1=on                                 |       |
| 0004     | AN 1 play channel          |                                            |       |
| 0005     | AN 1 msproc                | 0=off 1=on                                 |       |
| 0006     | AN 1 phase invert          | 0=off 1=on                                 |       |
| 0007     | AN 1 gain                  | ? further investigation needed: 1/10 fixed point, 0.0dB-12.0dB            |       |
| 0008     | AN 1 level                 | 0=-10dBV, 1=+4dBu 2=Lo Gain                           |       |
| 0020     | AN 1 low cut enabled       | 0=off 1=on                                 |       |
| 0021     | AN 1 low cut freq          | 20Hz-500Hz                                 |       |
| 0022     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |       |
| 0040     | AN 1 eq enabled            | 0=off 1=on                                 |       |
| 0041     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf                         |       |
| 0042     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 0043     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |       |
| 0044     | AN 1 eq band 1 q           | 1/10 fixed point                           |       |
| 0045     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 0046     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |       |
| 0047     | AN 1 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |       |
| 0048     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |       |
| 0049     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 004A     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |       |
| 004B     | AN 1 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |       |
| 0060     | AN 1 dynamics enabled      | 0=off 1=on                                 |       |
| 0061     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |       |
| 0062     | AN 1 dynamics attack       | 0-200                                      |       |
| 0063     | AN 1 dynamics release      | 100-999                                    |       |
| 0064     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |       |
| 0065     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |       |
| 0066     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |       |
| 0067     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |       |
| 0080     | AN 1 autolevel enabled     | 0=off 1=on                                 |       |
| 0081     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |       |
| 0082     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |       |
| 0083     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |       |

##### In 2

| Register | Description                | Details                                    | Flags |
| -------- | -------------------------- | ------------------------------------------ | ----- |
| 0100     | AN 2 mute                  | 0=off 1=on                                 |       |
| 0101     | AN 2 fx send               | 1/10 fixed point, -65.0dB-0.0dB            |       |
| 0102     | AN 2 stereo                | 0=off 1=on                                 |       |
| 0103     | AN 2 record                | 0=off 1=on                                 |       |
| 0104     | AN 2 play channel          |                                            |       |
| 0105     | AN 2 msproc                | 0=off 1=on                                 |       |
| 0106     | AN 2 phase invert          | 0=off 1=on                                 |       |
| 0107     | AN 2 gain                  | ? further investigation needed: 1/10 fixed point, 0.0dB-12.0dB             |       |
| 0108     | AN 2 level                 | 0=-10dBV, 1=+4dBu, 2=Lo Gain                          |       |
| 0120     | AN 2 low cut enabled       | 0=off 1=on                                 |       |
| 0121     | AN 2 low cut freq          | 20Hz-500Hz                                 |       |
| 0122     | AN 2 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |       |
| 0140     | AN 2 eq enabled            | 0=off 1=on                                 |       |
| 0141     | AN 2 eq band 1 type        | 0=Peak 1=Low Shelf                         |       |
| 0142     | AN 2 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 0143     | AN 2 eq band 1 freq        | 20Hz-20000Hz                               |       |
| 0144     | AN 2 eq band 1 q           | 1/10 fixed point                           |       |
| 0145     | AN 2 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 0146     | AN 2 eq band 2 freq        | 20Hz-20000Hz                               |       |
| 0147     | AN 2 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |       |
| 0148     | AN 2 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |       |
| 0149     | AN 2 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |       |
| 014A     | AN 2 eq band 3 freq        | 20Hz-20000Hz                               |       |
| 014B     | AN 2 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |       |
| 0160     | AN 2 dynamics enabled      | 0=off 1=on                                 |       |
| 0161     | AN 2 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |       |
| 0162     | AN 2 dynamics attack       | 0-200                                      |       |
| 0163     | AN 2 dynamics release      | 100-999                                    |       |
| 0164     | AN 2 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |       |
| 0165     | AN 2 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |       |
| 0166     | AN 2 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |       |
| 0167     | AN 2 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |       |
| 0180     | AN 2 autolevel enabled     | 0=off 1=on                                 |       |
| 0181     | AN 2 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |       |
| 0182     | AN 2 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |       |
| 0183     | AN 2 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |       |

##### In 3-8

| Register | Description | Details    | Flags  |
| -------- | ----------- | ---------- | ------ |
| 0200     | AN 3 mute   | 0=off 1=on | ANALOG |
| 0300     | AN 4 mute   | 0=off 1=on | ANALOG |
| 0400     | AN 5 mute   | 0=off 1=on | ANALOG |
| 0500     | AN 6 mute   | 0=off 1=on | ANALOG |
| 0600     | AN 7 mute   | 0=off 1=on | ANALOG |
| 0700     | AN 8 mute   | 0=off 1=on | ANALOG |

#### Analog (Mic/Inst)

##### In 9

| Register | Description                      | Details                                    | Flags                                |
| -------- | -------------------------------- | ------------------------------------------ | ------------------------------------ |
| 0800     | Mic/Inst 9 mute                  | 0=off 1=on                                 | ANALOG, INPUT_HAS_48V, INPUT_HAS_HIZ |
| 0801     | Mic/Inst 9 fx send               | 1/10 fixed point, -65.0dB-0.0dB            |                                      |
| 0802     | Mic/Inst 9 stereo                | 0=off 1=on                                 |                                      |
| 0803     | Mic/Inst 9 record                | 0=off 1=on                                 |                                      |
| 0804     | Mic/Inst 9 play channel          |                                            |                                      |
| 0805     | Mic/Inst 9 msproc                | 0=off 1=on                                 |                                      |
| 0806     | Mic/Inst 9 phase invert          | 0=off 1=on                                 |                                      |
| 0807     | Mic/Inst 9 gain                  | 1/10 fixed point, 0.0dB(=PreAmp off), 10.0dB-65.0dB             |                                      |
| 0808     | Mic/Inst 9 48v                   | 0=off 1=on                                 |                                      |
| 0809     | Mic/Inst 9 hi-z                  | 0=off 1=on                                 |                                      |
| 0820     | Mic/Inst 9 low cut enabled       | 0=off 1=on                                 |                                      |
| 0821     | Mic/Inst 9 low cut freq          | 20Hz-500Hz                                 |                                      |
| 0822     | Mic/Inst 9 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |                                      |
| 0840     | Mic/Inst 9 eq enabled            | 0=off 1=on                                 |                                      |
| 0841     | Mic/Inst 9 eq band 1 type        | 0=Peak 1=Low Shelf                         |                                      |
| 0842     | Mic/Inst 9 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |                                      |
| 0843     | Mic/Inst 9 eq band 1 freq        | 20Hz-20000Hz                               |                                      |
| 0844     | Mic/Inst 9 eq band 1 q           | 1/10 fixed point                           |                                      |
| 0845     | Mic/Inst 9 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |                                      |
| 0846     | Mic/Inst 9 eq band 2 freq        | 20Hz-20000Hz                               |                                      |
| 0847     | Mic/Inst 9 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |                                      |
| 0848     | Mic/Inst 9 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |                                      |
| 0849     | Mic/Inst 9 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |                                      |
| 084A     | Mic/Inst 9 eq band 3 freq        | 20Hz-20000Hz                               |                                      |
| 084B     | Mic/Inst 9 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |                                      |
| 0860     | Mic/Inst 9 dynamics enabled      | 0=off 1=on                                 |                                      |
| 0861     | Mic/Inst 9 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |                                      |
| 0862     | Mic/Inst 9 dynamics attack       | 0-200                                      |                                      |
| 0863     | Mic/Inst 9 dynamics release      | 100-999                                    |                                      |
| 0864     | Mic/Inst 9 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |                                      |
| 0865     | Mic/Inst 9 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |                                      |
| 0866     | Mic/Inst 9 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |                                      |
| 0867     | Mic/Inst 9 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |                                      |
| 0880     | Mic/Inst 9 autolevel enabled     | 0=off 1=on                                 |                                      |
| 0881     | Mic/Inst 9 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |                                      |
| 0882     | Mic/Inst 9 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |                                      |
| 0883     | Mic/Inst 9 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |                                      |

##### In 10-12

| Register | Description      | Details    | Flags |
| -------- | ---------------- | ---------- | ----- |
| 0900     | Mic/Inst 10 mute | 0=off 1=on |       |
| 0A00     | Mic/Inst 11 mute | 0=off 1=on |       |
| 0B00     | Mic/Inst 12 mute | 0=off 1=on |       |

#### Digital (AES)

##### In 13

| Register | Description                 | Details                                    | Flags   |
| -------- | --------------------------- | ------------------------------------------ | ------- |
| 0C00     | AES L mute                  | 0=off 1=on                                 | DIGITAL |
| 0C01     | AES L fx send               | 1/10 fixed point, -65.0dB-0.0dB            |         |
| 0C02     | AES L stereo                | 0=off 1=on                                 |         |
| 0C03     | AES L record                | 0=off 1=on                                 |         |
| 0C04     | AES L play channel          |                                            |         |
| 0C05     | AES L msproc                | 0=off 1=on                                 |         |
| 0C06     | AES L phase invert          | 0=off 1=on                                 |         |
| 0C07     | AES L gain                  | 1/10 fixed point, 0.0dB-12.0dB             |         |
| 0C08     | AES L level                 | 0=+4dBu 1=Lo Gain                          |         |
| 0C20     | AES L low cut enabled       | 0=off 1=on                                 |         |
| 0C21     | AES L low cut freq          | 20Hz-500Hz                                 |         |
| 0C22     | AES L low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |         |
| 0C40     | AES L eq enabled            | 0=off 1=on                                 |         |
| 0C41     | AES L eq band 1 type        | 0=Peak 1=Low Shelf                         |         |
| 0C42     | AES L eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |         |
| 0C43     | AES L eq band 1 freq        | 20Hz-20000Hz                               |         |
| 0C44     | AES L eq band 1 q           | 1/10 fixed point                           |         |
| 0C45     | AES L eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |         |
| 0C46     | AES L eq band 2 freq        | 20Hz-20000Hz                               |         |
| 0C47     | AES L eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |         |
| 0C48     | AES L eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |         |
| 0C49     | AES L eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |         |
| 0C4A     | AES L eq band 3 freq        | 20Hz-20000Hz                               |         |
| 0C4B     | AES L eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |         |
| 0C60     | AES L dynamics enabled      | 0=off 1=on                                 |         |
| 0C61     | AES L dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |         |
| 0C62     | AES L dynamics attack       | 0-200                                      |         |
| 0C63     | AES L dynamics release      | 100-999                                    |         |
| 0C64     | AES L dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |         |
| 0C65     | AES L dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |         |
| 0C66     | AES L dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |         |
| 0C67     | AES L dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |         |
| 0C80     | AES L autolevel enabled     | 0=off 1=on                                 |         |
| 0C81     | AES L autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |         |
| 0C82     | AES L autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |         |
| 0C83     | AES L autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |         |

##### In 14

| Register | Description | Details    | Flags   |
| -------- | ----------- | ---------- | ------- |
| 0D00     | AES R mute  | 0=off 1=on | DIGITAL |

#### Digital (ADAT 1, ADAT 2)

##### In 15-30

| Register | Description  | Details    | Flags   |
| -------- | ------------ | ---------- | ------- |
| 0E00     | ADAT 1 mute  | 0=off 1=on | DIGITAL |
| 0F00     | ADAT 2 mute  | 0=off 1=on | DIGITAL |
| 1000     | ADAT 3 mute  | 0=off 1=on | DIGITAL |
| 1100     | ADAT 4 mute  | 0=off 1=on | DIGITAL |
| 1200     | ADAT 5 mute  | 0=off 1=on | DIGITAL |
| 1300     | ADAT 6 mute  | 0=off 1=on | DIGITAL |
| 1400     | ADAT 7 mute  | 0=off 1=on | DIGITAL |
| 1500     | ADAT 8 mute  | 0=off 1=on | DIGITAL |
| 1600     | ADAT 9 mute  | 0=off 1=on | DIGITAL |
| 1700     | ADAT 10 mute | 0=off 1=on | DIGITAL |
| 1800     | ADAT 11 mute | 0=off 1=on | DIGITAL |
| 1900     | ADAT 12 mute | 0=off 1=on | DIGITAL |
| 1A00     | ADAT 13 mute | 0=off 1=on | DIGITAL |
| 1B00     | ADAT 14 mute | 0=off 1=on | DIGITAL |
| 1C00     | ADAT 15 mute | 0=off 1=on | DIGITAL |
| 1D00     | ADAT 16 mute | 0=off 1=on | DIGITAL |

### Outputs

#### Analog (Line)

##### Out 1

| Register | Description                | Details                                    |
| -------- | -------------------------- | ------------------------------------------ |
| 1E00     | AN 1 volume                | 1/10 fixed point, -65.0dB-6.0dB            |
| 1E01     | AN 1 balance               | -100-100                                   |
| 1E02     | AN 1 mute                  | 0=off 1=on                                 |
| 1E03     | AN 1 fx return             | 1/10 fixed point, -65.0dB-0.0dB            |
| 1E04     | AN 1 stereo                | 0=off 1=on                                 |
| 1E05     | AN 1 record                | 0=off 1=on                                 |
| 1E06     | AN 1 play channel          |                                            |
| 1E07     | AN 1 phase invert          | 0=off 1=invert                             |
| 1E08     | AN 1 level                 | 0=-10dBV, 1=+4dBu, 2=Hi Gain               |
| 1E20     | AN 1 low cut enabled       | 0=off 1=on                                 |
| 1E21     | AN 1 low cut freq          | 20Hz-500Hz                                 |
| 1E22     | AN 1 low cut slope         | 0=6dB/oct 1=12dB/oct 2=18dB/oct 3=24dB/oct |
| 1E40     | AN 1 eq enabled            | 0=off 1=on                                 |
| 1E41     | AN 1 eq band 1 type        | 0=Peak 1=Low Shelf                         |
| 1E42     | AN 1 eq band 1 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E43     | AN 1 eq band 1 freq        | 20Hz-20000Hz                               |
| 1E44     | AN 1 eq band 1 q           | 1/10 fixed point                           |
| 1E45     | AN 1 eq band 2 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E46     | AN 1 eq band 2 freq        | 20Hz-20000Hz                               |
| 1E47     | AN 1 eq band 2 q           | 1/10 fixed point, 0.7-5.0                  |
| 1E48     | AN 1 eq band 3 type        | 0=Peak 1=High Shelf 2=Low Pass             |
| 1E49     | AN 1 eq band 3 gain        | 1/10 fixed point, -20.0dB-20.0dB           |
| 1E4A     | AN 1 eq band 3 freq        | 20Hz-20000Hz                               |
| 1E4B     | AN 1 eq band 3 q           | 1/10 fixed point, 0.7-5.0                  |
| 1E60     | AN 1 dynamics enabled      | 0=off 1=on                                 |
| 1E61     | AN 1 dynamics gain         | 1/10 fixed point, -30.0dB-30.0dB           |
| 1E62     | AN 1 dynamics attack       | 0-200                                      |
| 1E63     | AN 1 dynamics release      | 100-999                                    |
| 1E64     | AN 1 dynamics comp. thres. | 1/10 fixed point, -60.0dB-0.0dB            |
| 1E65     | AN 1 dynamics comp. ratio  | 1/10 fixed point, 1.0-10.0                 |
| 1E66     | AN 1 dynamics exp. thres.  | 1/10 fixed point, -99.0dB--20.0dB          |
| 1E67     | AN 1 dynamics exp. ratio   | 1/10 fixed point, 1.0-10.0                 |
| 1E80     | AN 1 autolevel enabled     | 0=off 1=on                                 |
| 1E81     | AN 1 autolevel max gain    | 1/10 fixed point, 0.0dB-18.0dB             |
| 1E82     | AN 1 autolevel headroom    | 1/10 fixed point, 3.0dB-12.0dB             |
| 1E83     | AN 1 autolevel rise time   | 1/10 fixed point, 0.1-9.9                  |

###### Out 1 Pb? Mirror (device→host only)

The 1EA0-1EB7 / 1EC0-1EC3 / 1EFE-1EFF block forms 30 entries that map onto
the 30 playback channels (24 contiguous + ADAT 11-14 at 1EC0-1EC3 + ADAT
15-16 at 1EFE-1EFF). Same encoding as the Out 1 Mix block below
(`[0:3]=? [4:15]=1/10 fixed point, signed 12-bit`).

Verified on live FF802 trace:
- Host **never** writes this area (filter `usbrme.register == 0x1ea0`
  shows EP 13 IN traffic only).
- Moving an Input fader for AN 1 writes 1EE0 + 4000 on EP 12 OUT and the
  device sends 1EA0 back on EP 13 IN.
- Moving a Playback fader writes only 4020 (matrix). Whether the device
  echoes 1EA0+ on Pb fader changes is not yet confirmed.

Best guess: device-side mirror of the playback contribution to this
output bus, asymmetric to the In Mix block (which is host-written).

| Register  | Description    | Details                                        |
| --------- | -------------- | ---------------------------------------------- |
| 1EA0      | Pb? AN 1       | [0:3]=? [4:15]=1/10 fixed point, -65.0dB-6.0dB |
| 1EA1      | Pb? AN 2       |                                                |
| 1EA2      | Pb? AN 3       |                                                |
| 1EA3      | Pb? AN 4       |                                                |
| 1EA4      | Pb? AN 5       |                                                |
| 1EA5      | Pb? AN 6       |                                                |
| 1EA6      | Pb? AN 7       |                                                |
| 1EA7      | Pb? AN 8       |                                                |
| 1EA8      | Pb? PH 9       |                                                |
| 1EA9      | Pb? PH 10      |                                                |
| 1EAA      | Pb? PH 11      |                                                |
| 1EAB      | Pb? PH 12      |                                                |
| 1EAC      | Pb? AES L      |                                                |
| 1EAD      | Pb? AES R      |                                                |
| 1EAE      | Pb? ADAT 1     |                                                |
| 1EAF      | Pb? ADAT 2     |                                                |
| 1EB0      | Pb? ADAT 3     |                                                |
| 1EB1      | Pb? ADAT 4     |                                                |
| 1EB2      | Pb? ADAT 5     |                                                |
| 1EB3      | Pb? ADAT 6     |                                                |
| 1EB4      | Pb? ADAT 7     |                                                |
| 1EB5      | Pb? ADAT 8     |                                                |
| 1EB6      | Pb? ADAT 9     |                                                |
| 1EB7      | Pb? ADAT 10    |                                                |
| 1EB8-1EBF | gap            | 8 unobserved registers                         |
| 1EC0      | Pb? ADAT 11    |                                                |
| 1EC1      | Pb? ADAT 12    |                                                |
| 1EC2      | Pb? ADAT 13    |                                                |
| 1EC3      | Pb? ADAT 14    |                                                |
| 1EC4-1EDF | gap            | 28 unobserved registers                        |
| 1EFE      | Pb? ADAT 15    |                                                |
| 1EFF      | Pb? ADAT 16    |                                                |

###### Out 1 Mix (MIX) — host-written input mirror

Per-output mirror of the matrix input section (4000+0x00..0x1f).
Confirmed on live FF802: moving an Input fader writes BOTH 1EE0+ch (this
block) and 4000+ch (matrix) in the same OUT URB, in different formats
but with the same dB value.

| Register | Description           | Details                                        |
| -------- | --------------------- | ---------------------------------------------- |
| 1EE0     | AN 1 → AN 1 volume    | [0:3]=? [4:15]=1/10 fixed point, -65.0dB-6.0dB |
| 1EE1     | AN 2 → AN 1 volume    |                                                |
| 1EE2     | AN 3 → AN 1 volume    |                                                |
| 1EE3     | AN 4 → AN 1 volume    |                                                |
| 1EE4     | AN 5 → AN 1 volume    |                                                |
| 1EE5     | AN 6 → AN 1 volume    |                                                |
| 1EE6     | AN 7 → AN 1 volume    |                                                |
| 1EE7     | AN 8 → AN 1 volume    |                                                |
| 1EE8     | Mic 9 → AN 1 volume   |                                                |
| 1EE9     | Mic 10 → AN 1 volume  |                                                |
| 1EEA     | Mic 11 → AN 1 volume  |                                                |
| 1EEB     | Mic 12 → AN 1 volume  |                                                |
| 1EEC     | AES L → AN 1 volume   |                                                |
| 1EED     | AES R → AN 1 volume   |                                                |
| 1EEE     | ADAT 1 → AN 1 volume  |                                                |
| 1EEF     | ADAT 2 → AN 1 volume  |                                                |
| 1EF0     | ADAT 3 → AN 1 volume  |                                                |
| 1EF1     | ADAT 4 → AN 1 volume  |                                                |
| 1EF2     | ADAT 5 → AN 1 volume  |                                                |
| 1EF3     | ADAT 6 → AN 1 volume  |                                                |
| 1EF4     | ADAT 7 → AN 1 volume  |                                                |
| 1EF5     | ADAT 8 → AN 1 volume  |                                                |
| 1EF6     | ADAT 9 → AN 1 volume  |                                                |
| 1EF7     | ADAT 10 → AN 1 volume |                                                |
| 1EF8     | ADAT 11 → AN 1 volume |                                                |
| 1EF9     | ADAT 12 → AN 1 volume |                                                |
| 1EFA     | ADAT 13 → AN 1 volume |                                                |
| 1EFB     | ADAT 14 → AN 1 volume |                                                |
| 1EFC     | ADAT 15 → AN 1 volume |                                                |
| 1EFD     | ADAT 16 → AN 1 volume |                                                |

(Note: 1EFE-1EFF belong to the Pb? Mirror block above — ADAT 15-16.)

##### Out 2

| Register | Description | Details                         |
| -------- | ----------- | ------------------------------- |
| 1F00     | AN 2 volume | 1/10 fixed point, -65.0dB-6.0dB |
| ...      | ...         | ...                             |

###### Out 2 Mix (MIX)

| Register | Description           | Details                                        |
| -------- | --------------------- | ---------------------------------------------- |
| 1FE0     | AN 1 → AN 2 volume    | [0:3]=? [4:15]=1/10 fixed point, -65.0dB-6.0dB |
| 1FE1     | AN 2 → AN 2 volume    |                                                |
| 1FE2     | AN 3 → AN 2 volume    |                                                |
| 1FE3     | AN 4 → AN 2 volume    |                                                |
| 1FE4     | AN 5 → AN 2 volume    |                                                |
| 1FE5     | AN 6 → AN 2 volume    |                                                |
| 1FE6     | AN 7 → AN 2 volume    |                                                |
| 1FE7     | AN 8 → AN 2 volume    |                                                |
| 1FE8     | Mic 9 → AN 2 volume   |                                                |
| 1FE9     | Mic 10 → AN 2 volume  |                                                |
| 1FEA     | Mic 11 → AN 2 volume  |                                                |
| 1FEB     | Mic 12 → AN 2 volume  |                                                |
| 1FEC     | AES L → AN 2 volume   |                                                |
| 1FED     | AES R → AN 2 volume   |                                                |
| 1FEE     | ADAT 1 → AN 2 volume  |                                                |
| 1FEF     | ADAT 2 → AN 2 volume  |                                                |
| 1FF0     | ADAT 3 → AN 2 volume  |                                                |
| 1FF1     | ADAT 4 → AN 2 volume  |                                                |
| 1FF2     | ADAT 5 → AN 2 volume  |                                                |
| 1FF3     | ADAT 6 → AN 2 volume  |                                                |
| 1FF4     | ADAT 7 → AN 2 volume  |                                                |
| 1FF5     | ADAT 8 → AN 2 volume  |                                                |
| 1FF6     | ADAT 9 → AN 2 volume  |                                                |
| 1FF7     | ADAT 10 → AN 2 volume |                                                |
| 1FF8     | ADAT 11 → AN 2 volume |                                                |
| 1FF9     | ADAT 12 → AN 2 volume |                                                |
| 1FFA     | ADAT 13 → AN 2 volume |                                                |
| 1FFB     | ADAT 14 → AN 2 volume |                                                |
| 1FFC     | ADAT 15 → AN 2 volume |                                                |
| 1FFD     | ADAT 16 → AN 2 volume |                                                |

(Out 2 has the same Pb? Mirror block at 1FA0-1FB7 / 1FC0-1FC3 / 1FFE-1FFF;
the same applies to all 30 outputs at base + 0xa0/0xc0/0xfe within the 0x100 stride.)

##### Out 3-8

| Register | Description | Details |
| -------- | ----------- | ------- |
| 2000     | AN 3        |         |
| 2100     | AN 4        |         |
| 2200     | AN 5        |         |
| 2300     | AN 6        |         |
| 2400     | AN 7        |         |
| 2500     | AN 8        |         |

#### Analog (Phones)

##### Out 9-12

| Register | Description | Details |
| -------- | ----------- | ------- |
| 2600     | PH 9        |         |
| 2700     | PH 10       |         |
| 2800     | PH 11       |         |
| 2900     | PH 12       |         |

#### Digital (AES)

##### Out 13-14

| Register | Description | Details |
| -------- | ----------- | ------- |
| 2A00     | AES L       |         |
| 2B00     | AES R       |         |

#### Digital (ADAT 1, ADAT 2)

##### Out 15-30

| Register | Description | Details |
| -------- | ----------- | ------- |
| 2C00     | ADAT 1      |         |
| 2D00     | ADAT 2      |         |
| 2E00     | ADAT 3      |         |
| 2F00     | ADAT 4      |         |
| 3000     | ADAT 5      |         |
| 3100     | ADAT 6      |         |
| 3200     | ADAT 7      |         |
| 3300     | ADAT 8      |         |
| 3400     | ADAT 9      |         |
| 3500     | ADAT 10     |         |
| 3600     | ADAT 11     |         |
| 3700     | ADAT 12     |         |
| 3800     | ADAT 13     |         |
| 3900     | ADAT 14     |         |
| 3A00     | ADAT 15     |         |
| 3B00     | ADAT 16     |         |

### FX (global)

#### Reverb

| Register | Description       | Details                                                          |
| -------- | ----------------- | ---------------------------------------------------------------- |
| 3C00     | reverb enabled    | 0=off 1=on                                                       |
| 3C01     | reverb type       | 0=Room 1 1=Room 2 2=Room 3 3=Room 4 4=Envelope 5=Gated 6=Classic |
| 3C02     | reverb predelay   | 0-999                                                            |
| 3C03     | reverb low cut    | 20Hz-500Hz                                                       |
| 3C04     | reverb room scale | 1/100 fixed point, 0.50-2.00 (room 1-4 only)                     |
| 3C05     | reverb attack     | 5-400 (envelope only)                                            |
| 3C06     | reverb hold       | 5-400 (envelope, gated only)                                     |
| 3C07     | reverb release    | 5-500 (envelope, gated only)                                     |
| 3C08     | reverb high cut   | 2000Hz-20000Hz                                                   |
| 3C09     | reverb time       | 1/10 fixed point 0.1-4.9 (classic only)                          |
| 3C0A     | reverb high damp  | 2000Hz-20000Hz (classic only)                                    |
| 3C0B     | reverb smooth     | 0-100                                                            |
| 3C0C     | reverb volume     | 1/10 fixed point, -65.0dB-0.0dB                                  |
| 3C0D     | reverb width      | 1/100 fixed point, 0.00-1.00                                     |

#### Echo

| Register | Description     | Details                                  |
| -------- | --------------- | ---------------------------------------- |
| 3C20     | echo enabled    | 0=off 1=on                               |
| 3C21     | echo type       | 0=Stereo Echo 1=Stereo Cross 2=Pong Echo |
| 3C22     | echo delay time | 1/100 fixed point, 0.00-2.00             |
| 3C23     | echo feedback   | 0-100                                    |
| 3C24     | echo high cut   | 0=off 1=16k 2=12k 3=8k 4=4k 5=2k         |
| 3C25     | echo volume     | 1/10 fixed point, -65.0dB-0.0dB          |
| 3C26     | echo width      | 1/100 fixed point, 0.00-1.00             |

### Control Room

| Register | Description   | Details                          |
| -------- | ------------- | -------------------------------- |
| 3D00     | main out      | 0=AN 1/2 1=AN 3/4 ... 8=ADAT 3/4 |
| 3D01     | mute enable   | 0=off 1=on                       |
| 3D02     | main out dim  | 1/10 fixed point, -65.0dB-0.0dB  |
| 3D03     | dim           | 0=off 1=on                       |
| 3D04     | recall volume | 1/10 fixed point, -65.0dB-0.0dB  |

### Clock

| Register | Description             | Details                                                                 |
| -------- | ----------------------- | ----------------------------------------------------------------------- |
| 3D20     | clock source            | 0=Internal 1=Word Clock 2=AES 3=ADAT1 4=ADAT2                           |
| 3D21     | sample rate             |                                                                         |
| 3D22     | word clock single speed | 0=off 1=on                                                              |
| 3D23?    | word clock term?        | (0=off 1=on) n.a. in USB Settings, physical blue switch on back of unit |

### Hardware

| Register | Description                | Details                                    | Notes (x=verified) |
| -------- | -------------------------- | ------------------------------------------ | ------------------ |
| 3D40     | AES Input (Source)         | 0=AES 1=ADAT2                              |                    |
| 3D41     | Optical Out 2 (ADAT2 Out)  | 0=ADAT2 1=AES/SPDIF                        |                    |
| 3D42     | AES channel status         | 0=Consumer 1=Professional                  |                    |
| 3D43     | Standalone MIDI            |                                            |                    |
| 3D44     | CC-mode                    | 0=off 1=on                                 |                    |
| 3D45     | Standalone ARC             |                                            |                    |
| 3D46?    | Optical Out 1?             | 0=ADAT 1=SPDIF? (? n.a. in USB Settings)   |                    |
| -------- | -------------------------- | ------------------------------------------ | ----------------   |

### State

| Register | Description      | Details                                                                 |
| -------- | ---------------- | ----------------------------------------------------------------------- |
| 3F00     | DSP Version/Load |                                                                         |
| 3F01     | DSP OverLoad     |                                                                         |
| 3F02     | DSP Functions    | 00FF to 1FFF Fwhich DSP functions available                             |
| 3F05     | Dump Finished    | Indicator (sent from unit) when register dump finished                  |
| 3F97     | store state      | 0910=slot 1 0911=slot 2 0912=slot 3 0913=slot 4 0914=slot 5 0915=slot 6 |
| 3F98     | cue              | [0:4]=cue from [5:9]=cue to [10:15]=always set?                         |
| 3F99     | dump state       | 0812                                                                    |
| 3F9E     | arc leds         |                                                                         |

### Mixer (MIX_LEVEL)

#### Mixer MIX1 Inputs

| Register | Description       | Details                                                     |
| -------- | ----------------- | ----------------------------------------------------------- |
| 4000     | IN AN 1 → AN 1    | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4001     | IN AN 2 → AN 1    |                                                             |
| 4002     | IN AN 3 → AN 1    |                                                             |
| 4003     | IN AN 4 → AN 1    |                                                             |
| 4004     | IN AN 5 → AN 1    |                                                             |
| 4005     | IN AN 6 → AN 1    |                                                             |
| 4006     | IN AN 7 → AN 1    |                                                             |
| 4007     | IN AN 8 → AN 1    |                                                             |
| 4008     | IN Mic 9 → AN 1   |                                                             |
| 4009     | IN Mic 10 → AN 1  |                                                             |
| 400A     | IN Mic 11 → AN 1  |                                                             |
| 400B     | IN Mic 12 → AN 1  |                                                             |
| 400C     | IN AES L → AN 1   |                                                             |
| 400D     | IN AES R → AN 1   |                                                             |
| 400E     | IN ADAT 1 → AN 1  |                                                             |
| 400F     | IN ADAT 2 → AN 1  |                                                             |
| 4010     | IN ADAT 3 → AN 1  |                                                             |
| 4011     | IN ADAT 4 → AN 1  |                                                             |
| 4012     | IN ADAT 5 → AN 1  |                                                             |
| 4013     | IN ADAT 6 → AN 1  |                                                             |
| 4014     | IN ADAT 7 → AN 1  |                                                             |
| 4015     | IN ADAT 8 → AN 1  |                                                             |
| 4016     | IN ADAT 9 → AN 1  |                                                             |
| 4017     | IN ADAT 10 → AN 1 |                                                             |
| 4018     | IN ADAT 11 → AN 1 |                                                             |
| 4019     | IN ADAT 12 → AN 1 |                                                             |
| 401A     | IN ADAT 13 → AN 1 |                                                             |
| 401B     | IN ADAT 14 → AN 1 |                                                             |
| 401C     | IN ADAT 15 → AN 1 |                                                             |
| 401D     | IN ADAT 16 → AN 1 |                                                             |

#### Mixer MIX1 Playbacks

| Register | Description       | Details                                                     |
| -------- | ----------------- | ----------------------------------------------------------- |
| 4020     | PB AN 1 → AN 1    | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4021     | PB AN 2 → AN 1    |                                                             |
| 4022     | PB AN 3 → AN 1    |                                                             |
| 4023     | PB AN 4 → AN 1    |                                                             |
| 4024     | PB AN 5 → AN 1    |                                                             |
| 4025     | PB AN 6 → AN 1    |                                                             |
| 4026     | PB AN 7 → AN 1    |                                                             |
| 4027     | PB AN 8 → AN 1    |                                                             |
| 4028     | PB PH 9 → AN 1    |                                                             |
| 4029     | PB PH 10 → AN 1   |                                                             |
| 402A     | PB PH 11 → AN 1   |                                                             |
| 402B     | PB PH 12 → AN 1   |                                                             |
| 402C     | PB AES L → AN 1   |                                                             |
| 402D     | PB AES R → AN 1   |                                                             |
| 402E     | PB ADAT 1 → AN 1  |                                                             |
| 402F     | PB ADAT 2 → AN 1  |                                                             |
| 4030     | PB ADAT 3 → AN 1  |                                                             |
| 4031     | PB ADAT 4 → AN 1  |                                                             |
| 4032     | PB ADAT 5 → AN 1  |                                                             |
| 4033     | PB ADAT 6 → AN 1  |                                                             |
| 4034     | PB ADAT 7 → AN 1  |                                                             |
| 4035     | PB ADAT 8 → AN 1  |                                                             |
| 4036     | PB ADAT 9 → AN 1  |                                                             |
| 4037     | PB ADAT 10 → AN 1 |                                                             |
| 4038     | PB ADAT 11 → AN 1 |                                                             |
| 4039     | PB ADAT 12 → AN 1 |                                                             |
| 403A     | PB ADAT 13 → AN 1 |                                                             |
| 403B     | PB ADAT 14 → AN 1 |                                                             |
| 403C     | PB ADAT 15 → AN 1 |                                                             |
| 403D     | PB ADAT 16 → AN 1 |                                                             |

#### Mixer MIX2 Inputs...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 4040     | IN AN 1 → AN 2 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4041     | IN AN 2 → AN 2 |                                                             |
| ...      |                |                                                             |

#### Mixer MIX2 Playbacks...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 4060     | PB AN 1 → AN 2 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4061     | PB AN 2 → AN 2 |                                                             |
| ...      |                |                                                             |

#### Mixer MIX3 Inputs...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 4080     | IN AN 1 → AN 3 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| ...      |                |                                                             |

#### Mixer MIX3 Playbacks...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 40A0     | PB AN 1 → AN 3 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| ...      |                |                                                             |

#### Mixer MIX4 Inputs... & Playbacks...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 40C0     | IN AN 1 → AN 4 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 40E0     | PB AN 1 → AN 4 |                                                             |
| ...      |                |                                                             |

#### Mixer MIX5 Inputs... & Playbacks...

| Register | Description    | Details                                                     |
| -------- | -------------- | ----------------------------------------------------------- |
| 4100     | IN AN 1 → AN 5 | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4120     | PB AN 1 → AN 5 |                                                             |
| ...      |                |                                                             |

#### Mixer MIX6 - MIX30 Inputs... & Playbacks...

| Register | Description       | Details                                                     |
| -------- | ----------------- | ----------------------------------------------------------- |
| 4140     | IN AN 1 → AN 6    | -65 dB → 0x0012  <br/>  0 dB → 0x9000  <br/>+6 dB  → 0x9FF1 |
| 4160     | PB AN 1 → AN 6    |                                                             |
| 4180     | IN AN 1 → AN 7    |                                                             |
| 41A0     | PB AN 1 → AN 7    |                                                             |
| 41C0     | IN AN 1 → AN 8    |                                                             |
| 41E0     | PB AN 1 → AN 8    |                                                             |
| 4200     | IN AN 1 → PH 9    |                                                             |
| 4220     | PB AN 1 → PH 9    |                                                             |
| 4240     | IN AN 1 → PH 10   |                                                             |
| 4260     | PB AN 1 → PH 10   |                                                             |
| 4280     | IN AN 1 → PH 11   |                                                             |
| 42A0     | PB AN 1 → PH 11   |                                                             |
| 42C0     | IN AN 1 → PH 12   |                                                             |
| 42E0     | PB AN 1 → PH 12   |                                                             |
| 4300     | IN AN 1 → AES L   |                                                             |
| 4320     | PB AN 1 → AES L   |                                                             |
| 4340     | IN AN 1 → AES R   |                                                             |
| 4360     | PB AN 1 → AES R   |                                                             |
| 4380     | IN AN 1 → ADAT 1  |                                                             |
| 43A0     | PB AN 1 → ADAT 1  |                                                             |
| 43C0     | IN AN 1 → ADAT 2  |                                                             |
| 43E0     | PB AN 1 → ADAT 2  |                                                             |
| 4400     | IN AN 1 → ADAT 3  |                                                             |
| 4420     | PB AN 1 → ADAT 3  |                                                             |
| 4440     | IN AN 1 → ADAT 4  |                                                             |
| 4460     | PB AN 1 → ADAT 4  |                                                             |
| 4480     | IN AN 1 → ADAT 5  |                                                             |
| 44A0     | PB AN 1 → ADAT 5  |                                                             |
| 44C0     | IN AN 1 → ADAT 6  |                                                             |
| 44E0     | PB AN 1 → ADAT 6  |                                                             |
| 4500     | IN AN 1 → ADAT 7  |                                                             |
| 4520     | PB AN 1 → ADAT 7  |                                                             |
| 4540     | IN AN 1 → ADAT 8  |                                                             |
| 4560     | PB AN 1 → ADAT 8  |                                                             |
| 4580     | IN AN 1 → ADAT 9  |                                                             |
| 45A0     | PB AN 1 → ADAT 9  |                                                             |
| 45C0     | IN AN 1 → ADAT 10 |                                                             |
| 45E0     | PB AN 1 → ADAT 10 |                                                             |
| 4600     | IN AN 1 → ADAT 11 |                                                             |
| 4620     | PB AN 1 → ADAT 11 |                                                             |
| 4640     | IN AN 1 → ADAT 12 |                                                             |
| 4660     | PB AN 1 → ADAT 12 |                                                             |
| 4680     | IN AN 1 → ADAT 13 |                                                             |
| 46A0     | PB AN 1 → ADAT 13 |                                                             |
| 46C0     | IN AN 1 → ADAT 14 |                                                             |
| 46E0     | PB AN 1 → ADAT 14 |                                                             |
| 4700     | IN AN 1 → ADAT 15 |                                                             |
| 4720     | PB AN 1 → ADAT 15 |                                                             |
| 4740     | IN AN 1 → ADAT 16 |                                                             |
| 4760     | PB AN 1 → ADAT 16 |                                                             |
| ...      |                   |                                                             |

### Mixer FX

#### Mixer FX Send Left

| Register | Description             | Details |
| -------- | ----------------------- | ------- |
| 47A0     | PB AN 1 fx send left    |         |
| 47A1     | PB AN 2 fx send left    |         |
| 47A2     | PB AN 3 fx send left    |         |
| 47A3     | PB AN 4 fx send left    |         |
| 47A4     | PB AN 5 fx send left    |         |
| 47A5     | PB AN 6 fx send left    |         |
| 47A6     | PB AN 7 fx send left    |         |
| 47A7     | PB AN 8 fx send left    |         |
| 47A8     | PB PH 9 fx send left    |         |
| 47A9     | PB PH 10 fx send left   |         |
| 47AA     | PB PH 11 fx send left   |         |
| 47AB     | PB PH 12 fx send left   |         |
| 47AC     | PB AES L fx send left   |         |
| 47AD     | PB AES L fx send left   |         |
| 47AE     | PB ADAT 1 fx send left  |         |
| 47AF     | PB ADAT 2 fx send left  |         |
| 47B0     | PB ADAT 3 fx send left  |         |
| 47B1     | PB ADAT 4 fx send left  |         |
| 47B2     | PB ADAT 5 fx send left  |         |
| 47B3     | PB ADAT 6 fx send left  |         |
| 47B4     | PB ADAT 7 fx send left  |         |
| 47B5     | PB ADAT 8 fx send left  |         |
| 47B6     | PB ADAT 9 fx send left  |         |
| 47B7     | PB ADAT 10 fx send left |         |
| 47B8     | PB ADAT 11 fx send left |         |
| 47B9     | PB ADAT 12 fx send left |         |
| 47BA     | PB ADAT 13 fx send left |         |
| 47BB     | PB ADAT 14 fx send left |         |
| 47BC     | PB ADAT 15 fx send left |         |
| 47BD     | PB ADAT 16 fx send left |         |

#### Mixer FX Send Right

| Register | Description              | Details |
| -------- | ------------------------ | ------- |
| 47E0     | PB AN 1 fx send right    |         |
| 47E1     | PB AN 2 fx send right    |         |
| 47E2     | PB AN 3 fx send right    |         |
| 47E3     | PB AN 4 fx send right    |         |
| 47E4     | PB AN 5 fx send right    |         |
| 47E5     | PB AN 6 fx send right    |         |
| 47E6     | PB AN 7 fx send right    |         |
| 47E7     | PB AN 8 fx send right    |         |
| 47E8     | PB PH 9 fx send right    |         |
| 47E9     | PB PH 10 fx send right   |         |
| 47EA     | PB PH 11 fx send right   |         |
| 47EB     | PB PH 12 fx send right   |         |
| 47EC     | PB AES L fx send right   |         |
| 47ED     | PB AES L fx send right   |         |
| 47EE     | PB ADAT 1 fx send right  |         |
| 47EF     | PB ADAT 2 fx send right  |         |
| 47F0     | PB ADAT 3 fx send right  |         |
| 47F1     | PB ADAT 4 fx send right  |         |
| 47F2     | PB ADAT 5 fx send right  |         |
| 47F3     | PB ADAT 6 fx send right  |         |
| 47F4     | PB ADAT 7 fx send right  |         |
| 47F5     | PB ADAT 8 fx send right  |         |
| 47F6     | PB ADAT 9 fx send right  |         |
| 47F7     | PB ADAT 10 fx send right |         |
| 47F8     | PB ADAT 11 fx send right |         |
| 47F9     | PB ADAT 12 fx send right |         |
| 47FA     | PB ADAT 13 fx send right |         |
| 47FB     | PB ADAT 14 fx send right |         |
| 47FC     | PB ADAT 15 fx send right |         |
| 47FD     | PB ADAT 16 fx send right |         |

#### Mixer volume formulas

Value format

    [0:14]    signed 15-bit integer, phase-inverted if negative (only on playback channels and playback fxsend)
    [15]    full scale reference, if set, 0x1000, otherwise 0x8000

Decibel to register value

    L = 10^(dB/20)
    value = (L * 0x1000) | 0x8000  // if L > 0.5
             L * 0x8000            // otherwise

Register value to decibel

    dB = 20*log10((value & 0x7fff) / 0x1000) // if value & 0x8000
         20*log10(value / 0x8000)            // otherwise
