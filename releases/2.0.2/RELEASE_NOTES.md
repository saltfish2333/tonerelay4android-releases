# ToneRelay for Android 2.0.2

- Added an optional **Extreme low latency** toggle on the Playback page (off by default; Standard 80 ms remains the default mode).
- Enabling Extreme low latency locks the buffer preset to Ultra (32 ms), lowers local pre-buffering from 9 packets (~72 ms) to 4 packets (~32 ms) with shorter per-packet preparation lead, and drops stale PCM after an underrun so latency does not accumulate; turning it off restores your previous preset or custom buffer.
- Lowered the Custom buffer floor from 32 ms to 16 ms for receivers that accept shorter playout lead.

Android 10 or later. Install over the previous official app to retain settings and activation.

## 安卓版 2.0.2

- 播放页新增可选「极限低延迟」开关（默认关闭，默认档位仍为标准 80 ms）。
- 开启后自动锁定至极速档（32 ms）并禁用其余档位切换，将手机本地预填由 9 包（约 72 ms）缩减至 4 包（约 32 ms）并缩短发包准备提前量，欠载恢复时自动丢弃陈旧 PCM 以防延迟累积；关闭后自动恢复之前的档位或自定义缓冲。
- 自定义缓冲下限由 32 ms 放宽至 16 ms，方便支持更低提前量的接收端按需微调。

支持 Android 10 及以上。可直接覆盖官方旧版，保留设置和授权。
