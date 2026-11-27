# GSO - Green Screen Overlay

GSO plays videos with a green background directly on your desktop. The green is removed in real time, so only the subject stays visible, floating above all your windows.

## Features

- **Chroma key on the GPU.** The green background is removed with a WebGL shader, so it stays smooth even with many overlays at once.
- **Always on top.** Drag the overlay anywhere and resize it with the mouse wheel.
- **Click-through mode.** Click through the video to the apps underneath.
- **Lock position.** Pin the overlay so it can't be moved by accident.
- **Trim.** Cut a video to the part you want with start and end markers.
- **Speed control.** Play from 0.25x to 2x, or pause.
- **Loop on/off.** Toggle looping at any time.
- **Mute.** Turn the sound off per overlay.
- **Multiple overlays.** Duplicate an overlay (Ctrl+D) or open as many as you need.
- **Recent videos.** Reopen a previous video with one click.
- **Custom hotkeys.** Rebind every action in Settings, with optional global hotkeys that work from any app.
- **Tray icon.** Hide all overlays or toggle click-through from the system tray.

## Default hotkeys

| Key | Action |
|-----|--------|
| H | Show / hide the control panel |
| J | Lock position |
| F | Hide / show the video |
| K | Click-through on / off |
| L | Loop on / off |
| Space | Pause / play |
| - / = | Slower / faster |
| M | Mute |
| R | Recent videos |
| Ctrl+D | Duplicate overlay |
| Ctrl+Alt+F | Hide / show all videos (global) |
| Ctrl+Alt+T | Click-through for all overlays (global) |

## How to use

1. Run `GSO.exe`.
2. Drag a green-screen video onto the window, or right-click and choose "Open video".
3. Right-click the overlay for all options.

Supported formats: MP4, WebM, MOV, MKV (depends on the codec).

## Requirements

- Windows 10 or later
- A GPU with WebGL support

## Tips

- If a green edge remains around the subject, right-click and set the key strength to "Strong". If parts of the subject disappear, set it to "Soft".
- Videos around 720p with H.264 work best, especially when running many overlays.

## Credits

Made by Choza22.
