## Layout ##

A song is stored as a 8-bit unsigned byte array containing first a header, then the data for channel 1, channel 2, etc.

| Section | Size | Description |
|:--------|:------|:------------|
| Header  | 6 bytes | Meta data and layout information |
| Wave data | n*16 bytes | Wave data definitions |
| Channel 1 data | Variable size | Data for channel 1 |
| Channel 2 data | Variable size | Data for channel 2 |
| Channel 3 data | Variable size | Data for channel 3 |
| Channel 4 data | Variable size | Data for channel 4 |

### Header ###

| Offset | Size | Description |
|:-------|:-----|:------------|
| 0 | 1 | TIMA interrupt modulo |
| 1 | 1 | Updates for tick |
| 2 | Variable size | Data start for channel 1 |
| ? | Variable size | Data start for channel 2 |
| ? | Variable size | Data start for channel 3 |
| ? | Variable size | Data start for channel 4 |