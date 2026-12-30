# Midnight SDR

A free SDR receiver program for Windows 11 (64-bit), by Now On The Radio DX.

![Main screen](screenshot_main.jpg)

## Receivers

- Microtelecom PERSEUS (direct connection)
- Airspy HF+ Discovery (direct connection)
- Other receivers via SoapySDR (including RTL-SDR dongles)

## Modes and decoders

AM / SAM / LSB / USB / CW / NFM / WFM / DRM, with built-in decoders for FT8, NAVTEX (including Japanese NAVTEX on 424 kHz), WEFAX, SSTV, AIS with a world map, Shortwave Radiogram auto-receive, and HFDL. LRPT (Meteor weather satellites) is in stage 1: one click tunes to 137.900 MHz and starts IQ recording.

![FULL wideband display](screenshot_lrpt.jpg)

## Features

- "NOW ON" station lists: stations on the air right now, sorted by distance from you
- Station lists from EiBi / AOKI / HFCC, a built-in Japanese FM list, and your own editable USER lists
- Automatic SINPO measurement
- Three listening events: the "SWL Stamp Rally" (1,642 longwave / mediumwave / shortwave / FM targets), "SOS - Save Our Signals" for the 33 Morse stations still on the air, and "AIR MAIL - Letters from the Sky" for the 131 HFDL frequencies
- A big HFDL map window with aircraft positions, plus full HFDL decoding
- Everything is remembered: frequency, window position and size, and all settings
- Recordings are saved in a visible "recording" folder inside the program folder
- Illustrated manual built into the program
- Built-in update check: new versions can be applied from inside the program

## First, switch the language

The program starts in English the first time you run it. To use another language, open the Settings panel (the icon at the top left of the main window), find the Language row, and select your language. Six languages are available: Japanese, English, Simplified Chinese, Traditional Chinese, Korean and Russian. The manual is multilingual too.

## Download

The full package (v1.0.0) is on Google Drive:

- Main package only (70,505,299 bytes)
  https://drive.google.com/file/d/1qGpntfG_qmzvQlwjlDjvXwVOuDSL6--_/view?usp=sharing
- With the VIGIL tools (132,893,493 bytes)
  https://drive.google.com/file/d/1NX03XV9B64heWbrPWspV5zGfBaoHIeD4/view?usp=sharing

Extract the ZIP and start `MidnightSDR.exe`. No installation is needed. After that, updates arrive through the built-in updater.

The latest update (v1.13.0) is also available from the Releases page on GitHub.

## About DRM audio

For license reasons, the AAC decoder DLL is not included. If you want DRM audio, please download `libfdk-aac-2.dll` yourself and place it in the `app` folder of Midnight SDR. DRM station names and text messages work without it.

## Feedback

Reception reports and feedback are very welcome via GitHub Issues or the "Now on the Radio - DX FORUM".

Free software, no warranty. Not an official product of any receiver manufacturer.

## License

Midnight SDR is freeware. (c) Komatsubara. You may download and use it free of charge. Redistribution of the unmodified package is allowed. Modification and redistribution of modified versions, and selling the software, are not allowed without permission. This software is not open source. See the LICENSE file for the full text. Third-party components are under their own licenses (see Credits below).

## Credits

Midnight SDR is built with the work of many projects. Thank you to all of them.

- Airspy HF+ support: libairspyhf (Airspy)
- PERSEUS support: perseus-sdr library
- SoapySDR (Pothosware) and librtlsdr (GPL) for other receivers
- Python, PySide6 / Qt, NumPy
- The VIGIL tools use LAME (LGPL), FFmpeg (LGPL build) and whisper.cpp / Whisper (MIT)

Full license texts are included in the `licenses` folder of the package.

---

## Note for users outside Japan

The bundled FM station list covers Japanese stations only. If you are outside Japan, you can delete `app/fm_list.csv` (the FM list will simply be empty), or replace it with your own CSV list in the same format. You can also register your own lists in the USER list.
