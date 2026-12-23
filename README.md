# DTMB DTV Player for Android / Android TV

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B%20(API%2024)-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/joelammmmm)

A commercial-grade **DTMB Digital Terrestrial TV Player** for **Android & Android TV**, supporting USB OTG DTMB tuners, **Hong Kong OFCA HKCA 1108** & **Mainland China GB/T 26686 / AVS+ / AVS2 / DRA** broadcasts, **MHEG-5 Interactive TV**, **DVB Subtitles**, **7-day EPG**, **PVR / NAS (SMB) Recording**, **LAN HTTP-TS / `.m3u` / UDP Streaming**, and **RF Engineering Diagnostics**.

> **Open-Source Roadmap / 開源進度**：
> - **MHEG-5 Core Engine (Pure C99 + DSM-CC Carousel + Android NDK)** is already open-sourced at: [joelammm/open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine)
> - **Full DTMB DTV Android / Android TV source code** will be published in this repository progressively.
> - **Dedicated Android TV Edition** coming soon!（**DTMB TV Android TV 版稍後推出**）

---

## 繁體中文簡介

本專案為專為 **Android 手機／平板及 Android TV 機頂盒** 打造的 **DTMB 數碼地面電視播放器**（免 Root，插上 USB OTG DTMB 電視棒即插即睇）：

- **雙標準全支援**：香港 **OFCA HKCA 1108**（Big5-HKSCS / LCN / 繁體字幕）＋ 中國內地 **GB/T 26686-2017 & GB/T 26683-2017**（AVS+ / AVS2 / DRA 解碼），並支援**大灣區跨境混合模式**。
- **完整 MHEG-5 互動電視**：支援香港 TVB 82 TVBar、83 股票報價查詢與紅／綠／黃／藍互動鍵（開源引擎見 [open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine)）。
- **專業錄影與回放（PVR）**：立即錄製、EPG 預約錄影、定時排程衝突仲裁、**SMB / NAS 網路硬碟直錄**，並支援**免插棒重播本機／外部 `.ts` 檔案（含 MHEG-5 互動重播）**。
- **區域網串流分發**：Zero-CPU HTTP-TS / `playlist.m3u` 匯出與低延遲 UDP 推流。
- **專業射頻工程診斷（RF Diagnostics）**：即時星座圖（Constellation）與 CIR、DTMB PHY 參數解析、SNR/MER/BER 歷史曲線與手動頻譜掃描（配右上角 16:9 實時 PiP 畫面）。
- **100% 電視遙控方向鍵操作**：支援標準 Android TV 遙控及極簡四向遙控。

---

## Download Latest APK (`v3.0.0.0`)

- **Minimum Android Version**: Android 7.0 (API 24) — supports `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`
- **GitHub Releases（推薦直連下載）**: [Download Latest Release APK](https://github.com/joelammm/DTMB-DTV-AndroidTV/releases/latest)
- **Google Drive**: [Download DTV-3.0.0.0-20261223-1250.apk (Google Drive)](https://drive.google.com/file/d/1dSwLpEpB_pXF-3wGqat2OEOcI0Z9ho3H/view?usp=sharing)
- **Baidu Netdisk（百度網盤）**: [下載 DTV-3.0.0.0-20261223-1250.apk（百度網盤）](https://pan.baidu.com/s/1HCaoo9GCIOsBCyycVrqIHQ?pwd=94mt) — 提取碼 / Extraction Code: `94mt`

---

## Supported USB DTMB Tuners / 支援的 USB DTMB 電視棒

| USB Tuner / Hardware | USB VID : PID | Chipset / Architecture | Notes |
| :--- | :---: | :--- | :--- |
| **Cypress EZ-USB FX2LP / CVB DTMB Stick** | `0x04B4 : 0x1004` | Cypress FX2LP + DTMB Demod | Plug-and-play USB OTG (auto wake/sleep power management) |
| **Availink AVL6381 DTMB Stick** (e.g. Runqida) | `0x048D : 0x9306` | ITE IT9303 Bridge + AVL6381 Demod + MxL603 Tuner | Full DTMB PHY / RF diagnostics & Constellation support |
| **Offline `.ts` Replay Mode** | *No tuner required* | Local / External `.ts` file | Supports MHEG-5 DSM-CC carousel replay without a USB stick |

---

## Related Open-Source Repositories

- **Open MHEG-5 Engine (Pure C99 + DSM-CC Carousel + Android NDK)**: [https://github.com/joelammm/open-mheg5-engine](https://github.com/joelammm/open-mheg5-engine)

---

## Support the Author / 贊助作者

If this project helps you enjoy digital terrestrial TV on Android / Android TV, consider supporting ongoing development:

- **Ko-fi**: [https://ko-fi.com/joelammmmm](https://ko-fi.com/joelammmmm)

---

## License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.
