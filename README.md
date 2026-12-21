# F1C200S HiFi CD Player

这是一款基于全志 F1C200S 和 Linux 的 CD 播放器。接上 SATA 光驱可以解码 CD 专辑，也可以从数据光盘或 TF 卡播放音乐。连上电脑后，可以把它当作 USB 声卡和麦克风，也可以通过 MTP 管理 TF 卡里的文件。

[下载固件与查看更新日志](https://github.com/tsy2001/f1c200s-cdplayer/releases) · [底板与复刻资料](https://oshwhub.com/tsy2001/quanzhi-f1c100sf1c200shificd-mus) · [核心板](https://oshwhub.com/tsy2001/quanzhi-f1c100sf1c200s-core-boar) · [实机演示](https://www.bilibili.com/video/BV1fj426wE7Q/)

> [!IMPORTANT]
> **软件 V2.3.0 之后的固件仅支持 2026 年 8 月 6 日发布的 V3.4 底板。** 请核对底板版本，早期底板不兼容。即使使用相同的 F1C200S 核心板，也请勿跨版本烧录。

## 项目发布方式

从最初能读出一张 CD，到现在能播放多种音频文件、连接电脑和显示同步歌词，本人在软硬件开发、调试和维护上投入了大量时间和精力。经过慎重考虑本人决定在 **V2.3.0 之后将软件转为闭源开发**。

本仓库仍会为开源社区复刻玩家提供交叉编译好的二进制固件。**后续版本的固件、更新日志和升级说明只在 [GitHub Releases](https://github.com/tsy2001/f1c200s-cdplayer/releases) 发布，当前仓库代码不再同步更新。** 下载时请展开对应版本的 **Assets**，选择固件附件。GitHub 自动生成的 `Source code` 压缩包只包含仓库快照。

已公开的历史代码和[旧版固件](https://github.com/tsy2001/f1c200s-cdplayer/tree/v2.x/firmware/w25q128)保留供查阅。硬件资料和各第三方软件组件沿用各自的许可。感谢每一位复刻、测试和反馈问题的朋友。

## 复刻前先确认硬件

| 部件 | 本版配置 |
| --- | --- |
| 核心板 | 全志 F1C200S，16 MiB SPI NOR Flash（W25Q128） |
| 功能底板 | **CMP-CDPLAYER-V3.4**，ES9018K2M DAC 搭配 SABRE9601K 耳放 |
| 音频输出 | 3.5 mm 耳机与光纤 S/PDIF 共用插孔，自动识别输出类型 |
| 光驱 | 通过 USB 转 SATA 桥接板连接，播放 CD 时使用 |
| 显示与操作 | 128 × 64 OLED、三枚实体按键、红外遥控 |

底板版本以[硬件工程](https://oshwhub.com/tsy2001/quanzhi-f1c100sf1c200shificd-mus)为准。仍在使用早期底板的朋友，请保留已验证可用的固件。旧版烧录文档中的分区表只适用于对应的历史版本。

## V2.4.0 使用指南

| 主菜单 | 可以做什么 |
| --- | --- |
| CD 播放 | 播放 CD-DA 专辑，优先显示 CD-Text。也可读取 ISO 9660、UDF 数据 CD/DVD 上的音频文件。 |
| TF 播放 | 浏览播放列表，选择顺序、随机或单曲循环。支持同目录、同名的 UTF-8 LRC 歌词。 |
| UAC 声卡 | USB Audio 2.0 双声道 PCM 播放最高 96 kHz / 24 bit。电脑可同时使用 16 kHz / 16 bit 单声道麦克风。 |
| MTP 传输 | 通过 USB 双向拷贝 TF 卡文件，查看文件名、方向、进度、速度和剩余空间。 |
| 音频频谱 | 用麦克风实时显示环境声音的 32 段频谱，可切换柱形样式、调节显示灵敏度。 |
| 关于 | 查看固件版本和解码库，进入「系统设置」调整亮度、息屏时间或查看存储空间。 |

### 音乐格式与歌词

- **本地文件**支持 WAV、FLAC、MP3、AAC、M4A、M4B、APE、MAC 和 DSF。DSF 支持 DSD64 至 DSD512，播放时转换为 PCM。
- **MP4 和 MKV** 只播放音轨。优先选择支持的默认音轨，其次按文件内顺序选择可解码的音轨。文件扩展名相同，内部编码也可能不同。
- **USB 声卡**可接收兼容主机发送的 AC-3 和 DTS Core 码流，解码为双声道 PCM 后送往耳机或光纤。光纤不透传压缩码流。通过 USB 播放 E-AC-3 时，请先由电脑解码为 PCM。
- **同步歌词**默认开启。例如，把 `夜航.flac` 和 `夜航.lrc` 放在同一目录。第一句开始前显示文件名，到达时间点后显示歌词。没有匹配的歌词时继续显示文件名。

### 三键操作

| 所在页面 | 左键 / 右键 | 中键短按 | 中键长按 |
| --- | --- | --- | --- |
| 菜单或列表 | 移动选择 | 进入或确认 | 在子菜单中返回上一级 |
| CD / TF 播放页 | 单击调音量，双击大步调节，长按切换上一首 / 下一首 | 播放或暂停 | 打开播放菜单 |
| UAC 声卡 | 调节耳机音量 | — | 退出声卡模式 |
| MTP 传输 | — | — | 文件传输完成后退出 |
| 音频频谱 | 调低 / 调高显示灵敏度 | 切换显示样式 | 返回主菜单 |

在播放菜单里可以切换循环模式、查看播放列表、开关歌词、弹出媒体或退出播放。息屏后的第一次按键只唤醒屏幕，松开后再按即可操作。

## 烧录与更新

**首次复刻或从旧版升级到 V2.4.0，请使用完整镜像。** 这一版的播放器依赖配套内核、模块、解码库和字库。单独复制 APP 无法完成跨版本升级。

1. 确认底板为 V3.4，备份需要保留的设置和文件。下载对应 Release 的完整镜像，按该版本说明核对文件大小和校验值。
2. 在电脑上准备 [sunxi-tools](https://github.com/linux-sunxi/sunxi-tools)。通过 USB 数据线连接底板，按住底板烧录键，点按复位键后松开烧录键，进入 FEL 模式。
3. 以 Linux 下的 V2.4.0 完整镜像 `flashimg.bin` 为例，先检查连接，再从地址 0 写入。**整包写入会覆盖板载 Flash 的原有固件和设置。** 确认只连接了目标设备，全程保持供电。

   ```sh
   sudo sunxi-fel ver
   sudo sunxi-fel -p spiflash-write 0 flashimg.bin
   ```

4. 等待写入成功后复位，在「关于 → 关于本机」核对固件版本。若无法识别 FEL，请检查数据线和插头方向，确认接入的是 USB 数据通道。

**后续组件更新**请以相应 Release 的说明为准。在已支持更新的固件中，将指定组件复制到 TF 卡根目录，等传输结束后从播放器退出 MTP。仅更新 APP 时自动安装，涉及内核、设备树或 U-Boot 时会先显示确认列表。MTP 不安装完整镜像、根文件系统、动态库或内核模块。

> [!WARNING]
> 启动分区没有备用副本。擦写时请勿断电、复位或拔卡。若启动失败，可能需要重新进入 FEL 烧录完整镜像。请只使用可信来源的更新文件。

## 相关资料

- [硬件工程、原理图与版本记录](https://oshwhub.com/tsy2001/quanzhi-f1c100sf1c200shificd-mus)
- [试听视频](https://www.bilibili.com/video/BV1griABUEk2/) · [新版介绍](https://www.bilibili.com/video/BV1fj426wE7Q/) · [新版UI展示](https://www.bilibili.com/video/BV1hPUsz4Eva/) · [UAC2.0杜比5.1解码展示](https://www.bilibili.com/video/BV1XFUszFEvs/)
- [早期开发环境搭建视频](https://www.bilibili.com/video/BV1NMiGBAEQh/) · [历史源码编译说明](https://github.com/tsy2001/f1c200s-cdplayer/blob/81f720889c755873dc0cd5ce267e16fee4998a65/README.md)
- [固件下载与历次 Release](https://github.com/tsy2001/f1c200s-cdplayer/releases) · [问题反馈](https://github.com/tsy2001/f1c200s-cdplayer/issues)

反馈问题时请附上底板版本、固件版本、使用模式和复现步骤。播放问题请补充文件格式、采样率和输出方式，USB 问题请注明电脑系统及连接方式。
