# 陳沛安｜工程筆記與專案索引

[回到個人首頁](https://github.com/peianchen/peianchen/blob/main/README.zh-TW.md) · [English](ENGINEERING_BACKGROUND.md) · [完整作品集](https://peianchen.github.io/peian-chen/#projects) · [聯絡](mailto:chen861019@gmail.com)

以下 22 個專案依研究問題分類。每個標題都連到技術頁，可以查看架構、成果圖、驗證條件與限制。

**研究主軸** · 穿戴裝置要在手機不在身邊時保留紀錄，旋轉平台上的相機則要在寫卡時間不固定時維持取像節奏。兩類系統都得分開記錄裝置執行、資料保存和接收端確認的時間。

## 穿戴式感測與資料

**[ThermoPatch-nRF54L15](https://peianchen.github.io/peian-chen/projects/thermopatch-nrf54l15/)** · R2 主板檢查紅外線讀值，循環保存 1,440 筆有效樣本。R35 機構圖呈現感測器定位與兩道密封。

**[ThermoPatch V2](https://peianchen.github.io/peian-chen/projects/thermopatch-v2/)** · 本機中斷上傳測試中，100 筆資料有 20 筆保留確認狀態，80 筆等待續傳。貼片取回與上傳各有獨立進度。

**[ThermoPatch](https://peianchen.github.io/peian-chen/projects/thermopatch/)** · 初代 Android App 把 BLE 溫度與電量通知對應到六個部位。電量更新不會把舊溫度當成新樣本。

**[PressiBLE](https://peianchen.github.io/peian-chen/projects/pressible/)** · 貼片以基線正規化訊號後傳送相對等級。手機不能只靠等級還原原始訊號或推算絕對壓力。

**[Biosignal Study Dashboard](https://peianchen.github.io/peian-chen/projects/biosignal-dashboard/)** · 儀表板分開計算區間摘要與繪圖取點。圖表減少點數後，原始紀錄的缺口仍應看得出來。

**[Galaxy Watch Sensor Monitor](https://peianchen.github.io/peian-chen/projects/galaxy-watch/)** · Wear OS 單次量測區分正常回呼、空結果與逾時，分別顯示手腕皮膚與環境讀值。


## 太空實驗系統

**[SpaceCellCam](https://peianchen.github.io/peian-chen/projects/spacecellcam/)** · ESP32-S3 依序安排補光、取像與存檔。記憶體足以保存 JPEG 副本時，OV5640 可在寫卡前先進入待機。

**[Space Microfluidic Payload](https://peianchen.github.io/peian-chen/projects/space-payload/)** · 地面原型把四個微閥固定在共用歧管。讀回命令只能確認控制器狀態，不能證明閥芯確實動作。

**[Dual-Axis Gravity Controller](https://peianchen.github.io/peian-chen/projects/gravity-controller/)** · 利用角度回授、前饋及 PID 控制各方向的停留時間。對稱停留與火星模式有各自的韌體版本。

**[RPM Orientation Lab](https://peianchen.github.io/peian-chen/projects/rpm-orientation/)** · 定速模擬的方向向量大多抵銷，極區密度卻達全球平均的 7.32 倍。平均向量小，並不代表方向分布均勻。

**[Space BMC Core / SEMC](https://peianchen.github.io/peian-chen/projects/space-bmc/)** · 心跳可先清除逾時，但主機未必已恢復。整合原型的 4,906 項 RTL 檢查已包含獨立監測器的 15 項。


## 研究儀器、流體與影像

**[ECsnap](https://peianchen.github.io/peian-chen/projects/ecsnap/)** · 手持式計時安培儀顯示第 51 筆電流，並把序列存至 microSD。換算濃度仍需獨立校正。

**[Smart Stop-Flow](https://peianchen.github.io/peian-chen/projects/stop-flow/)** · 雙幫浦、三閥控制搭配影片判讀。影格時間能界定可能的停流區間，無法直接量得液路死時間。

**[Passive PVA Sponge Pump](https://peianchen.github.io/peian-chen/projects/pva-pump/)** · 進樣後由出口海綿提供被動吸液作用。原型影像可對照有、無海綿時的液柱前緣位置。

**[Biological Image Analysis](https://peianchen.github.io/peian-chen/projects/bioimage-analysis/)** · 先配準再合併遮罩，可減少畫面整體位移造成的細線漏判。合成平移測例用來單獨檢查這項影響。

**[GaN Microchannel Cooling](https://peianchen.github.io/peian-chen/projects/microchannel-cooling/)** · 384 個 EPC2206 等溫模擬點中，有 78 個可反解出多個溫度。兩套電壓預測相符，不等於已驗證散熱效能。


## 數位晶片與 FPGA

**[SKY130 Counter](https://peianchen.github.io/peian-chen/projects/sky130-counter/)** · 4 位元計數器在三個階段各通過 42 項功能檢查。九組時序條件的最小 setup、hold 餘裕分別為 +13.5726 ns、+0.1210 ns。

**[NYCU-AFPGA](https://peianchen.github.io/peian-chen/projects/afpga/)** · 八組 DE1-SoC 實驗從邏輯與記憶體延伸至 HPS 控制。Lab 8 的 LED 表示位置，七段顯示器顯示往返次數的十六進位末位。


## 軟體與演算法

**[Taipei Bus Live](https://peianchen.github.io/peian-chen/projects/taipei-bus/)** · 沿線定位以方位和前次進度分辨重疊路段。站牌的官方到站預估與地圖車點的動畫是不同資料。 [開啟即時地圖](https://taipei-bus-live.onrender.com/)

**[Open LDAC Windows](https://peianchen.github.io/peian-chen/projects/open-ldac/)** · 一次 30 秒試驗送出 5,626 包，兩次較長來源的試驗皆排程逾時。傳送端紀錄無法判定接收品質。

**[Deep Learning in Medical Image Analysis](https://peianchen.github.io/peian-chen/projects/medical-imaging/)** · 五份作業涵蓋分類、分割與偵測。其中一組 MRI 驗證集只有 16 人，判對人數相差一人，正確率便差 6.25 個百分點。

**[Data Structures & Graph Algorithms](https://peianchen.github.io/peian-chen/projects/data-structures/)** · 九份 C 語言作業中，有一張圖的最短路徑樹剛好也是最小生成樹；另一個例子則說明兩種目標何時得到不同結果。

## 技術與實作環境

- **裝置與機構：** KiCad 電路與 PCB、SolidWorks 機構配合、電源管理、紅外線感測、角度回授和硬體除錯。
- **韌體：** Nordic nRF、ESP32、Raspberry Pi、Zephyr、nRF Connect SDK、PlatformIO、C/C++、BLE/GATT、I²C、SPI 和 UART。
- **應用與資料：** Kotlin、Jetpack Compose、Wear OS、Room、WorkManager、Firebase、Flask、Node.js 和 MapLibre。
- **影像與建模：** Python、OpenCV、PyTorch、LTspice；分別檢查模型輸出、軟體測例與實驗量測。
- **數位設計：** Verilog、Quartus、Platform Designer、Questa、LibreLane、KLayout 和 OpenSTA。

## 研究經歷

- **2025** · 於 Texas A&M University 研究交流，並在北海道大學 RIES-CEFMS Joint Symposium 發表海報。
- **2024** · CES 臺灣科技新創館參展、DMS-CEFMS Joint Symposium 口頭發表及 ICSS 海報展示。
- **2023** · 未來科技獎、FITI 創新創業激勵計畫入圍。
- **2021** · 生醫創意構想競賽佳作。

## 教育背景

- **2022 年至今** · 國立陽明交通大學電機工程博士班，預計 2027 年 6 月畢業。
- **2020–2022** · 國立陽明交通大學生醫工程碩士。

[研究與工程經歷](https://peianchen.github.io/peian-chen/#research) · [電子郵件](mailto:chen861019@gmail.com)
