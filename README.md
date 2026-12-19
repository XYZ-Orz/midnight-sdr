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

The program starts in Japanese. Open the Settings panel (the icon at the top left of the main window), find the row labeled "言語 / Language", and select your language. Six languages are available: Japanese, English, Simplified Chinese, Traditional Chinese, Korean and Russian. The manual is multilingual too.

## Download

The full package (v0.8.0) is on Google Drive:

- `MidnightSDR_v080_Windows.zip` — main package
  https://drive.google.com/file/d/1_ZyP6FiKK5LQZzpPGsygkwBK_0HSWIEd/view?usp=sharing
- `MidnightSDR_v080_with_VIGIL_tools_Windows.zip` — with the VIGIL tools
  https://drive.google.com/file/d/1uG8hMVeS8ehDrTD1vg-IQtVZXfrZqnHy/view?usp=sharing

Extract the ZIP and start `MidnightSDR.exe`. No installation is needed. After that, updates arrive through the built-in updater.

## About DRM audio

For license reasons, the AAC decoder DLL is not included. If you want DRM audio, please download `libfdk-aac-2.dll` yourself and place it in the `app` folder of Midnight SDR. DRM station names and text messages work without it.

## Feedback

Reception reports and feedback are very welcome via GitHub Issues or the "Now on the Radio - DX FORUM".

Free software, no warranty. Not an official product of any receiver manufacturer.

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

---

# Midnight SDR（日本語）

Windows 11（64ビット）用の、無料のSDR受信ソフトです。PERSEUS／Airspy HF+ Discovery に直接接続でき、その他の受信機は SoapySDR 経由で使えます。AM／SAM／LSB／USB／CW／NFM／WFM／DRM 対応で、FT8・NAVTEX（424kHz和文含む）・WEFAX・SSTV・AIS・Radiogram・HFDL のデコーダーを内蔵しています。

フル版（v0.8.0）は Google ドライブにあります。本体のみ版: https://drive.google.com/file/d/1_ZyP6FiKK5LQZzpPGsygkwBK_0HSWIEd/view?usp=sharing ／ VIGIL同梱版: https://drive.google.com/file/d/1uG8hMVeS8ehDrTD1vg-IQtVZXfrZqnHy/view?usp=sharing その後の更新は、ソフト内の自動更新でそのまま届きます。
