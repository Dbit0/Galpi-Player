<p align="center"><img src="images/icon.png" width="96" alt="Galpi icon"></p>

<h1 align="center">Galpi</h1>

<p align="center">A Windows video player that plays <b>every audio track of your recording at once</b></p>

<p align="center"><a href="https://github.com/Dbit0/Galpi-Player/releases/latest"><img src="images/download-en.png" width="180" alt="Download Galpi"></a></p>

<p align="center">Free · Windows 11 (64-bit) · <a href="#install">Install</a> · <a href="https://github.com/Dbit0/Galpi-Player/issues">Report a bug</a> · <a href="README.ko.md">한국어</a></p>

<p align="center"><img src="images/hero-en.jpg" width="880" alt="Watching a game recording in Galpi, with three track waveforms and markers below the video"></p>

<p align="center"><a href="https://www.youtube.com/watch?v=PpTVn8fGCjs"><img src="images/video-en.jpg" width="560" alt="Galpi intro video"></a><br><a href="https://www.youtube.com/watch?v=PpTVn8fGCjs"><b>▶ Watch the intro video (1:34)</b></a></p>

If you record game sound, your mic and Discord to separate tracks in OBS, many players only let you hear one of them.
Galpi plays **all of them together**, and you can mute the ones you don't need as you watch.

## What it does

### Hear each track on its own terms

Mute, solo, volume and color for every track. The waveforms show who spoke when, so you can find a moment by eye.
The tracks are folded at first. Press `T` or the `^` to the left of the seek bar to open them.

### Save just the part you need

Press `I` for the start, `O` for the end, then `Ctrl+S`. Clips are cut without re-encoding, so it's fast and nothing is lost.
Choose which tracks to keep and how loud they are, or set a limit such as `20 MB` and Galpi makes the clip fit.

<p align="center"><img src="images/clip-en.jpg" width="760" alt="The Save clip window, with start, end, tracks and size limit"></p>

### Speech to text, text to chapters

Galpi transcribes each track and shows it as a transcript and subtitles. Transcription runs entirely on your PC.
Connect an AI and it reads the transcript to write chapters and a summary. Click any line to jump to that moment.

<p align="center"><img src="images/script-en.jpg" width="880" alt="Chapters and transcript side by side next to the video"></p>

### And more

- **Markers**: drop one with `B`, then send them to Premiere Pro
- **Tabs**: open several videos in one window, or drag a tab out into its own
- **Speed**: up to 16× (no sound above 4×). Hold `Space` to fast-forward only while you hold it
- **Zoom**: up to 8× with the mouse wheel
- **Proxies**: make small editing copies of many videos in one go
- **Languages**: 한국어, English, 日本語, 简体中文, 繁體中文, Español. Everything except Korean is in beta

## Install

1. Get `Galpi-setup-x.y.z.exe` from the [latest release](https://github.com/Dbit0/Galpi-Player/releases/latest) and run it. It asks for your language first.
2. If a blue "Windows protected your PC" window appears, choose **More info → Run anyway**. It appears because Galpi isn't code-signed yet.
3. When a new version is out, an **Update** button appears next to the minimize button and in Settings. Click it and Galpi downloads the update, installs it and reopens with your tabs. Your settings stay.

> [!NOTE]
> If **Smart App Control** is on in Windows 11, it may block the installer, and you can't allow a single app through it ([Microsoft's explanation](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003)).
> Galpi hasn't been tested on Windows 10 yet.

## Handy shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `Space` | Play / pause | `I` / `O` | Clip start / end |
| `←` / `→` | Back / forward | `Ctrl+S` | Save clip |
| `,` / `.` | One frame back / forward | `S` | Screenshot |
| `<` / `>` | Slower / faster | `Ctrl+C` | Copy screenshot |
| `↑` / `↓` | Volume | `B` | Add marker |
| `M` | Mute | `T` | Show / hide tracks |
| `=` / `-` | Zoom the seek bar in / out | `F11` | Full screen |
| `Ctrl+Tab` | Next tab | `Ctrl+W` | Close tab (or the window, if it's the only one) |

The full list is in **Settings → Apps · Keys**, where you can change them. **Right-click** the video for more features.

## What goes over the internet

Your video and audio stay on your PC, and Galpi collects no usage data. This is everything that uses the internet:

- Asking GitHub at startup whether there is a new version, and downloading it when you click **Update**
- Downloading a model the first time you transcribe (0.5 to 3 GB), plus extra parts if you want to use an NVIDIA graphics card (about 1.3 GB)
- **AI summary**: sends the transcript and a sheet of screenshots to the AI you picked
- **Export to Notion**: sends that content to your own Notion

## Reporting a bug

Open an [issue](https://github.com/Dbit0/Galpi-Player/issues) with your Galpi version, what you were doing and the kind of video file. English is fine.
If Galpi closed by itself, the file under **Settings → Error log** helps too. Issues are public, so please check it for names or folder paths before you post it.

## License

Every feature is free for now. Some may become paid later.

This repository holds the installers and notices, not the source code. The open-source parts inside Galpi (FFmpeg, mpv, Python, PySide6/Qt and others) and their licenses are listed in [`licenses/`](licenses/). The [release notes](패치노트.md) are in Korean.

<sub>The transcript and chapters in the pictures are made-up examples. The game shown is Minecraft. Galpi is not affiliated with Mojang or Microsoft.</sub>
