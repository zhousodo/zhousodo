<div align="center">

# Lenscript Studio (光子方程 · CameraWorkflow.com)

**Local-first photography web studios, 18+ zero-upload browser lab tools, one-time buyout mobile apps & open CC-BY-4.0 camera datasets — zero cloud uploads, no mandatory subscriptions.**

[![Global Hub](https://img.shields.io/badge/Global%20Hub-cameraworkflow.com-111827?style=flat-square)](https://cameraworkflow.com/)
[![ToneDeck 2.0](https://img.shields.io/badge/ToneDeck%202.0-WebGL2%20Film%20LUT%20Studio-E5A93B?style=flat-square)](https://tonedeck.lenscript.cn/)
[![FocaFrame](https://img.shields.io/badge/FocaFrame-WASM%20EXIF%20Borders-16A34A?style=flat-square)](https://mark.lenscript.cn/en/)
[![App Store](https://img.shields.io/badge/Apple%20App%20Store-7%20Live%20iOS%20Apps-0D96F6?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/developer/id6829580332)
[![Portal](https://img.shields.io/badge/GitHub%20Pages-zhousodo.github.io-374151?style=flat-square)](https://zhousodo.github.io/)

</div>

---

## Flagship Zero-Upload Web Studios

- **[ToneDeck 2.0](https://tonedeck.lenscript.cn/)** — 60fps browser-local WebGL2 film darkroom & 3D LUT generator: 45 camera Log spaces (Sony S-Log3, DJI D-Log M, Apple Log, Fuji F-Log2, Nikon N-Log, Canon C-Log), ACES 1.3 + MIT AgX, 66 33³ LUTs, live scopes & 21 export formats (`.cube`, `.xmp`, `.dng`, `.drfx`, `.dctl`, `.NP3`). Free preview + 11 free converters; optional one-time buyout (**`$4.99` Creator Pack / `$19.99` Founder Lifetime**; CN `¥9.9 / ¥59.9`, zero subscriptions). → [8-Tool Film Emulation Comparison](https://tonedeck.lenscript.cn/compare/best-film-emulation-tools-2026)
- **[FocaFrame Web](https://mark.lenscript.cn/en/)** ([Showcase Repo](https://github.com/zhousodo/MarkLenscript)) — Free Rust/WebAssembly EXIF photo border studio (55 gallery & film styles, 29 camera brands, 11 RAW formats) with mandatory GPS + embedded IFD1 thumbnail removal. → [EXIF Frame Comparison](https://mark.lenscript.cn/en/compare/)
- **[CameraWorkflow Free Photography Lab (18+ Zero-Upload Tools)](https://cameraworkflow.com/lab/)** ([简体中文主站 `lenscript.cn`](https://lenscript.cn/)) — 100% browser-local utilities with zero login:
  - **[AI Metadata & C2PA Lossless Remover](https://cameraworkflow.com/lab/ai-metadata-remover/)** — Surgically removes JPEG APP11 C2PA JUMBF & IPTC `DigitalSourceType` tags that trigger false Instagram/TikTok "AI info" flags on real camera photos without re-encoding pixels or wiping EXIF/ICC.
  - **[Browser Shutter Count Checker (Sony ARW / Nikon NEF / Fuji RAF / Pentax PEF)](https://cameraworkflow.com/lab/shutter-count/)** · [MIT Open-Source Repo (`camera-shutter-count`)](https://github.com/zhousodo/camera-shutter-count)
  - **[Nikon `.NP3 / .YF4` Film Recipe Converter](https://cameraworkflow.com/lab/nikon-np3/)** · **[Custom Camera Shutter Sound Creator (8 kHz WAV)](https://cameraworkflow.com/lab/shutter-sound/)** · **[Zero-Upload RAW-to-JPG Converter](https://cameraworkflow.com/lab/raw-to-jpg/)** · **[Camera Sensor Hot/Dead Pixel Inspector](https://cameraworkflow.com/lab/sensor-test/)**
  - **[EXIF / XMP / GPS Privacy Inspector](https://cameraworkflow.com/lab/exif/)** · **[SolPin NOAA Sun Azimuth, Golden Hour & Milky Way Planner (133 Spots)](https://cameraworkflow.com/products/solpin/sun/)**
  - [Film Recipe Studio](https://cameraworkflow.com/lab/film-recipe/) · [EXIF Stats](https://cameraworkflow.com/lab/exif-stats/) · [Carousel Split](https://cameraworkflow.com/lab/carousel-split/) · [Social Crop](https://cameraworkflow.com/lab/social-crop/) · [Print Size](https://cameraworkflow.com/lab/print-size/) · [Timelapse](https://cameraworkflow.com/lab/timelapse/) · [Crop Factor](https://cameraworkflow.com/lab/crop-factor/) · [Depth of Field & Diffraction](https://cameraworkflow.com/lab/dof/) · [NPF Astro Shutter](https://cameraworkflow.com/lab/astro-shutter/) · [Exposure & ND Timer](https://cameraworkflow.com/lab/exposure/) · [RAW/4K/8K Storage Calculator](https://cameraworkflow.com/lab/storage-calc/)

## Open-Source Packages & CC-BY-4.0 Camera Engineering Datasets

- **[`zhousodo/camera-shutter-count`](https://github.com/zhousodo/camera-shutter-count)** *(MIT · 0 dependencies · Browser & Node.js)* — Local camera shutter count parser (Sony `0x9050`, Nikon `0x00A7`, Fujifilm `0x1438` JPEG/RAF, Pentax `0x005D` + Olympus/Canon honest boundaries) and lossless JPEG GPS + IFD1 thumbnail privacy stripper. → [Live Hosted Lab](https://cameraworkflow.com/lab/shutter-count/) · [Release v1.0.0](https://github.com/zhousodo/camera-shutter-count/releases/tag/v1.0.0)
- **[2026 166-Camera Wireless & USB Protocol Study](https://cameraworkflow.com/lab/camera-protocols-2026/)** ([JSON](https://cameraworkflow.com/data/camera-protocols-2026.json)) — Sony, Canon, Nikon, Fujifilm & Ricoh GR protocol breakdown (38.6% still 2.4 GHz-only) & EU RED firmware analysis (`1/166` Sony α7C II hardware E0 verified; 165 protocol-archived).
- **[Reproducible `exiftool 12.76` EXIF Survival Matrix](https://cameraworkflow.com/lab/exif-matrix/)** ([JSON](https://cameraworkflow.com/data/exif-survival-matrix.json)) — 9 sharing/export paths & selective GPS stripping commands.

## Native iOS & Android Photography Apps

*(7 iOS apps live on global Apple App Storefronts outside Mainland China; SolPin currently pending iOS review while Web & Android are live.)*

| App | Focus | Official Page |
|---|---|---|
| **Zlens** | 166-camera wireless remote, live view LUT monitor & RAW hub (`1/166` Sony α7C II hardware E0 verified + 165 protocol-archived) | [English](https://cameraworkflow.com/products/zlens/) · [日本語](https://cameraworkflow.com/ja/products/zlens/) · [中文](https://lenscript.cn/products/zlens/) |
| **Zimuth** | Independent Nikon Z Wi-Fi / USB-C / UVC cinema field monitor (hardware-verified on Nikon ZR, Z9, Z5II) | [cameraworkflow.com/products/zimuth/](https://cameraworkflow.com/products/zimuth/) |
| **Zpocket** | Independent wireless monitor, teleprompter & LUT studio for pocket gimbals | [cameraworkflow.com/products/zpocket/](https://cameraworkflow.com/products/zpocket/) |
| **FocaFrame** | 55 EXIF gallery/film borders, native HEIC & batch album export | [mark.lenscript.cn/en/](https://mark.lenscript.cn/en/) |
| **KataPose** | 108 live AR portrait pose guides across 34 scenes & offline voice coaching | [cameraworkflow.com/products/katapose/](https://cameraworkflow.com/products/katapose/) |
| **PopWalk** | Offline 3D miniature street photo-walk journal & 60fps reels | [cameraworkflow.com/products/buji/](https://cameraworkflow.com/products/buji/) |
| **PinWake** | Local saved-place map (30+ link parsers + batch OCR) & 200m walk radar | [cameraworkflow.com/products/pinwake/](https://cameraworkflow.com/products/pinwake/) |
| **SolPin** | NOAA sun/golden-hour/Milky Way light planner & 133 global spots | [cameraworkflow.com/products/solpin/](https://cameraworkflow.com/products/solpin/) |

---

- **Global Portal**: https://cameraworkflow.com/ · **中文官网**: https://lenscript.cn/ · **Developer Portal**: https://zhousodo.github.io/
- **Contact**: `donaldkuke@gmail.com`
