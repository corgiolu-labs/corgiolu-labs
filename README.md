# Alessandro Corgiolu

## Robotics Systems Integration Engineer

**Embedded real-time control · Teleoperation · Multimodal sensing · Low-latency video**

I build and validate physical systems across electronics, firmware, Linux middleware, networking and operator interfaces. I currently work on radar subsystem integration and validation at Leonardo S.p.A.; my public portfolio focuses on robotics, embedded control and sensing.

EU citizen (Italy) · Open to international relocation · Italian native · English B2 · Spanish B2

## Featured system: JONNY5

[JONNY5](https://github.com/corgiolu-labs/jonny5) is a physical, VR-teleoperated 6-DoF robot arm built end to end:

- STM32/Zephyr deterministic 1 kHz actuation loop
- Raspberry Pi 5 Python control plane with forward/inverse kinematics
- WebXR/WebSocket command path and WebRTC stereo video
- dual IMX708 cameras, BNO085 IMU and six servo actuators
- SPI telemetry, deadman, watchdog and joint-limit safety
- measured 38–65 ms glass-to-glass video latency, depending on configuration
- experimental [ROS 2 migration](https://github.com/corgiolu-labs/jonny5_ROS2_VR) with custom messages, URDF/Xacro, hardware and VR bridges, Docker deployment and hardware-free smoke testing

**[Repository](https://github.com/corgiolu-labs/jonny5) · [Demo video](https://youtu.be/Z4k5WhVlsj8) · [ROS 2 workspace](https://github.com/corgiolu-labs/jonny5_ROS2_VR)**

## Selected engineering projects

- [UAV LoRa transponder](https://github.com/corgiolu-labs/uav-lora-transponder) — 868 MHz interrogation-response link, GPS reporting and radar visualizer
- [RASPYNVERTER](https://github.com/corgiolu-labs/raspinverter) — Modbus RTU and serial-protocol reverse engineering, SQLite logging and Flask/PWA monitoring
- [DED powder-flow sensor](https://github.com/corgiolu-labs/ded-powder-flow-sensor) — experimental RF/inductive sensing, signal analysis and closed-loop feeder prototype
- [ESP32 radar tracking](https://github.com/corgiolu-labs/esp32-radar-tracking) — servo scanning, ultrasonic tracking, Bluetooth telemetry and Android UI
- [PCB design journey](https://github.com/corgiolu-labs/pcb-design-journey) — KiCad/CADSTAR, RF and mixed-signal boards, fabrication, bring-up and validation

## Engineering stack

| Area | Technologies and evidence |
|---|---|
| Robotics | Teleoperation, 6-DoF manipulation, PoE FK/IK, URDF/Xacro, ROS 2 integration |
| Embedded | STM32, ESP32, Zephyr, bare-metal C, SPI, UART, I2C, PWM, Modbus |
| Linux and networking | Raspberry Pi, systemd, shell, SSH/rsync, WebSocket, HTTPS, WebRTC |
| Sensors and video | Stereo RGB cameras, IMU alignment, GPS, ultrasonic and RF/analog sensing |
| Electronics | KiCad, CADSTAR, PCB layout, SMD, RF/analog, bring-up and reverse engineering |
| Validation | Oscilloscope, spectrum analyzer, automated tests, CI, latency characterization and field testing |

## Background

- System Engineer, Leonardo S.p.A. — radar subsystem integration, validation and field support
- MSc Management Engineering, UNINETTUNO — JONNY5 thesis, 2026
- BSc Computer Engineering, Mercatorum — UAV LoRa transponder thesis, 2024
- ITS Mechatronics and Additive Manufacturing

Development is AI-assisted where useful; architecture, engineering decisions, bench work, hardware validation and technical sign-off remain human-owned.

## Contact

[LinkedIn](https://www.linkedin.com/in/alessandro-corgiolu) · corgiolu.labs@gmail.com
