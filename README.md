<div align="center">

# Lenscript Studio (光子方程)

**Local-first photography web studios, free browser calculators, one-time buyout mobile apps & open CC-BY-4.0 camera datasets — zero cloud uploads, no mandatory subscriptions.**

[![Official Hub](https://img.shields.io/badge/Hub-lenscript.cn%2Fen-111827?style=flat-square)](https://lenscript.cn/en/)
[![ToneDeck 2.0](https://img.shields.io/badge/ToneDeck%202.0-WebGL2%20Film%20LUT%20Studio-E5A93B?style=flat-square)](https://tonedeck.lenscript.cn/)
[![FocaFrame](https://img.shields.io/badge/FocaFrame-WASM%20EXIF%20Borders-16A34A?style=flat-square)](https://mark.lenscript.cn/en/)
[![App Store](https://img.shields.io/badge/Apple%20App%20Store-7%20Live%20iOS%20Apps-0D96F6?style=flat-square&logo=apple&logoColor=white)](https://apps.apple.com/developer/id6829580332)
[![Portal](https://img.shields.io/badge/GitHub%20Pages-zhousodo.github.io-374151?style=flat-square)](https://zhousodo.github.io/)

</div>

---

## Flagship Zero-Upload Web Studios

- **[ToneDeck 2.0](https://tonedeck.lenscript.cn/)** — 60fps browser-local WebGL2 film darkroom & 3D LUT generator: 45 camera Log spaces (Sony S-Log3, DJI D-Log M, Apple Log, Fuji F-Log2, Nikon N-Log, Canon C-Log), ACES 1.3 + MIT AgX, 66 33³ LUTs, live scopes & 21 export formats (`.cube`, `.xmp`, `.dng`, `.drfx`, `.dctl`, `.NP3`). Free preview + 11 free converters; optional one-time buyout (`$9 / $49`, zero subscriptions). → [8-Tool Film Emulation Comparison](https://tonedeck.lenscript.cn/compare/best-film-emulation-tools-2026)
- **[FocaFrame Web](https://mark.lenscript.cn/en/)** ([Showcase Repo](https://github.com/zhousodo/MarkLenscript)) — Free Rust/WebAssembly EXIF photo border studio (55 gallery & film styles, 29 camera brands, 11 RAW formats) with mandatory GPS + embedded IFD1 thumbnail removal. → [EXIF Frame Comparison](https://mark.lenscript.cn/en/compare/)
- **[Lenscript Free Photography Lab](https://lenscript.cn/en/lab/)** — 100% browser-local utilities with zero login:
  - [Browser Shutter Count Checker (Sony ARW / Nikon NEF / Fuji RAF / Pentax PEF)](https://lenscript.cn/en/lab/shutter-count/) · [MIT Open-Source Repo (`camera-shutter-count`)](https://github.com/zhousodo/camera-shutter-count)
  - [EXIF / XMP / GPS Privacy Inspector](https://lenscript.cn/en/lab/exif/)
  - [SolPin NOAA Sun Azimuth, Golden Hour & Milky Way Planner (133 Spots)](https://lenscript.cn/en/products/solpin/sun/)
  - [Crop Factor & Equivalent Focal Length](https://lenscript.cn/en/lab/crop-factor/) · [Depth of Field & Diffraction](https://lenscript.cn/en/lab/dof/) · [NPF Astro Shutter](https://lenscript.cn/en/lab/astro-shutter/) · [Exposure & ND Timer](https://lenscript.cn/en/lab/exposure/) · [RAW/4K/8K Storage Calculator](https://lenscript.cn/en/lab/storage-calc/)

## Open-Source Packages & CC-BY-4.0 Camera Engineering Datasets

- **[`zhousodo/camera-shutter-count`](https://github.com/zhousodo/camera-shutter-count)** *(MIT · 0 dependencies · Browser & Node.js)* — Local camera shutter count parser (Sony `0x9050`, Nikon `0x00A7`, Fujifilm `0x1438` JPEG/RAF, Pentax `0x005D` + Olympus/Canon honest boundaries) and lossless JPEG GPS + IFD1 thumbnail privacy stripper. → [Live Hosted Lab](https://lenscript.cn/en/lab/shutter-count/) · [Release v1.0.0](https://github.com/zhousodo/camera-shutter-count/releases/tag/v1.0.0)
- **[2026 166-Camera Wireless & USB Protocol Study](https://lenscript.cn/en/lab/camera-protocols-2026/)** (`[JSON](https://lenscript.cn/data/camera-protocols-2026.json)`) — Sony, Canon, Nikon, Fujifilm & Ricoh GR protocol breakdown & EU RED firmware analysis (1/166 Sony α7C II hardware E0 logged; 165 protocol-profiled).
- **[Reproducible `exiftool 12.76` EXIF Survival Matrix](https://lenscript.cn/en/lab/exif-matrix/)** (`[JSON](https://lenscript.cn/data/exif-survival-matrix.json)`) — 9 sharing/export paths & selective GPS stripping commands.

## Native iOS & Android Photography Apps

*(7 iOS apps live on global Apple App Storefronts outside Mainland China; SolPin currently pending iOS review while Web & Android are live.)*

| App | Focus | Official Page |
|---|---|---|
| **Zlens** | 166-camera wireless remote, live view LUT monitor & RAW hub | [English](https://lenscript.cn/en/products/zlens/) · [日本語](https://lenscript.cn/ja/products/zlens/) |
| **Zimuth** | Independent Nikon Z Wi-Fi / USB-C / UVC cinema field monitor (verified on ZR, Z9, Z5II) | [lenscript.cn/en/products/zimuth/](https://lenscript.cn/en/products/zimuth/) |
| **Zpocket** | Independent wireless monitor, teleprompter & LUT studio for pocket gimbals | [lenscript.cn/en/products/zpocket/](https://lenscript.cn/en/products/zpocket/) |
| **FocaFrame** | 55 EXIF gallery/film borders, native HEIC & batch album export | [mark.lenscript.cn/en/](https://mark.lenscript.cn/en/) |
| **KataPose** | 108 live AR portrait pose guides across 34 scenes & offline voice coaching | [lenscript.cn/en/products/katapose/](https://lenscript.cn/en/products/katapose/) |
| **PopWalk** | Offline 3D miniature street photo-walk journal & 60fps reels | [lenscript.cn/en/products/buji/](https://lenscript.cn/en/products/buji/) |
| **PinWake** | Local saved-place map (30+ link parsers + batch OCR) & 200m walk radar | [lenscript.cn/en/products/pinwake/](https://lenscript.cn/en/products/pinwake/) |
| **SolPin** | NOAA sun/golden-hour/Milky Way light planner & 133 global spots | [lenscript.cn/en/products/solpin/](https://lenscript.cn/en/products/solpin/) |

---

- **Portal**: https://lenscript.cn/en/ · https://zhousodo.github.io/
- **Contact**: `donaldkuke@gmail.com`
