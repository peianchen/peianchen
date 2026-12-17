# Pei An Chen | Engineering notes and project index

[Back to profile](../README.md) · [繁體中文](ENGINEERING_BACKGROUND.zh-TW.md) · [Full portfolio](https://peianchen.github.io/peian-chen/en/#projects) · [Contact](mailto:chen861019@gmail.com)

These 22 projects are grouped by engineering question. Each title opens a case study with the architecture, figures, verification conditions and limitations.

**Research focus** · A wearable must keep recording when the phone is out of range. A camera on a rotating platform must maintain its cadence despite variable SD write times. In both systems I track when the device acted, when data was saved and when the receiver acknowledged it.

## Wearables and data

**[ThermoPatch-nRF54L15](https://peianchen.github.io/peian-chen/en/projects/thermopatch-nrf54l15/)** · The R2 board checks infrared readings and stores 1,440 valid samples. The R35 CAD views show sensor alignment and two seals.

**[ThermoPatch V2](https://peianchen.github.io/peian-chen/en/projects/thermopatch-v2/)** · In a local interrupted-upload test, 20 of 100 records stayed acknowledged and 80 remained queued. Device retrieval and upload progress are tracked separately.

**[ThermoPatch](https://peianchen.github.io/peian-chen/en/projects/thermopatch/)** · The original Android app maps BLE temperature and battery notifications to six body sites. A battery update does not make an older reading fresh.

**[PressiBLE](https://peianchen.github.io/peian-chen/en/projects/pressible/)** · The patch normalizes the signal against its baseline and transmits a grade. The phone cannot reconstruct raw pressure from that grade alone.

**[Biosignal Study Dashboard](https://peianchen.github.io/peian-chen/en/projects/biosignal-dashboard/)** · The dashboard computes interval summaries before reducing the plotted points. A gap in the recording must remain visible after downsampling.

**[Galaxy Watch Sensor Monitor](https://peianchen.github.io/peian-chen/en/projects/galaxy-watch/)** · A single Wear OS request distinguishes a valid callback, an empty result and a timeout. Wrist skin and ambient readings stay separate.


## Space research systems

**[SpaceCellCam](https://peianchen.github.io/peian-chen/en/projects/spacecellcam/)** · An ESP32-S3 sequences lighting, image capture and storage. If the JPEG fits in a separate buffer, the OV5640 can enter standby before the SD write.

**[Space Microfluidic Payload](https://peianchen.github.io/peian-chen/en/projects/space-payload/)** · The ground prototype connects four valves to a common manifold. Reading back a command verifies controller state, not physical valve travel.

**[Dual-Axis Gravity Controller](https://peianchen.github.io/peian-chen/en/projects/gravity-controller/)** · Angle feedback and feedforward plus PID control set the dwell time in each orientation. Separate builds implement symmetric and Mars schedules.

**[RPM Orientation Lab](https://peianchen.github.io/peian-chen/en/projects/rpm-orientation/)** · In the constant-speed simulation, opposing directions largely cancelled, yet polar density reached 7.32 times the spherical mean. A small mean vector does not imply uniform coverage.

**[Space BMC Core / SEMC](https://peianchen.github.io/peian-chen/en/projects/space-bmc/)** · A heartbeat can clear a timeout before the host is healthy. The integrated prototype’s 4,906 RTL checks include the standalone monitor’s 15 checks.


## Instruments, fluids and imaging

**[ECsnap](https://peianchen.github.io/peian-chen/en/projects/ecsnap/)** · The handheld chronoamperometer displays sample 51 and saves the current trace to microSD. Concentration estimates require a separate calibration.

**[Smart Stop-Flow](https://peianchen.github.io/peian-chen/en/projects/stop-flow/)** · Two pumps and three valves are coordinated with image review. Frame timestamps bound a candidate stop interval rather than measuring hydraulic dead time directly.

**[Passive PVA Sponge Pump](https://peianchen.github.io/peian-chen/en/projects/pva-pump/)** · The outlet sponge provides passive transport after loading. Archived images compare liquid-front positions with and without the sponge.

**[Biological Image Analysis](https://peianchen.github.io/peian-chen/en/projects/bioimage-analysis/)** · Registering frames before combining masks helps preserve thin structures when the entire field shifts. A synthetic translation test isolates that effect.

**[GaN Microchannel Cooling](https://peianchen.github.io/peian-chen/en/projects/microchannel-cooling/)** · Of 384 isothermal EPC2206 model points, 78 admitted more than one temperature. Agreement between voltage predictions is not proof of cooling performance.


## Digital IC and FPGA design

**[SKY130 Counter](https://peianchen.github.io/peian-chen/en/projects/sky130-counter/)** · A 4-bit counter passed 42 functional checks at each of three stages. Across nine timing corners the minimum setup and hold slacks were +13.5726 ns and +0.1210 ns.

**[NYCU-AFPGA](https://peianchen.github.io/peian-chen/en/projects/afpga/)** · Eight DE1-SoC labs progress from logic and memory to HPS control. In Lab 8 the LED marks position while the display shows the low hexadecimal digit of a round-trip count.


## Software and algorithms

**[Taipei Bus Live](https://peianchen.github.io/peian-chen/en/projects/taipei-bus/)** · Route matching uses heading and previous progress to resolve overlapping roads. The official stop estimate is independent of the animated marker. [Open the live map](https://taipei-bus-live.onrender.com/)

**[Open LDAC Windows](https://peianchen.github.io/peian-chen/en/projects/open-ldac/)** · One 30-second trial sent 5,626 packets. Two attempts with a longer source timed out. The sender log does not measure receiver quality.

**[Deep Learning in Medical Image Analysis](https://peianchen.github.io/peian-chen/en/projects/medical-imaging/)** · Five assignments cover classification, masks and boxes. With 16 people in one MRI validation set, a single prediction changes accuracy by 6.25 percentage points.

**[Data Structures & Graph Algorithms](https://peianchen.github.io/peian-chen/en/projects/data-structures/)** · Nine C assignments include a graph where the shortest-path tree is also a minimum spanning tree. A separate example shows when those objectives diverge.

## Tools in context

- **Boards and mechanics:** KiCad circuits and PCB layout, SolidWorks fit checks, power management, infrared sensing, angle feedback and bench diagnostics.
- **Firmware:** Nordic nRF, ESP32, Raspberry Pi, Zephyr, nRF Connect SDK, PlatformIO, C/C++, BLE/GATT, I²C, SPI and UART.
- **Applications and data:** Kotlin, Jetpack Compose, Wear OS, Room, WorkManager, Firebase, Flask, Node.js and MapLibre.
- **Imaging and modelling:** Python, OpenCV, PyTorch and LTspice. Model predictions, software tests and experimental measurements are evaluated separately.
- **Digital design:** Verilog, Quartus, Platform Designer, Questa, LibreLane, KLayout and OpenSTA.

## Research experience

- **2025** · Research exchange at Texas A&M University and a poster at the RIES-CEFMS Joint Symposium, Hokkaido University.
- **2024** · CES Taiwan Tech Pavilion exhibition, DMS-CEFMS Joint Symposium talk and ICSS poster.
- **2023** · Future Tech Award and selected for the FITI Innovation & Entrepreneurship Program.
- **2021** · Honorable mention in a biomedical innovation competition.

## Education

- **2022–present** · Ph.D. student in Electrical Engineering, NYCU. Expected graduation: June 2027.
- **2020–2022** · Master's degree in Biomedical Engineering, NYCU.

[Research and engineering experience](https://peianchen.github.io/peian-chen/en/#research) · [Email](mailto:chen861019@gmail.com)
