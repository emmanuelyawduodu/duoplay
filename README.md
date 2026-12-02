<div align="center">

# DuoPlay
![DuoPlay banner](assets/Duoplay-image.jpg)

**A desktop audio and video player built with Python and Tkinter**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Tkinter-orange)
![Engine](https://img.shields.io/badge/Playback-VLC%20%7C%20pygame-informational)
![License](https://img.shields.io/badge/License-MIT-green)

![DuoPlay demo](assets/demo.gif)

</div>

## Overview
DuoPlay is a media player I built to practise desktop GUI development in Python. It plays audio and video, manages a playlist, and remembers that playlist between sessions. It started from a small Tkinter music-player tutorial exercise and was extended into a fuller player with a playlist panel, seek bar, volume control and video support.

## Features
- Plays audio (MP3, WAV, OGG, FLAC, M4A, AAC, WMA) and video (MP4, MKV, AVI, MOV, WMV, WEBM)
- Add individual files or whole folders; remove items or clear the playlist
- Play, pause, stop, next, previous, shuffle and repeat
- Seek bar with elapsed and total time
- Volume slider and mute
- Full-screen mode and a show/hide playlist panel
- Playlist saved on exit and restored on start
- Keyboard shortcuts

## Keyboard shortcuts
| Key | Action |
|---|---|
| Space | Play / pause |
| Left / Right | Skip back / forward 10 seconds |
| Page Up / Page Down | Previous / next item |
| Up / Down | Volume up / down |
| M | Mute |
| F or double-click video | Full screen |
| L | Show / hide playlist |
| Ctrl+O | Open files |
| Delete | Remove selected item |

## Tech stack
Python 3.12, Tkinter, python-vlc (video and audio), pygame (audio fallback), mutagen (track length), PyInstaller (packaging).

## Getting started
1. Install [VLC](https://www.videolan.org/vlc/). Use the 64-bit version if your Python is 64-bit. VLC is needed for in-app video.
2. Clone the repo and install dependencies with the same Python you will run the app with:
   ```
   git clone https://github.com/emmanuelyawduodu/duoplay.git
   cd duoplay
   python -m pip install -r requirements.txt
   ```
3. Run:
   ```
   python media_player.py
   ```

Without VLC the app falls back to audio-only playback, and video files open in your system's default player.

## Build a Windows executable
```
python -m pip install pyinstaller
python -m PyInstaller --onefile --windowed --name "DuoPlay" media_player.py
```
The executable appears in `dist/`. Video playback still needs VLC installed on the machine unless you bundle VLC's files with your build.

## Known limitations
- Video playback inside the window depends on VLC.
- Seeking in the audio-only fallback works best with MP3 and OGG files.
- Built and tested on Windows.

## Roadmap
- Album art and track metadata display
- Queue view and drag-to-reorder playlist
- Playback speed control
- Light theme

## Credits
- Playback engine: [VLC](https://www.videolan.org/) via python-vlc, and [pygame](https://www.pygame.org/)
- Initial structure inspired by a beginner Python Tkinter music-player tutorial project

## Author
**Emmanuel Duodu** - [GitHub](https://github.com/emmanuelyawduodu) | [LinkedIn](https://linkedin.com/in/emmanuelduodu)

## License
MIT. See [LICENSE](LICENSE).
