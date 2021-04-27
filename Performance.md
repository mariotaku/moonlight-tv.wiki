# Performance Infomation

## webOS

### Video Decoders

| Name           | System Version   | HEVC        | HDR | Audio  | Audio Latency          | Notes                             |
| -------------- | ---------------- | ----------- | --- | ------ | ---------------------- | --------------------------------- |
| SMP            | 4, 5 and above   | Yes         | Yes | No*    | Unacceptable (> 300ms) | Audio disabled for now            |
| NDL            | 4, 5 and above   | 5 and above | No* | 5.1ch  | Very low               | Should be available on 5+ but WIP |
| NetCast Legacy | ? (maybe 1) to 4 | No          | No  | Stereo | Very low               | No HEVC but low latency           |

### Audio Backends

| Name       | System Version | Configuration | Latency  | Notes                                |
| ---------- | -------------- | ------------- | -------- | ------------------------------------ |
| NDL        | 4              | Stereo        | Very low |                                      |
| PulseAudio | Any?           | 5.1ch         | < 100ms  | Latency becomes smaller for 5.1ch??? |
| SDL Audio  | Any            | Stereo        | < 100ms  | Works literally on any device        |