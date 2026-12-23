# DTMB DTV Player for Android / Android TV

[![Release](https://img.shields.io/badge/Version-v3.0.0.2-0A84FF)](https://github.com/joelammm/DTMB-DTV-AndroidTV/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/joelammmmm)

A commercial-grade **DTMB Digital Terrestrial TV Player** for **Android & Android TV**, supporting USB OTG DTMB tuners, **Hong Kong OFCA HKCA 1108** & **Mainland China GB/T 26686 / AVS+ / AVS2 / DRA** broadcasts, **MHEG-5 Interactive TV**, **DVB Subtitles**, **7-day EPG**, **PVR / NAS (SMB) Recording**, **LAN HTTP-TS / `.m3u` / UDP Streaming**, and **RF Engineering Diagnostics**.

> **Open-Source Roadmap / 開源進度**：
> - **MHEG-5 Core Engine (Pure C99 + DSM-CC Carousel + Android NDK)** is open-sourced at: [joelammm/open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine)
> - **Full DTMB DTV Android / Android TV source code** will be published in this repository progressively.
> - **Dedicated Android TV Edition** coming soon!（**DTMB TV Android TV 版稍後推出**）

---

## 繁體中文簡介

本專案為專為 **Android 手機／平板及 Android TV 機頂盒** 打造的 **DTMB 數碼地面電視播放器**（免 Root，插上 USB OTG DTMB 電視棒即插即睇）：

- **雙標準全支援**：香港 **OFCA HKCA 1108**（Big5-HKSCS / LCN / 繁體字幕）＋ 中國內地 **GB/T 26686-2017 & GB/T 26683-2017**（AVS+ / AVS2 / DRA 解碼），並支援**大灣區跨境混合模式**。
- **完整 MHEG-5 互動電視**：支援香港 TVB 82 TVBar、83 股票報價查詢與紅／綠／黃／藍互動鍵（開源引擎見 [open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine)）。
- **跨裝置畫質自適應**：自動偵測 OpenGL ES 版本 — 現代裝置（GLES 3.0+）啟用 `gpu-next + spline36` 高畫質縮放；舊款電視盒（**華為 EC6110-T / RK3318 / Mali-450 / GLES 2.0**）自動切換 `vo=gpu + bilinear` 輕量渲染，徹底解決有聲無畫。
- **專業錄影與回放（PVR）**：立即錄製、EPG 預約錄影、定時排程衝突仲裁、**SMB / NAS 網路硬碟直錄**，並支援**免插棒瀏覽本機／USB 目錄重播 `.ts` 檔案（含 MHEG-5 互動重播）**。
- **區域網串流分發**：Zero-CPU HTTP-TS / `playlist.m3u` 匯出與低延遲 UDP 推流。
- **專業射頻工程診斷（RF Diagnostics）**：即時星座圖（Constellation）與 CIR、DTMB PHY 參數解析、SNR/MER/BER 歷史曲線、手動頻譜掃描（配右上角 16:9 實時 PiP 畫面），以及**即時 USB / I2C 硬體探測診斷**。
- **100% 電視遙控方向鍵操作**：完整 5 步首次設定嚮導（語言 → 條款 → 地區 → 搜台 → 打賞），支援標準 Android TV 遙控及極簡四向遙控。

---

## Download Latest APK (`v3.0.0.2`)

- **Minimum Android Version**: Android 7.0 (API 24) — supports `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`
- **GitHub Releases（推薦直連下載最新版本）**: [Download Latest Release APK](https://github.com/joelammm/DTMB-DTV-AndroidTV/releases/latest)
- **Google Drive（v3.0.0.0 備用）**: [Download APK (Google Drive)](https://drive.google.com/file/d/1dSwLpEpB_pXF-3wGqat2OEOcI0Z9ho3H/view?usp=sharing)
- **Baidu Netdisk（百度網盤 v3.0.0.0 備用）**: [下載 APK（百度網盤）](https://pan.baidu.com/s/1HCaoo9GCIOsBCyycVrqIHQ?pwd=94mt) — 提取碼 / Extraction Code: `94mt`

---

## Supported USB DTMB Tuners / 支援的 USB DTMB 電視棒

| USB Tuner / Hardware | USB VID : PID | Chipset / Architecture | Notes |
| :--- | :---: | :--- | :--- |
| **Cypress EZ-USB FX2LP / CVB DTMB Stick** (Letv / Aiwa / CVB) | `0x04B4 : 0x1004` | Cypress FX2LP + DTMB Demod | Plug-and-play USB OTG (auto `0xAE` sleep / `0xAD` wake / `0xBE` self-recovery) |
| **Availink AVL6381 / AVL6381TB DTMB Stick** (Runqida / ITE) | `0x048D : 0x9306`<br>`0x048D : 0x9307`<br>`0x048D : 0x9305`<br>`0x048D : 0x9300` | ITE IT9300/IT9303/IT9305 Bridge + AVL6381/AVL6381TB + MxL603/MxL608 | Auto-probes I2C `0x14`/`0x15` & dual I2C bus (`bus1` gated + `bus0` direct) |
| **UDTV / Availink AVL68xx Stick** *(Testing / 測試中)* | `0x048D : 0xF036` | ITE IT930x Bridge + AVL6762/6782/6812/6862/6882 + MxL608 | Auto USB/I2C probe & live chip ID diagnostics in *Settings → Signal & Diagnostics* |
| **Offline `.ts` Replay Mode** | *No tuner required* | Local / External `.ts` file | Supports PAT/PMT auto-detected MHEG-5 DSM-CC carousel replay without a USB stick |

> **Note**: **AVL6221C** is a DVB-S/S2 satellite demodulator and does not support terrestrial DTMB.

---

## Changelog / 更新日誌

### `v3.0.0.2` (2026-12-23)
- Updated **About & Credits** across all 3 locales (Traditional Chinese, Simplified Chinese, English) with Open MHEG-5 Engine (MIT), Availink, and full open-source attributions.

### `v3.0.0.1` (2026-12-23)
- Added **`0x048D:0xF036` (UDTV)** and ITE `0x9300 / 0x9305 / 0x9307` USB PIDs, **AVL6381TB / AVL68xx** chip auto-detection (I2C `0x14`/`0x15`), and **MxL603/MxL608** dual-bus (`bus1` gated + `bus0` direct) probing.
- Fixed **Android 13/14 TV Box USB Host permission callback** (`RECEIVER_EXPORTED` + 30s permission poll fallback) for Amlogic S928X-J and other Android TV boxes.
- Fixed **Mali-450 / OpenGL ES 2.0 TV boxes** (Huawei EC6110-T, RK3318, etc.) "audio only / black screen" issue via automatic `vo=gpu + bilinear` fallback.
- Added **Live USB & I2C Hardware Probe Diagnostics** in *Settings → Signal & Diagnostics*.
- Added **Ko-fi** sponsorship option alongside WeChat Pay, and direct GitHub project links in *Settings → About*.

---

## Credits & Open-Source Attribution / 鳴謝

- **Open MHEG-5 Engine** ([joelammm/open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine), MIT) — Pure C99 MHEG-5 engine & DSM-CC Object Carousel
- **DTVKit** ([dtvkit.org](https://dtvkit.org)) — DSM-CC, MHEG-5, EIT, DVBSub & Teletext architecture reference
- **TSDuck** ([tsduck/tsduck](https://github.com/tsduck/tsduck), BSD-2-Clause) — Channel scan, NIT/PDSD (`0x5F`) & HK LCN (`0x83`/`0x88`) reference
- **Tvheadend** ([tvheadend/tvheadend](https://github.com/tvheadend/tvheadend), GPL-3.0) — LAN HTTP-TS / `.m3u` streaming & tuner arbitration reference
- **nxdong520/DtmbUSB & nxdong520/avl6381** — Cypress FX2LP & AVL6381/MxL603/IT9303 user-space protocol reference
- **Availink** ([availink/dvb-frontends-availink](https://github.com/availink/dvb-frontends-availink)) — AVL68xx family ID & I2C reference
- **mpv-android / FFmpeg 7.1.2 + `ffmpeg_cavs_dra`** — Core demuxing, decoding & GPU rendering engine
- **jCIFS-ng** (LGPL-2.1) — SMB2 / SMB3 NAS direct recording
- **Noto Sans HK** (SIL OFL 1.1) — MHEG-5 HK Profile Big5+HKSCS open-source Gothic font

---

## Support the Author / 贊助作者

If this project helps you enjoy digital terrestrial TV on Android / Android TV, consider supporting ongoing development:

- **Ko-fi**: [https://ko-fi.com/joelammmmm](https://ko-fi.com/joelammmmm)

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
