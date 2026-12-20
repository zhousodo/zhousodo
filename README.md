<p align="center">
  <a href="https://cameraworkflow.com/">
    <img src="./assets/cover-window-35mm.svg" width="100%" alt="Lenscript 光子方程 — Handy tools for people who take photos seriously." />
  </a>
</p>

<p align="center">
  <a href="https://cameraworkflow.com/"><strong>cameraworkflow.com</strong></a> &nbsp;<sub>English Studio &amp; Lab</sub>
  &nbsp;&nbsp;&nbsp;&nbsp;·&nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://lenscript.cn/"><strong>lenscript.cn</strong></a> &nbsp;<sub>光子方程中文主站</sub>
</p>

<br />

照片留在你自己的机器里处理，不传服务器，也不按月收租。  
按一次拍片从出门到归案的顺序，我们写了下面这几件顺手的小工具，也把研究机身底层时攒下的代码与数据一并公开出来。

<sub>Every RAW frame stays on your own silicon with zero cloud uploads. Below are the local instruments we build for each stage of a shoot, alongside our open-source camera binary parsers and protocol studies.</sub>

<br />

### 01 · 出门前 / Before Light Breaks

- **[SolPin 光位](https://cameraworkflow.com/products/solpin/sun/)**（[中文](https://lenscript.cn/products/solpin/)）— 离线推算太阳方位角、黄金蓝调时刻与银心升落高度，记下全球 133 处风光机位。
- **[PinWake 点醒](https://cameraworkflow.com/products/pinwake/)**（[中文](https://lenscript.cn/products/pinwake/)）— 把散落在地图、帖子与相册截图里的想拍地点收进本地地图，步行路过 200 米内轻声提醒。

### 02 · 拍摄时 / On Location

- **[Zimuth](https://cameraworkflow.com/products/zimuth/)** · **[Zlens 掌镜](https://cameraworkflow.com/products/zlens/)**（[中文](https://lenscript.cn/products/zlens/) / [日本語](https://cameraworkflow.com/ja/products/zlens/)）· **[Zpocket](https://cameraworkflow.com/products/zpocket/)** — 把手边的 iPhone 和 iPad 变成尼康 Z、索尼微单与口袋云台的无线 / USB-C 监视器，现场看波形图、伪色、3D LUT 与同轴提词。
- **[KataPose 咔位](https://cameraworkflow.com/products/katapose/)**（[中文](https://lenscript.cn/products/katapose/)）— 34 类实景下的 108 幅人像手绘构图线稿，叠进取景框里边看边拍。

<br />

<p align="center">
  <a href="https://cameraworkflow.com/">
    <img src="./assets/darkroom-diptych.svg" width="100%" alt="Blue hour mountain ridge and silver-gelatin darkroom fiber prints" />
  </a>
</p>

<br />

### 03 · 回家后 / Back at the Desk

- **[ToneDeck](https://tonedeck.lenscript.cn/)** — 浏览器里的 60 帧 WebGL2 胶片调色台。45 种相机 Log 经 ACES 1.3 与 AgX 落入实测 33³ 胶片曲线，直接导出 `.cube`、Lightroom `.xmp` 与尼康机内 `.NP3`。
- **[FocaFrame 镜笺](https://mark.lenscript.cn/en/)**（[中文版](https://mark.lenscript.cn/) · [`MarkLenscript`](https://github.com/zhousodo/MarkLenscript)）— Rust 与 WebAssembly 在本地装裱 55 款棉浆画廊卡纸与 135 / 120 胶片边，导出时自动抹去隐藏 GPS 与缩略图。
- **[PopWalk 步迹](https://cameraworkflow.com/products/buji/)**（[中文](https://lenscript.cn/products/buji/)）— 读一段相册 EXIF 时间线，离线排成街角 3D 微缩漫步手账。

### 04 · 机身底层与开源 / Open Bench

- **[`camera-shutter-count`](https://github.com/zhousodo/camera-shutter-count)** *(MIT · 零依赖 TypeScript)* — 不用把八十兆的 RAW 传给陌生网站，直接在浏览器内存解出索尼 `0x9050`、尼康 `0x00A7`、富士 `0x1438`、宾得 `0x005D` 机械快门次数。→ [English Lab](https://cameraworkflow.com/lab/shutter-count/) · [中文测快门](https://lenscript.cn/lab/shutter-count/)
- **[无损剥离社媒误标“AI 生成”元数据](https://cameraworkflow.com/lab/ai-metadata-remover/)**（[中文工具](https://lenscript.cn/lab/ai-metadata-remover/)）— 只切掉触发平台误判的 `APP11` C2PA 数据块，不重编半颗像素，完整保留拍摄 EXIF 与色彩配置。
- **[18+ 零上传浏览器实验室](https://cameraworkflow.com/lab/)**（[中文目录](https://lenscript.cn/lab/)）— 含 [尼康 `.NP3` 色彩配方读写](https://cameraworkflow.com/lab/nikon-np3/)、[浏览器本地 RAW 转 JPG](https://cameraworkflow.com/lab/raw-to-jpg/)、[暗场坏点与灰尘检测](https://cameraworkflow.com/lab/sensor-test/)、[8 kHz 快门声波定制](https://cameraworkflow.com/lab/shutter-sound/) 与 [景深衍射计算](https://cameraworkflow.com/lab/dof/)。
- **[公开相机工程档案 (CC-BY-4.0)](https://zhousodo.github.io/#research)** — [166 台主流机身无线与 USB 联机协议实测](https://cameraworkflow.com/lab/camera-protocols-2026/)（[JSON](https://cameraworkflow.com/data/camera-protocols-2026.json)）· [`exiftool` 跨平台 EXIF 存活矩阵](https://cameraworkflow.com/lab/exif-matrix/)（[JSON](https://cameraworkflow.com/data/exif-survival-matrix.json)）。

<br />

<p align="center">
  <sub>
    <a href="https://cameraworkflow.com/">cameraworkflow.com</a> &nbsp;·&nbsp;
    <a href="https://lenscript.cn/">lenscript.cn</a> &nbsp;·&nbsp;
    <a href="https://apps.apple.com/developer/id6829580332">App Store</a> &nbsp;·&nbsp;
    <a href="https://zhousodo.github.io/">zhousodo.github.io</a> &nbsp;·&nbsp;
    <a href="mailto:donaldkuke@gmail.com">donaldkuke@gmail.com</a>
  </sub>
</p>
