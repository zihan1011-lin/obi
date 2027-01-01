<div align="center">

<img src="docs/icon.png" width="96" alt="obi 图标">

<h1>obi</h1>

**复制伴奏链接或拖入音频文件，得到速度、调和 Detune。**

[English](README.md) · 中文

<a href="https://github.com/zihan1011-lin/obi/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/get-zh-dark.png"><img src="docs/get-zh-light.png" height="44" alt="下载 obi"></picture></a>

<sub>Windows 10 和 11 · 内测免费 · 中文和英文界面</sub>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/film-zh-dark.webp"><img src="docs/film-zh-light.webp" alt="展开圆盘，粘贴链接，下载并显示速度、调和 Detune，再收回角落"></picture>

下载伴奏以后，还要另外找网站测速度和调，再手动改文件名。obi 把这些合成一步：复制链接，它会下载 MP3、测出速度、调和 Detune，写进文件名。已经有文件时，拖到圆盘上就能测量。平时它只是屏幕角落的一个小圆盘。

**目录：** [使用步骤](#使用步骤) · [测量自己的文件](#测量自己的文件) · [文件名](#文件名) · [支持的平台](#支持的平台) · [测量结果](#测量结果) · [安装](#安装) · [隐私](#隐私) · [常见问题](#常见问题) · [关于内测](#关于内测)

## 使用步骤

1. **选择保存位置。** 第一次打开时选择，以后可以在设置里更改。
2. **复制伴奏链接。** obi 会自动开始下载，圆盘边缘显示进度。
3. **打开文件夹。** 文件名里已经写好测量结果，可以直接拖进编曲软件。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/first-zh-dark.webp"><img src="docs/first-zh-light.webp" alt="第一次打开时选择保存位置"></picture>

点击圆盘可以展开，也可以把链接粘贴进去。拖动圆盘，可以换到屏幕的其他角落。

圆盘上的白圈停住不消失时，请点开查看：可能是链接不像伴奏，需要确认；也可能是下载失败。

## 测量自己的文件

把音频文件拖到圆盘上，就能测出速度、调和 Detune。可以一次拖入多个文件，也可以拖入文件夹。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/file-zh-dark.webp"><img src="docs/file-zh-light.webp" alt="拖入文件后显示速度、调和 Detune，可以写入文件名"></picture>

obi 不会自动改动文件。需要把结果写进文件名时，点击“写入文件名”；点击“撤销”可以恢复原来的名字。

支持 MP3、WAV、FLAC、M4A、AAC、WMA 和 MP4。

## 文件名

```text
beats/
├── [FREE] xaviersobased Type Beat - Last Stop [142 BPM, F#m, detune -12c].mp3
└── free plugg type beat [~97.5 BPM, Am or C, detune 0c].mp3
```

| 写法 | 含义 |
| :-- | :-- |
| **142 BPM** | 速度 |
| **F#m** | 调。m 表示小调，没有 m 表示大调 |
| **Am or C** | 两个调接近，请试听确认 |
| **detune -12c** | 整首比标准音高（A = 440 Hz）低 12 音分。100 音分为一个半音 |
| **~** | 结果不确定，请核对 |
| **detune unclear** | 乐器之间音高不一致，无法给出一个数值 |

MP3 为 320 kbps。下载的音频在平台上已经压缩过，转换不会提高原来的音质。

## 支持的平台

| 平台 | 复制链接后自动下载 | 粘贴后下载 |
| :-- | :---: | :---: |
| YouTube | ✓ | ✓ |
| SoundCloud | ✓ | ✓ |
| 哔哩哔哩 | ✓ | ✓ |
| 网易云音乐 | ✓ | ✓ |
| Bandcamp | ✓ | ✓ |
| Audius | ✓ | ✓ |
| TikTok | | ✓ |

其他网站的链接可以粘贴试试，不保证能用。Spotify 等加密的平台，以及需要登录或付费的内容，无法下载。

## 测量结果

作者在标题或简介里写了速度和调时，obi 会拿来对照。两者不一致，会在圆盘旁边提示。

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/check-zh-dark.webp"><img src="docs/check-zh-light.webp" alt="测量结果和页面标注不一致时的提示"></picture>

测量可能出错，最常见的是：

- 把小调认成它的关系大调，或者相反。
- 速度差一倍，例如 71 和 142。

录音之前，请先试听确认。

## 安装

1. [下载](https://github.com/zihan1011-lin/obi/releases/latest) `obi-setup.exe`，约 28 MB，安装后约 60 MB。
2. 打开安装程序，点击右下角的“中文”，再点击“安装”。不需要管理员权限。
3. 如果 Windows 弹出提示，点击“更多信息”，再点击“仍要运行”。出现提示是因为 obi 还没有签名。

下载 YouTube 伴奏需要 Microsoft Edge，Windows 已经自带。

obi 默认显示英文，可以在设置（settings）里切换成中文。

obi 会随电脑启动，可以在设置里关闭。更新时下载新的安装程序，再运行一次，设置会保留。

## 隐私

- 下载和测量都在你的电脑上完成，你自己的文件也一样，不经过其他服务器。
- 无需账号，也不收集使用数据。
- “复制链接后自动下载”打开时，obi 会查看剪贴板里有没有伴奏链接。其他内容不会保存，也不会发送。可以在设置里关闭。
- 只在读取链接和下载时联网。平台改版导致下载失败时，会从 [PyPI](https://pypi.org/project/yt-dlp/) 更新下载组件。

## 常见问题

**可以用下载的伴奏发歌吗？**
由伴奏作者决定。写着 free 的伴奏，大多只允许非商业使用，或者要求署名。发歌前请查看作者的说明，需要时购买授权。

**为什么没有自动下载？**
标题里看不出是伴奏，或者超过 15 分钟时，obi 会先请你确认。直接粘贴的链接不会再问。

**Detune 有什么用？**
伴奏整体偏高或偏低时，人声和修音软件需要跟着调整，否则会不和谐。

**怎么退出？**
点击圆盘展开，再点击右下角的 ×。如果在设置里打开了“关闭时最小化”，点击 × 只会最小化，obi 会继续工作。这时要退出，请在任务栏右键点击 obi，再关闭窗口。

**怎么卸载？**
和其他软件一样。下载的伴奏会保留。

## 关于内测

- 用过的人还不多，使用风险自负。
- 目前只有 Windows 版。
- 请只下载你有权下载的内容，并遵守平台的条款和作者的授权。

发现错误或缺少的功能，请[反馈问题](https://github.com/zihan1011-lin/obi/issues)，并附上伴奏链接。

<br>

<sub>图片里的伴奏是虚构的。obi 与图片里提到的音乐人和上面的平台没有关联，各平台名称是其所有者的商标。下载使用 [yt-dlp](https://github.com/yt-dlp/yt-dlp)，调的识别使用 [Keysh](https://github.com/dmckean44/keysh) 模型（CC BY-NC-SA 4.0），MP3 使用 [LAME](https://lame.sourceforge.io) 编码（LGPL）。字体为 Geist 和 Noto Sans SC，采用 SIL Open Font License。完整列表见 [licenses](licenses)。</sub>

<sub>© 2026 obi，保留所有权利，以上各部分按各自的许可使用。obi 仅供非商业使用，不是开源软件，请勿修改、转卖或上传到其他地方。</sub>
