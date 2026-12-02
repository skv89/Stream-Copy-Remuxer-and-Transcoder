# Stream Copy Remuxer and Transcoder

**High-quality video conversion, made simple.**

Copy, convert and resize videos with the optimal, best quality presets already built in. The app handles the complicated settings for you. If you want to adjust quality or file size, change just one quality value and follow the built-in tips.

I’ve used HandBrake for years. I built this app because I wanted to spend less time setting up each batch. I put the choices most people use up front and tuned the less common settings to balance picture quality and encoding speed. For example, when you copy a video to MP4, the app can spot incompatible audio and offer to convert just those tracks to AAC.

## Download v1.3.3

[**Download for Windows — portable ZIP**](https://github.com/skv89/Stream-Copy-Remuxer-and-Transcoder/releases/download/v1.3.3/Stream-Copy-Remuxer-and-Transcoder-v1.3.3-Windows-x64.zip)

Extract the ZIP into a writable folder, then open **Stream Copy Remuxer and Transcoder.exe**. Python is included; no separate Python installation is needed.

![File queue and output settings in light mode](screenshots/main-light-v1.3.3.png)

<details>
<summary>View in dark mode</summary>

![File queue and output settings in dark mode](screenshots/main-dark-v1.3.3.png)

</details>

## What's new in v1.3.3

- Use FFmpeg 9.1 and matching FFprobe. The built-in installer offers the current Full build for Windows.
- Keep the original WMV3 video when you choose **Stream copy** and **MP4**. Use a player or editor that supports WMV3 in MP4.
- Select **Convert incompatible audio to AAC** when the app detects audio such as WMA. Compatible tracks are copied. Leave the box unchecked in MKV to keep the original WMA.
- See each selected file’s output format in the **Container** selector. Selecting files with different output containers shows **Mixed**.
- Preserve explicit limited- or full-range labels when copying FFV1 into MP4.
- Switch between light and dark with the button beside Minimize. Your choice is saved, and the button follows the window between displays.
- Keep output folders free of per-video JSON reports. Use **Clear log** in Details to clear the displayed messages. Use its arrow to open the app’s logs folder or clear saved diagnostics.
- Start adding files while encoder checks run in the background.

![MP4 selected with the option to convert incompatible audio](screenshots/mp4-audio-v1.3.3.png)

## Get started

1. The app checks its FFmpeg subfolders, then FFmpeg/FFprobe copied beside the EXE, then your system PATH. It requires **FFmpeg 9 or newer and a matching FFprobe**. If none qualifies, accept the download offer; tools go into `ffmpeg\<version>\bin`. Downloads need internet access.
2. **Add your videos** by dragging them into the app.
3. **Choose an output**, quality and optional size. Hover over choices for guidance.
4. **Click Start batch.** Select a completed file and choose **Show output**, or right-click it and choose **Open output folder**, to highlight the finished video in Explorer.

## What you can do

- **Stream copy:** change containers without re-encoding selected streams.
- **Convert:** use H.264, HEVC, AV1, FFV1, ProRes or DNxHR.
- **Resize:** choose a scale or custom dimensions while preserving picture proportions.
- **Batch process:** use per-file settings, separate CPU/GPU job limits and a shared CPU worker budget.

The default keeps video and audio. Use **Streams** for subtitles or other tracks. Source files and existing outputs are preserved. Quality-first settings can take longer and produce larger files; sample size estimates are approximate. Resizing changes the picture, including with FFV1.

## Move or update

Close the app and replace only the EXE to update. Keep **data** for saved preferences and **ffmpeg** for downloaded tools. Copy those folders with the EXE when moving to another computer. Existing system FFmpeg installations are not modified.

The EXE contains the app runtime. FFmpeg is detected or downloaded separately. Temporary runtime files use **data/temp** and are removed on normal exit; force-closing can leave local temporary files. Allow at least 100 MB of runtime space, plus space for downloaded tools and video outputs.

## Requirements

- **64-bit Windows 10 or 11** and a writable app folder.
- **FFmpeg 9+ and matching FFprobe**, detected automatically or downloaded through the app.
- GPU encoding requires compatible NVIDIA hardware and drivers. EWA resizing requires a working Vulkan driver. CPU options are available; 10-bit output requires a compatible player.

The app is not digitally signed, so Windows may show a security warning.

<details>
<summary>Download verification</summary>

Version: **1.3.3**  
EXE size: **19,812,783 bytes**  
EXE SHA-256:

```text
8c9522f1e987dfdf83cd47ddaf5c20b71b411e58b105d0af97e897f8ff7c9891
```

</details>

[Release notes](https://github.com/skv89/Stream-Copy-Remuxer-and-Transcoder/releases/tag/v1.3.3) · [Third-party notices](THIRD_PARTY_NOTICES.md)
