[![陳沛安 Pei An Chen｜穿戴式感測與太空實驗系統](assets/peian-lab.png)](https://peianchen.github.io/peian-chen/)

[English](https://github.com/peianchen/peianchen/blob/main/README.md) · **繁體中文**　/　[個人網站](https://peianchen.github.io/peian-chen/) · [全部 22 個專案](https://github.com/peianchen/peianchen/blob/main/docs/ENGINEERING_BACKGROUND.zh-TW.md) · [電子郵件](mailto:chen861019@gmail.com)

我是**陳沛安（Pei An Chen）**，目前就讀國立陽明交通大學電機工程博士班。我開發穿戴式感測裝置與太空實驗的地面設備，從電路板、韌體做到 Android App 和資料分析工具。

溫度曲線少了一段，或是相機少了一張照片，第一個問題往往相同：**裝置當時沒量到，還是資料沒送到？** 我會比對樣本序號、事件時間與硬體測試紀錄，找出問題發生在哪一步。

## 代表作品

<p align="center">
  <a href="https://peianchen.github.io/peian-chen/projects/thermopatch-nrf54l15/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/thermopatch-r35-exploded-zh-TW.png" alt="ThermoPatch R35 外殼分解圖與 R2 主板" width="29%"></a>
  <a href="https://peianchen.github.io/peian-chen/projects/spacecellcam/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/spacecellcam-archived-integration.jpg" alt="SpaceCellCam 相機固定在雙軸平台上" width="37%"></a>
  <a href="https://peianchen.github.io/peian-chen/projects/sky130-counter/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/sky130-routing.png" alt="SKY130 計數器的佈線版圖" width="28%"></a>
</p>

**[ThermoPatch](https://peianchen.github.io/peian-chen/projects/thermopatch-nrf54l15/) · 穿戴式感測**<br>
手機離線時，自製 R2 主板可保留最近 1,440 筆有效溫度樣本。一次測試中，手機畫面有 29 筆，板端卻有 31 筆。比對序號後發現，最後兩筆是在手機截圖之後才產生的。[R35 外殼](https://peianchen.github.io/peian-chen/projects/thermopatch-nrf54l15/#evidence) · [Android 斷線續傳](https://peianchen.github.io/peian-chen/projects/thermopatch-v2/) · [PressiBLE 汗壓貼片](https://peianchen.github.io/peian-chen/projects/pressible/)

**[SpaceCellCam](https://peianchen.github.io/peian-chen/projects/spacecellcam/) · 太空實驗系統**<br>
雙軸平台上的相機若只看存檔時間，寫卡延遲很容易被誤認為拍攝延遲。我把拍攝起點和存檔完成時間分開記錄，並在記憶體足夠時先複製影像，讓相機提早待機。[雙軸控制](https://peianchen.github.io/peian-chen/projects/gravity-controller/) · [姿態模擬](https://peianchen.github.io/peian-chen/projects/rpm-orientation/) · [微流體載荷](https://peianchen.github.io/peian-chen/projects/space-payload/)

**[SKY130](https://peianchen.github.io/peian-chen/projects/sky130-counter/) · 數位晶片與 FPGA**<br>
在九組佈線後時序條件下，setup 餘裕最小的路徑通往輸出腳，hold 餘裕最小的則是暫存器回授。另一個專案 [Space BMC](https://peianchen.github.io/peian-chen/projects/space-bmc/) 則用 RTL 模擬分辨「逾時旗標已清除」和「主機已恢復服務」。

## 互動作品

**[開啟台北公車 Live](https://taipei-bus-live.onrender.com/)** · [地圖如何運作](https://peianchen.github.io/peian-chen/projects/taipei-bus/)<br>
先選公車，再選站牌。車點依路線與最近回報推估位置，倒數時間則來自另一份官方站牌到站資料。

## 工程實作

- **硬體與韌體：** 用 KiCad、SolidWorks 設計電路與機構，在 Nordic nRF、ESP32 上以 Zephyr、C/C++ 和 BLE 整合裝置。
- **資料與應用：** 用 Kotlin、Jetpack Compose、Room、Python 和 Firebase 處理取樣、離線儲存與歷史查詢。
- **設計驗證：** 用 Verilog、Questa、Quartus、KLayout 與 OpenSTA 核對功能、電路連接和時序。

**研究所課程：** [8 組 FPGA 實驗](https://peianchen.github.io/peian-chen/projects/afpga/) · [5 份醫學影像作業](https://peianchen.github.io/peian-chen/projects/medical-imaging/) · [9 份資料結構與圖論作業](https://peianchen.github.io/peian-chen/projects/data-structures/)

[技術筆記與專案索引](https://github.com/peianchen/peianchen/blob/main/docs/ENGINEERING_BACKGROUND.zh-TW.md) · [研究經歷](https://peianchen.github.io/peian-chen/#research)

## 教育背景

**國立陽明交通大學** · 電機工程博士班（2022 年至今，預計 2027 年 6 月畢業） · 生醫工程碩士（2020–2022）
