# ToneRelay for Android 2.0.3

- Improved interface readability and clarity across all pages and sheets with larger typography, more comfortable spacing, clearer section grouping, helpful selection guidance, and rounded tap ripples everywhere.
- Further optimized **Extreme low latency** mode (off by default; Standard 80 ms remains the default): locks playout lead to 16 ms with mutually exclusive preset locking, tightens local pre-buffering with hardware-cadence adaptation and zero extra-reserve drift, enables native 48 kHz system capture with a low-delay polyphase resampler (falling back to 44.1 kHz automatically), and adds adaptive short-staggered packet redundancy on packet loss.
- Upgraded underlying audio and network efficiency across all modes: faster allocation-free ALAC encoding, `URGENT_AUDIO` capture and timing threads, corrected DSCP EF (`0xB8`, WMM `AC_VO`) UDP QoS marking, and reduced per-packet buffer copies.

Android 10 or later. Install over the previous official app to retain settings and activation.

## 安卓版 2.0.3

- 全面优化界面文字大小、行距与分区排版，增加清晰的选箱与投送引导，并修复各页面与弹窗点击时的方形波纹，统一为贴合圆角的点击反馈。
- 进一步深化**极限低延迟**模式（默认关闭，默认档位仍为标准 80 ms）：开启后互斥锁定 16 ms 提前量，收紧手机本地缓冲并自适应硬件采集周期、取消永久额外储备抬升，优先使用原生 48 kHz 系统采集配合低延迟多相重采样（不支持时自动回退 44.1 kHz），并在检测到丢包时自动启用短错峰冗余。
- 底层通用音视频与网络调度升级：优化 ALAC 编码器内存复用与位写入速度，采集与对时线程提升至 `URGENT_AUDIO`，修正 UDP DSCP EF（`0xB8`，WMM `AC_VO`）高优先级标记并减少每包内存拷贝。

支持 Android 10 及以上。可直接覆盖官方旧版，保留设置和授权。
