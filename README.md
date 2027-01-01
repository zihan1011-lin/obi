<div align="center">

<img src="docs/icon.png" width="96" alt="obi icon">

<h1>obi</h1>

**Copy a beat's link or drop an audio file. Get its tempo, key and detune.**

English · [中文](README.zh.md)

<a href="https://github.com/zihan1011-lin/obi/releases/latest"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/get-en-dark.png"><img src="docs/get-en-light.png" height="44" alt="Download obi"></picture></a>

<sub>Windows 10 and 11 · Free beta · English and Chinese</sub>

</div>

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/film-dark.webp"><img src="docs/film-light.webp" alt="The disc opens, a link goes in, the beat downloads, its tempo, key and detune appear, and the disc closes again"></picture>

After you download a beat, you still have to look up its tempo and key on another site and rename the file. obi does it in one step: copy the link, and it downloads the MP3, measures tempo, key and detune, and writes them into the file name. If you already have the file, drag it onto the disc to measure it. The rest of the time it is a small disc in the corner of your screen.

**Contents:** [How it works](#how-it-works) · [Your own files](#your-own-files) · [File names](#file-names) · [Works with](#works-with) · [The measurements](#the-measurements) · [Install](#install) · [Privacy](#privacy) · [Questions](#questions) · [About this beta](#about-this-beta)

## How it works

1. **Choose where beats are saved.** obi asks the first time you open it. You can change it later in settings.
2. **Copy a beat's link.** The download starts by itself, and the edge of the disc shows how far it is.
3. **Open the folder.** The results are already in the file name, ready to drag into your music software.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/first-dark.webp"><img src="docs/first-light.webp" alt="Choosing a folder the first time obi opens"></picture>

Click the disc to open it. You can also paste a link there. Drag the disc to move it to another corner.

If a full white ring stays on the disc, click it. Either the link didn't look like a beat and obi wants you to confirm, or the download failed.

## Your own files

Drag an audio file onto the disc to measure its tempo, key and detune. You can drop several at once, or a folder.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/file-dark.webp"><img src="docs/file-light.webp" alt="The tempo, key and detune of a dropped file, with a button to add them to its name"></picture>

obi doesn't change the file by itself. If you want the results in its name, click **add to file name**. **undo** brings the old name back.

It reads MP3, WAV, FLAC, M4A, AAC, WMA and MP4.

## File names

```text
beats/
├── [FREE] xaviersobased Type Beat - Last Stop [142 BPM, F#m, detune -12c].mp3
└── free plugg type beat [~97.5 BPM, Am or C, detune 0c].mp3
```

| In the name | Meaning |
| :-- | :-- |
| **142 BPM** | The tempo |
| **F#m** | The key. With an m it is minor, without one it is major |
| **Am or C** | Two keys are close. Listen and decide |
| **detune -12c** | The whole beat is 12 cents below standard tuning (A = 440 Hz). 100 cents make a semitone |
| **~** | Not certain. Please check |
| **detune unclear** | The instruments aren't in tune with each other, so there is no single number |

MP3s are 320 kbps. The sound was already compressed by the platform, and converting it doesn't bring back what was lost.

## Works with

| | Downloads when you copy | Downloads when you paste |
| :-- | :---: | :---: |
| YouTube | ✓ | ✓ |
| SoundCloud | ✓ | ✓ |
| Bilibili | ✓ | ✓ |
| NetEase Cloud Music | ✓ | ✓ |
| Bandcamp | ✓ | ✓ |
| Audius | ✓ | ✓ |
| TikTok | | ✓ |

You can try pasting links from other sites, but they may not work. Spotify and other encrypted services can't be downloaded, and neither can anything that needs a login or a payment.

## The measurements

If the producer wrote the tempo or key in the title or description, obi compares it with its own result and tells you when the two differ.

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/check-dark.webp"><img src="docs/check-light.webp" alt="The note shown when the measurement and the page differ"></picture>

Measurements can be wrong. The most common mistakes are:

- A minor key taken for its relative major, or the other way round.
- A tempo that is half or double, such as 71 and 142.

Listen and check before you record.

## Install

1. [Download](https://github.com/zihan1011-lin/obi/releases/latest) `obi-setup.exe`. It is about 28 MB, and about 60 MB once installed.
2. Open it and click **install**. You don't need to be an administrator.
3. If Windows shows a warning, choose **More info**, then **Run anyway**. The warning appears because obi isn't signed yet.

Downloading from YouTube needs Microsoft Edge, which comes with Windows.

obi starts with your computer. You can turn that off in settings, and switch to Chinese there. To update, run the new installer. Your settings stay.

## Privacy

- Beats and your own files are measured on your computer. Nothing passes through another server.
- No account, and no usage data.
- While downloading on copy is turned on, obi looks at the clipboard for links to beats. Nothing else in it is saved or sent. You can turn this off in settings.
- obi goes online only to read a link and download it. If a platform changes and downloads stop working, it updates its download component from [PyPI](https://pypi.org/project/yt-dlp/).

## Questions

**Can I release a song with a beat I downloaded?**
That is up to the producer. Most beats marked "free" are for non-profit use only, or ask for credit. Read the producer's terms before you release, and buy a licence if you need one.

**Why didn't it download by itself?**
If the title doesn't look like a beat, or it is longer than 15 minutes, obi asks first. It never asks about a link you paste.

**What is detune for?**
When a whole beat is a little sharp or flat, your vocals and your pitch correction have to follow it, or they will clash.

**How do I quit?**
Click the disc, then the × in the lower right of the strip. If you turned on **Minimise when closed** in settings, the × only minimises obi and it keeps working. To quit then, right-click obi in the taskbar and close the window.

**How do I uninstall it?**
Like any other program. Your beats stay.

## About this beta

- Not many people have used it yet. Use it at your own risk.
- There is only a Windows version.
- Please download only what you have the right to, and follow the platform's terms and the producer's licence.

Found a mistake, or something missing? [Report a problem](https://github.com/zihan1011-lin/obi/issues) and include the beat's link.

<br>

<sub>The beats in the pictures are made up. obi isn't connected with the artists named in them or with the platforms above, and their names are trademarks of their owners. Downloads use [yt-dlp](https://github.com/yt-dlp/yt-dlp), keys are recognised with the [Keysh](https://github.com/dmckean44/keysh) model (CC BY-NC-SA 4.0), and MP3s are made with [LAME](https://lame.sourceforge.io) (LGPL). The fonts are Geist and Noto Sans SC, under the SIL Open Font License. The full list is in [licenses](licenses).</sub>

<sub>© 2026 obi. All rights reserved; the parts named above are under their own licences. obi is for non-commercial use and isn't open source. Please don't modify, resell or re-upload it.</sub>
