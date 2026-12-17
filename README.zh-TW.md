# 陳沛安 | Pei An Chen

**嵌入式生醫感測 · 研究儀器 · FPGA 數位系統**

[個人網站](https://peianchen.github.io/peian-chen/) · [English](README.md) · [Email](mailto:chen861019@gmail.com)

我目前就讀國立陽明交通大學電機工程博士班，預計 2027 年 6 月畢業。我的研究聚焦於**穿戴式感測裝置**與**太空實驗用的地面設備**。

我為感測貼片開發韌體與 Android 應用程式，讓研究人員能同時查看多個部位的溫度。在雙軸旋轉平台上，我用韌體協調相機補光、取像與存檔。專案文件分別說明軟體測試、模擬與實體量測的結果。

## 研究與工程方向

- **感測與連網裝置：** Nordic nRF、Zephyr、BLE/GATT、Android/Compose、Wear OS 與裝置到雲端的資料流程。
- **實驗儀器：** 電化學擷取、幫浦與閥序列控制、生物影像及回授運動控制。
- **數位系統：** Verilog、狀態機、記憶體介面、HPS/FPGA 整合與自動檢查驗證。

[研究平台與發表](https://peianchen.github.io/peian-chen/#research) · [工程筆記與 22 個專案索引](docs/ENGINEERING_BACKGROUND.zh-TW.md)

## 代表作品

| 專案 | 設計重點 | 深入閱讀 |
| --- | --- | --- |
| **ThermoPatch** | Android App 分開處理六個部位的 BLE 溫度與電量通知，避免電量更新時把舊溫度誤當成新讀值。 | [專案介紹](https://peianchen.github.io/peian-chen/projects/thermopatch/) · [Android 程式](https://github.com/peianchen/ThermoPatch) |
| **SpaceCellCam** | 若記憶體足夠，ESP32-S3 會先複製 JPEG 影像，讓相機在寫入 SD 卡前就能進入待機。 | [專案介紹](https://peianchen.github.io/peian-chen/projects/spacecellcam/) · [韌體](https://github.com/peianchen/SpaceCellCam) |
| **Space BMC Core** | 用 Verilog 模擬心跳中斷與恢復，確認逾時旗標何時觸發、何時清除。旗標清除不代表主機已恢復服務。 | [專案介紹](https://peianchen.github.io/peian-chen/projects/space-bmc/) · [RTL 與 testbench](https://github.com/peianchen/Space-BMC-Core-SEMC) |

## 其他公開專案

| 專案 | 內容 |
| --- | --- |
| [台北公車 Live](https://github.com/peianchen/taipei-bus-live) (beta) | 地圖依路線與車輛回報推估位置，站牌倒數則採用官方到站預估。 |
| [nRF54L15 × MLX90614](https://github.com/peianchen/nRF54L15_MLX90614) | Zephyr/NCS 紅外線溫度擷取與 BLE 韌體 |
| [Galaxy Watch Sensor Monitor](https://github.com/peianchen/GalaxyWatchSensorMonitor) | Wear OS 單次皮膚溫度量測 |

## 研究所課程實作

| 主題 | 內容 |
| --- | --- |
| [NYCU-AFPGA](https://github.com/peianchen/NYCU-AFPGA-Labs) | 八組 Verilog／DE1-SoC 實驗，附原始碼、方法、歷史結果圖與分析 |
| [醫學影像深度學習](https://github.com/peianchen/NYCU-Deep-Learning-Medical-Image-Analysis) | 五份分類、分割與偵測作業，提供程式與彙整結果 |
| [資料結構與圖論演算法](https://github.com/peianchen/NYCU-Data-Structures-Graph-Algorithms) | 九份 C 作業，包含實作、複雜度分析與結果 |

## 教育背景

- **2022–至今：** 陽明交通大學電機工程博士班，預計 2027 年 6 月畢業。
- **2020–2022：** 陽明交通大學生醫工程碩士。

程式未公開的研究項目，可在[網站專案區](https://peianchen.github.io/peian-chen/#projects)閱讀用途與系統說明；公開程式則提供可直接閱讀的 repository 連結。
