[![Pei An Chen | Wearable sensing and space systems](assets/peian-lab.png)](https://peianchen.github.io/peian-chen/en/)

**English** · [繁體中文](https://github.com/peianchen/peianchen/blob/main/README.zh-TW.md)　/　[Portfolio](https://peianchen.github.io/peian-chen/en/) · [All 22 projects](https://github.com/peianchen/peianchen/blob/main/docs/ENGINEERING_BACKGROUND.md) · [Email](mailto:chen861019@gmail.com)

I'm **Pei An Chen (陳沛安)**, a Ph.D. student in Electrical Engineering at National Yang Ming Chiao Tung University (NYCU), Taiwan. I build wearable sensors and ground equipment for space experiments, from the board and firmware to the Android app and analysis tools.

A gap in a temperature trace and a missing camera frame raise the same question: **did the device miss the measurement, or did the data stop moving?** I use sequence numbers, timestamps and hardware tests to tell those cases apart.

## Selected work

<p align="center">
  <a href="https://peianchen.github.io/peian-chen/en/projects/thermopatch-nrf54l15/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/thermopatch-r35-exploded-en.png" alt="ThermoPatch R35 exploded CAD view with the R2 board" width="29%"></a>
  <a href="https://peianchen.github.io/peian-chen/en/projects/spacecellcam/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/spacecellcam-archived-integration.jpg" alt="SpaceCellCam camera mounted on the dual-axis platform" width="37%"></a>
  <a href="https://peianchen.github.io/peian-chen/en/projects/sky130-counter/#evidence"><img src="https://peianchen.github.io/peian-chen/img/evidence/sky130-routing.png" alt="Metal routing on the SKY130 counter layout" width="28%"></a>
</p>

**[ThermoPatch](https://peianchen.github.io/peian-chen/en/projects/thermopatch-nrf54l15/) · Wearable sensing**<br>
The custom R2 board logs up to 1,440 temperature samples while the phone is away. In one bench check, the phone showed 29 records and the board held 31. The last two arrived after the phone snapshot. [R35 enclosure](https://peianchen.github.io/peian-chen/en/projects/thermopatch-nrf54l15/#evidence) · [Android sync](https://peianchen.github.io/peian-chen/en/projects/thermopatch-v2/) · [PressiBLE sweat pressure](https://peianchen.github.io/peian-chen/en/projects/pressible/)

**[SpaceCellCam](https://peianchen.github.io/peian-chen/en/projects/spacecellcam/) · Space research**<br>
On a rotating platform, a slow SD write can look like a late exposure. I track capture attempts separately from file completion and use a frame copy to let the camera enter standby sooner. [Dual-axis control](https://peianchen.github.io/peian-chen/en/projects/gravity-controller/) · [Orientation simulation](https://peianchen.github.io/peian-chen/en/projects/rpm-orientation/) · [Microfluidic payload](https://peianchen.github.io/peian-chen/en/projects/space-payload/)

**[SKY130](https://peianchen.github.io/peian-chen/en/projects/sky130-counter/) · Digital IC and FPGA design**<br>
Across nine post-route timing corners, the tightest setup path ended at an output, while hold was limited by register feedback. In [Space BMC](https://peianchen.github.io/peian-chen/en/projects/space-bmc/), I use RTL simulation to distinguish a cleared timeout from a recovered host.

## Interactive work

**[Open Taipei Bus Live](https://taipei-bus-live.onrender.com/)** · [How the map works](https://peianchen.github.io/peian-chen/en/projects/taipei-bus/)<br>
Select a bus, then a stop. The marker follows an estimated route position; the countdown comes from a separate official stop feed.

## Engineering practice

- **Devices:** KiCad, SolidWorks, Nordic nRF, ESP32, Zephyr, C/C++ and BLE.
- **Data:** Kotlin, Jetpack Compose, Room, Python and Firebase for acquisition, offline storage and review.
- **Verification:** Verilog, Questa, Quartus, KLayout and OpenSTA for simulation, connectivity and timing.

**Graduate coursework:** [8 FPGA labs](https://peianchen.github.io/peian-chen/en/projects/afpga/) · [5 medical imaging assignments](https://peianchen.github.io/peian-chen/en/projects/medical-imaging/) · [9 data structures and graph assignments](https://peianchen.github.io/peian-chen/en/projects/data-structures/)

[Engineering notes and project index](https://github.com/peianchen/peianchen/blob/main/docs/ENGINEERING_BACKGROUND.md) · [Research background](https://peianchen.github.io/peian-chen/en/#research)

## Education

**NYCU** · Ph.D. student, Electrical Engineering (2022–present, expected June 2027) · Master's degree, Biomedical Engineering (2020–2022)
