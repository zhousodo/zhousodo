<p align="center">
  <a href="https://cameraworkflow.com/">
    <img src="./assets/masthead.svg" width="100%" alt="Lenscript (光子方程) — Your negatives stay in your darkroom." />
  </a>
</p>

<p align="center">
  <a href="https://cameraworkflow.com/"><strong>CameraWorkflow.com</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://tonedeck.lenscript.cn/">ToneDeck</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://mark.lenscript.cn/en/">FocaFrame</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://cameraworkflow.com/lab/">Camera Lab</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://apps.apple.com/developer/id6829580332">App Store</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://lenscript.cn/">光子方程中文站</a>
</p>

<br />

Modern photography software wants your RAW negatives on its servers and a monthly rent on your craft.  
**Lenscript (光子方程)** builds optical software that executes **entirely on your own silicon** — browser-native WebGL2 color darkrooms, Rust/WebAssembly archival framing, wireless cinema monitors, and open camera protocol research.

<br />

<p align="center">
  <a href="https://cameraworkflow.com/">
    <img src="./assets/studios-triptych.svg" width="100%" alt="ToneDeck Film Darkroom, FocaFrame Archival Framing, and SolPin Field Ephemeris" />
  </a>
</p>

### Three Browser Darkrooms — Zero Cloud Uploads

- **[ToneDeck](https://tonedeck.lenscript.cn/)** — 60fps local WebGL2 film color studio. Maps 45 camera Log curves through ACES 1.3 and AgX into measured 33³ film emulsions with live waveform scopes, exporting directly to DaVinci Resolve, Lightroom, Capture One, and Nikon `.NP3` bodies.
- **[FocaFrame](https://mark.lenscript.cn/en/)** ([`MarkLenscript`](https://github.com/zhousodo/MarkLenscript)) — Museum-grade cotton-rag mats and 35mm/120 film borders rendered locally in Rust & WebAssembly. Preserves Display P3 color while stripping GPS coordinates and hidden IFD1 preview thumbnails before a photo ever leaves your machine.
- **[SolPin & CameraWorkflow Lab](https://cameraworkflow.com/lab/)** — Client-side [NOAA solar & Milky Way ephemeris](https://cameraworkflow.com/products/solpin/sun/) paired with eighteen zero-login optical and diagnostic instruments running in browser memory.

<br />

### Open Camera Engineering & Research

We publish open-source parsers and empirical camera datasets so photographers don't have to upload 80 MB RAW files to ad-heavy server scripts just to inspect their own gear:

- **[`camera-shutter-count`](https://github.com/zhousodo/camera-shutter-count)** *(MIT · Zero Dependencies · TypeScript)* — Reads mechanical shutter actuations straight from Sony `ARW`, Nikon `NEF`, Fujifilm `RAF`, and Pentax `PEF` MakerNotes in Browser or Node.js, with lossless in-place JPEG GPS stripping. → [Try in Browser](https://cameraworkflow.com/lab/shutter-count/)
- **[Lossless C2PA & False "AI Info" Scrubber](https://cameraworkflow.com/lab/ai-metadata-remover/)** — Surgically removes JPEG `APP11` C2PA JUMBF boxes and `DigitalSourceType` tags that cause social platforms to mislabel real camera photographs as AI-generated, without re-encoding a single pixel.
- **[RAW, Color & Sensor Workbench](https://cameraworkflow.com/lab/)** — Client-side [Nikon `.NP3` Picture Control builder](https://cameraworkflow.com/lab/nikon-np3/), [RAW-to-JPG extractor](https://cameraworkflow.com/lab/raw-to-jpg/), [dark-frame hot-pixel inspector](https://cameraworkflow.com/lab/sensor-test/), [8 kHz custom shutter acoustics](https://cameraworkflow.com/lab/shutter-sound/), and [optical DoF / NPF calculators](https://cameraworkflow.com/lab/dof/).
- **[CC-BY-4.0 Camera Protocol & EXIF Datasets](https://zhousodo.github.io/#datasets)** — Empirical [Wireless & USB Protocol Study across 166 camera bodies](https://cameraworkflow.com/lab/camera-protocols-2026/) ([JSON](https://cameraworkflow.com/data/camera-protocols-2026.json)) and reproducible [`exiftool` EXIF Survival Matrix](https://cameraworkflow.com/lab/exif-matrix/) ([JSON](https://cameraworkflow.com/data/exif-survival-matrix.json)).

<br />

### Native Field & Mobile Instruments

Built for working on location without cellular signal or cloud sign-in ([iOS App Store](https://apps.apple.com/developer/id6829580332) · [Global Product Index](https://cameraworkflow.com/)):

- **On-Camera Field Monitors** — **[Zimuth](https://cameraworkflow.com/products/zimuth/)** *(dedicated Wi-Fi / USB-C / UVC cinema monitor verified on Nikon ZR, Z9 & Z5II)* · **[Zlens](https://cameraworkflow.com/products/zlens/)** *(multi-brand wireless tethering, live LUT scopes & RAW hub — [EN](https://cameraworkflow.com/products/zlens/) / [JA](https://cameraworkflow.com/ja/products/zlens/) / [ZH](https://lenscript.cn/products/zlens/))* · **[Zpocket](https://cameraworkflow.com/products/zpocket/)** *(wireless monitor, teleprompter & LUTs for handheld gimbals)*
- **Print & Portrait Craft** — **[FocaFrame iOS](https://mark.lenscript.cn/en/)** *(native HEIC batch archival framing)* · **[KataPose](https://cameraworkflow.com/products/katapose/)** *(108 illustrated portrait pose guides with live AR outlines & offline voice cues)*
- **Light & Location Memory** — **[SolPin](https://cameraworkflow.com/products/solpin/)** *(offline golden-hour & Milky Way azimuth planner)* · **[PopWalk](https://cameraworkflow.com/products/buji/)** *(3D miniature street photo-walk journal from EXIF)* · **[PinWake](https://cameraworkflow.com/products/pinwake/)** *(saved-place map & 200m walking proximity radar)*

<br />

<p align="center">
  <sub>
    <a href="https://cameraworkflow.com/">cameraworkflow.com</a> &nbsp;·&nbsp;
    <a href="https://lenscript.cn/">lenscript.cn</a> &nbsp;·&nbsp;
    <a href="https://zhousodo.github.io/">zhousodo.github.io</a> &nbsp;·&nbsp;
    <a href="mailto:donaldkuke@gmail.com">donaldkuke@gmail.com</a>
  </sub>
</p>
