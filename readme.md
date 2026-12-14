# Elglass

### in another language
- Guide [readme-pt-BR.md ](https://github.com/DrakanX/Elglass/blob/main/readme-pt-BR.md)

Elglass is an app for **Linux and Windows** that translates the text on your screen
without interrupting what you are doing. You press a shortcut, select the desired area,
and the program recognizes the text, translates it and shows the result in a floating
balloon or directly over the original image. Voice narration is optional.

Recognition can be done **locally**, without sending the image to the internet, or by an
**online OCR service**. Translation can be done by cloud-based online translation
services. Elglass can also convert text to speech, with cloud AI voices at different
quality levels, translate what you say into the microphone and continuously monitor a
region of the screen.

It is distributed ready to use: **AppImage on Linux** and an **installer with an
executable on Windows**. There is no need to compile anything or install development
tools.

## Features

### Capture and translation

- Capture an area of the screen with a global shortcut.
- Repeat the last selected area.
- Automatic region with continuous translation.
- Auto-translation area outlined on screen, with separate show and edit.
- Pause and resume auto-translation with a shortcut.
- Result in a floating balloon or over the original image.
- Option to show the original text alongside the translation.
- Clipboard translation.
- "Follow the mouse" mode to translate whatever is under the cursor.

### OCR

- Local OCR with PaddleOCR-VL 1.6.
- Lightweight local OCR with PP-OCRv6.
- Online OCR with a cloud service.
- Automatic language detection and support for Latin, CJK and Japanese scripts.

### Translation

- Online translation with a cloud service.
- Choice of source language (or automatic detection) and target language.

### Voice

- Text-to-speech with a normal-quality cloud AI voice.
- Text-to-speech with a high-quality cloud AI voice.
- Choice of voice, speed and volume.
- Voice translation with a microphone and push-to-talk.
- Choice of two voice recognition engines: Google (default, needs no key) and Gemini 3.5
  Transcribe Live (needs a key from Google AI Studio).
- Microphone indicator that shows when Elglass is listening and when your voice is being
  detected.
- Noise rejection with Silero VAD: background noise is not mistaken for speech, and the
  phrase ends when you stop talking.
- Option to narrate the translation or the original text.

### Interface

- Settings window organized by sections.
- 2 visual themes: white and black.
- Interface in three languages.
- System tray icon.
- Start with the system.
- Configurable shortcuts.
- Master switch to turn captures and narration on and off.
- Commands to integrate Elglass with desktop shortcuts.

## Requirements

### Windows

- **Windows 10 (version 1903 or newer) or Windows 11, 64-bit.** ARM64 is not supported
  by the official package.
- **Up-to-date video driver.** With Vulkan (NVIDIA/AMD/Intel), PaddleOCR-VL OCR runs on
  the GPU; without Vulkan, Elglass falls back to PP-OCRv6 on the CPU and keeps working.
- **Internet connection on the first run.** The components Elglass needs for your
  hardware are downloaded only once.
- **About 2 GB of free disk space.**
- You do **not** need to install Visual Studio, Visual C++ or any other development tool.

## How to run

### Windows

1. Run the installer.
2. Open **Elglass**. On the first run it checks the required components and shows a
   progress bar, then opens the window.
3. The icon appears in the system tray; the global shortcuts and the settings window work
   as on Linux.

### Linux

Run the Elglass AppImage file.

## Known limitations

### Black capture (Windows)

Games running in exclusive full-screen mode and windows protected by DRM cannot be
captured by Windows, so the capture comes out black. Capture the surrounding region
instead.

# LICENSE
- Program license [LICENSE.md](https://github.com/DrakanX/Elglass/blob/main/LICENSE.md)
- Other licenses [THIRD_PARTY_LICENSES.md](https://github.com/DrakanX/Elglass/blob/main/THIRD_PARTY_LICENSES.md)
