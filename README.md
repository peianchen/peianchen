# Pei An Chen | 陳沛安

**Embedded biomedical sensing · Research instrumentation · FPGA systems**

[Portfolio](https://peianchen.github.io/peian-chen/en/) · [繁體中文](README.zh-TW.md) · [Email](mailto:chen861019@gmail.com)

I am a Ph.D. student in Electrical Engineering at National Yang Ming Chiao Tung University in Taiwan, expecting to graduate in June 2027. I develop **wearable sensors** and **ground equipment for space experiments**.

I write firmware for sensor patches and build Android tools that let researchers monitor temperatures at several body sites at once. On a dual-axis rotating platform, my camera firmware coordinates lighting, image capture and storage. I document software tests, simulations and physical measurements separately.

## Research and Engineering

- **Sensing and connected devices:** Nordic nRF, Zephyr, BLE/GATT, Android/Compose, Wear OS and device-to-cloud data flows.
- **Experimental instruments:** electrochemical acquisition, pump/valve sequencing, biological imaging and feedback motion control.
- **Digital design:** Verilog, state machines, memory interfaces, HPS/FPGA integration and self-checking verification.

[Research platforms and publications](https://peianchen.github.io/peian-chen/en/#research) · [Detailed background and technical practice](docs/ENGINEERING_BACKGROUND.md)

## Selected Systems

| Project | Design decisions | Explore |
| --- | --- | --- |
| **ThermoPatch** | The Android app handles BLE temperature and battery updates separately for six body sites, so a battery update does not mark an old reading as new. | [Case study](https://peianchen.github.io/peian-chen/en/projects/thermopatch/) · [Android source](https://github.com/peianchen/ThermoPatch) |
| **SpaceCellCam** | When memory permits, the ESP32-S3 copies the JPEG to a separate buffer so the camera can enter standby before the SD card write. | [Case study](https://peianchen.github.io/peian-chen/en/projects/spacecellcam/) · [Firmware](https://github.com/peianchen/SpaceCellCam) |
| **Space BMC Core** | I simulate missed and returning heartbeats in Verilog to check when the timeout flag sets and clears. A cleared flag alone does not establish that the host has recovered. | [Case study](https://peianchen.github.io/peian-chen/en/projects/space-bmc/) · [RTL and testbench](https://github.com/peianchen/Space-BMC-Core-SEMC) |

## More Public Projects

| Project | Scope |
| --- | --- |
| [Taipei Bus Live](https://github.com/peianchen/taipei-bus-live) (beta) | The map estimates bus positions from route data and vehicle reports. Stop countdowns use official arrival estimates. |
| [nRF54L15 × MLX90614](https://github.com/peianchen/nRF54L15_MLX90614) | Zephyr/NCS infrared-temperature acquisition and BLE firmware |
| [Galaxy Watch Sensor Monitor](https://github.com/peianchen/GalaxyWatchSensorMonitor) | On-demand skin-temperature acquisition on Wear OS |

## Graduate Coursework

| Collection | Contents |
| --- | --- |
| [NYCU-AFPGA](https://github.com/peianchen/NYCU-AFPGA-Labs) | Eight Verilog/DE1-SoC labs with source, methods, archived result images and analysis |
| [Deep Learning in Medical Image Analysis](https://github.com/peianchen/NYCU-Deep-Learning-Medical-Image-Analysis) | Five assignments covering classification, segmentation and detection; code and aggregate results |
| [Data Structures & Graph Algorithms](https://github.com/peianchen/NYCU-Data-Structures-Graph-Algorithms) | Nine C assignments with implementation, complexity analysis and results |

## Education

- **2022–present:** Electrical Engineering Ph.D. student, NYCU; expected June 2027.
- **2020–2022:** Master's degree in Biomedical Engineering, NYCU.

Research descriptions for projects with private code are available on the [website](https://peianchen.github.io/peian-chen/en/#projects). Public source links identify the repositories that can be explored directly.
