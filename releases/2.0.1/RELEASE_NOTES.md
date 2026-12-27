# ToneRelay for Android 2.0.1

- Fixed audio dropouts across all buffer presets (32 ms / 80 ms / 160 ms) caused by fractional resampler lock-in and high background CPU usage during playback.
- Optimized the PCM resampler and Spatial Audio hot paths, moved audio DSP out of the shared capture lock, and increased per-packet preparation headroom.
- Acquired a low-latency Wi-Fi lock (`WIFI_MODE_FULL_LOW_LATENCY`) during active AirPlay streaming to reduce background wireless jitter.
- Added an expanded casting notification volume slider, Quick Settings volume tile, and floating volume control panel.

Android 10 or later. Install over the previous official app to retain settings and activation.

## 安卓版 2.0.1

- 修复各延迟档位（极速 32 ms / 标准 80 ms / 稳定 160 ms）持续播放时因重采样滞留慢路径与后台 CPU 占用过高导致的周期性断音问题。
- 优化 PCM 时钟匹配重采样与空间音效热路径，将音效处理移出共享采集锁并提升发包准备余量。
- 推流期间自动持有低延迟 `WifiLock`，降低后台及锁屏状态下的无线抖动。
- 新增投送通知栏展开音量滑动条、快捷设置音量磁贴与悬浮音量控制面板。

支持 Android 10 及以上。可直接覆盖官方旧版，保留设置和授权。
