<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Oleksandr Khlivniuk, Embedded and Robotics Engineer. Five vehicles shown one after another, each with a short list of work done on it: FPV quadcopter, heavy-lift multirotor, fixed-wing UAV, ground robot (UGV) and surface vessel (USV). The same details follow as text.">
</picture>
</p>

I build firmware and software for unmanned vehicles, mainly drones and ground robots, with some work that also applies to surface vessels (USV). That covers radio links, sensors, navigation and autopilot logic, and the Python services that store and show the data. I work as an Embedded / IoT Engineer and, part-time, as a backend Python engineer.

<p>
  <a href="mailto:sasha2056083@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-email-dark.svg"><img src="assets/button-email-light.svg" alt="Write an email to sasha2056083@gmail.com"></picture></a>
  <a href="https://github.com/khlivniukoleksandr?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-github-dark.svg"><img src="assets/button-github-light.svg" alt="Browse repositories on GitHub"></picture></a>
  <a href="https://www.linkedin.com/in/oleksandr-khlivniuk-27a413352"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-linkedin-dark.svg"><img src="assets/button-linkedin-light.svg" alt="LinkedIn profile of Oleksandr Khlivniuk"></picture></a>
</p>

## What I did on each platform

**FPV quadcopter**

- Developed FPV drones with both analog and digital video systems.
- Set up and tuned Betaflight and flight controllers, and flashed the firmware.
- Set up ELRS and TBS Crossfire control links, FHSS, video, telemetry and failsafe.
- Converted analog Betaflight telemetry, shown as an OSD overlay on the video, into a digital channel over LoRa.
- Wrote firmware with a custom protocol for a custom-built remote controller.
- Tested and debugged the devices in the lab and in the field.

**Heavy-lift multirotor**

- Set up the ground station, control and video links.
- Set up telemetry over LoRa with packet routing and mesh-style networking.
- Configured FHSS radio links and failsafe behaviour.

**Fixed-wing UAV**

- Set up control, video and telemetry links.
- Set up the ground station, FHSS and failsafe.

**Ground robot (UGV)**

- Took part in building the autopilot and navigation system, with failsafe and return-to-home logic for different operating scenarios.
- Configured Kalman filtering, and corrected compass readings for magnetic fields and noise from onboard equipment.
- Built ROS 2 nodes for industrial navigation sensors, and worked with radar, lidar, IMU and GNSS data.
- Developed an autopilot simulation with weight, wind, tilt and other factors, for testing without access to the device.
- Worked with BLDC, stepper and DC motors, servo drives and ESC, and used Raspberry Pi as a companion computer.
- Built a logging service with severity levels and a watchdog for systemd services, and optimised how telemetry is recorded, stored and sent.
- RTK GNSS can be added as an option.

**Surface vessel (USV)**

- Worked on the autopilot, with return-to-home (RTH) and failsafe logic.
- Worked on inertial navigation.
- Implemented data transfer from the system and the logic for communication with other devices.
- Worked on physics simulation for testing without access to the vessel.

## Air and ground

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/domains-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/domains-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/domains-dark.svg">
  <img src="assets/domains-light.svg" width="100%" alt="UAV: ELRS and TBS Crossfire radio links, FHSS, ground station setup, control and video links, telemetry over LoRa with mesh routing, failsafe setup, flight controllers, Betaflight, FPV drone setup. UGV: autopilot for UGV and USV, failsafe and return-to-home logic, simulation with physics, Kalman filtering, compass correction, ROS 2 nodes, radar, lidar and IMU data, motors, servo drives and ESC, RTK GNSS support as an option. Separately: gimbal stabilization with STorM32 driver boards.">
</picture>
</p>

## From sensors to motion

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/fusion-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/fusion-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/fusion-dark.svg">
  <img src="assets/fusion-light.svg" width="100%" alt="Sensor fusion pipeline: GNSS, IMU, compass, radar and barometer feed a Kalman filter. When GNSS is spoofed or lost, false measurements are rejected, the uncertainty band widens and the estimate continues on inertial navigation, then converges again. The output goes to the autopilot, actuators, ROS 2 and telemetry.">
</picture>
</p>

## Boards

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/boards-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/boards-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/boards-dark.svg">
  <img src="assets/boards-light.svg" width="100%" alt="Four boards. ESP32: two boards exchange data packets and acknowledgements. Raspberry Pi: services run and one is restarted by a watchdog. STM32: a timer produces PWM. Luckfox: frames are read from a MIPI camera.">
</picture>
</p>

- **ESP32**: link setup and sending data, a link between two boards (including ESP-NOW), ESP-IDF and FreeRTOS, sensors over UART, SPI and I2C.
- **Raspberry Pi**: companion computer with systemd services, watchdogs, logging, and monitoring of CPU load and temperature.
- **STM32**: HAL / LL firmware, timers, interrupts, PWM and buses.
- **Luckfox**: compact Linux board for MIPI cameras and sensor integration.

## Skills

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/skills-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/skills-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg">
  <img src="assets/skills-light.svg" width="100%" alt="Skills drawn as a circuit board with nine connected chips: sensors, interfaces and drives, controllers and firmware, navigation and control, links and protocols, backend, data, interfaces for people, delivery and operations. The full list follows as text.">
</picture>
</p>

<details>
<summary><b>Full skill list as text</b></summary>

| Area | Skills |
| :--- | :--- |
| **Languages** | Python, C / C++, C#, JavaScript, TypeScript, SQL, HTML5, CSS3 |
| **Sensors** | Radars (industrial, automotive), lidars, sonars, IMU, compass, GPS / GNSS, Hall and position sensors, pressure and barometric sensors, sound sensors, MIPI and USB cameras, weather stations |
| **Interfaces and drives** | UART, SPI, I2C, PWM, GPIO, timers, interrupts, Modbus, BLDC, stepper and DC motors, servo drives, ESC, gimbal stabilization (STorM32) |
| **Controllers and firmware** | ESP32, STM32, Arduino, Raspberry Pi, Luckfox, ESP-IDF, FreeRTOS, STM32Cube HAL / LL, Arduino IDE, PlatformIO |
| **Navigation and control** | Sensor fusion, Kalman filter, inertial navigation (INS / IMU), GPS / GNSS and coordinates, radar data processing, autopilots, flight controllers, FPV drone firmware setup, Betaflight, ROS 2 |
| **Links and protocols** | ELRS, TBS Crossfire, FHSS, LoRa, mesh routing, ESP-NOW, MQTT, Eclipse Mosquitto, WebSockets, Socket.IO, custom device protocols |
| **Backend** | FastAPI, Flask, Tornado, Django / DRF, Laravel, Uvicorn, Gunicorn, asyncio, multithreading, REST API, Swagger / OpenAPI, microservices, event-driven architecture, OOP, design patterns |
| **Data** | PostgreSQL, MySQL, SQLite, Redis, Celery, Kafka |
| **Interfaces for people** | React, Alpine.js, Tailwind, Bootstrap / SASS, PyQt |
| **Delivery and operations** | Docker, GitLab CI/CD, Git (GitHub, GitLab, Gitea), Linux, Nginx, systemd, Linux monitoring, SSH tooling, pytest, unittest |

</details>

## Experience

<p>
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/experience-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/experience-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/experience-dark.svg">
  <img src="assets/experience-light.svg" width="100%" alt="Experience: Embedded / IoT Engineer, March 2026 to present. Backend Python Engineer, November 2025 to present, part-time since March 2026. Full-Stack Laravel Developer, Lemon Solutions, June to September 2025. Full-Stack Python / Frontend Developer, Volunteer IT Movement / Charity Foundations, July 2024 to April 2025. Junior Embedded Systems Engineer, MilTech, July to December 2022.">
</picture>
</p>

<details>
<summary><b>More about each role</b></summary>

**Embedded / IoT Engineer**, Mar 2026 to present

- Took part in building an autopilot and navigation system, and configured Kalman filtering to smooth the data when satellite corrections are unavailable.
- Implemented compass reading with corrections for magnetic fields and onboard equipment noise.
- Configured failsafe and return-to-home logic, and built an autopilot simulation with weight, wind and tilt.
- Built ROS 2 nodes for industrial navigation sensors, device data simulators, a logging service with a systemd watchdog, and an SSH manager in PyQt.

**Backend Python Engineer**, Nov 2025 to present, part-time since Mar 2026

- Built WebSocket synchronisation between the backend and an external device, sending only changed data plus a periodic full snapshot.
- Set up Kafka / Redis brokers and Celery tasks, which cut frontend data loading from about 15 seconds to about 1 second.
- Implemented HLS video streaming synchronised with time ranges, and reduced some endpoints from 50 database queries to between 3 and 5.

**Full-Stack Laravel Developer**, Lemon Solutions, Jun to Sep 2025

- Developed a platform for tracking vacations and working hours, synchronised with an external attendance API for 30+ employees.
- Configured multi-stage GitLab CI/CD pipelines with Docker.

**Full-Stack Python / Frontend Developer**, Volunteer IT Movement / Charity Foundations, Jul 2024 to Apr 2025

- Built FastAPI and Flask services for charity websites, an inventory management system with automated reports, and React frontends.

**Junior Embedded Systems Engineer**, MilTech, Jul to Dec 2022

- Converted analog Betaflight telemetry into a digital channel over LoRa.
- Developed firmware with a custom protocol for a custom-built remote controller.
- Configured FPV drones, ELRS and TBS Crossfire links, and tested devices in the lab and in the field.

</details>

## Open source

<p align="center">
  <a href="https://github.com/khlivniukoleksandr/LD2451-radar"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/repo-ld2451-radar-dark.svg"><img src="assets/repo-ld2451-radar-light.svg" alt="LD2451-radar: Python driver, live web dashboard and ROS 2 Jazzy node for the HLK-LD2451 24 GHz vehicle radar"></picture></a>
  <a href="https://github.com/khlivniukoleksandr/cardputer-wireless-toolkit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/repo-cardputer-dark.svg"><img src="assets/repo-cardputer-light.svg" alt="cardputer-wireless-toolkit: ESP32-S3 firmware for M5Stack Cardputer ADV, wireless detection and diagnostics over WiFi, BLE, IR, LoRa and GPS"></picture></a>
  <a href="https://github.com/khlivniukoleksandr/Embedded_tools"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/repo-embedded-tools-dark.svg"><img src="assets/repo-embedded-tools-light.svg" alt="Embedded_tools: PyQt6 desktop toolkit with serial monitor, flashing, SWD debugging, logic analyzer, SSH / SFTP, MQTT and BLE"></picture></a>
  <a href="https://github.com/khlivniukoleksandr/Parse_mavlink_thermal_modules"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/repo-mavlink-thermal-dark.svg"><img src="assets/repo-mavlink-thermal-light.svg" alt="Parse_mavlink_thermal_modules: MAVLink 2 log diagnostics that finds data gaps and temperature mismatches between two modules"></picture></a>
</p>

- **[LD2451-radar](https://github.com/khlivniukoleksandr/LD2451-radar)** reads speed, distance, angle and direction of vehicles up to 100 m away, and has a built-in simulator.
- **[cardputer-wireless-toolkit](https://github.com/khlivniukoleksandr/cardputer-wireless-toolkit)** covers WiFi, BLE, IR, LoRa and GPS, for detection and diagnostics only.
- **[Embedded_tools](https://github.com/khlivniukoleksandr/Embedded_tools)** flashes ESP32, STM32, RP2040, AVR and nRF, and works with serial, I2C / SPI, SWD, MQTT and BLE.
- **[Parse_mavlink_thermal_modules](https://github.com/khlivniukoleksandr/Parse_mavlink_thermal_modules)** compares two modules in a MAVLink 2 log and exports the result as CSV and a plot.

## Contact

Email: [sasha2056083@gmail.com](mailto:sasha2056083@gmail.com)<br>
GitHub: [khlivniukoleksandr](https://github.com/khlivniukoleksandr)<br>
LinkedIn: [oleksandr-khlivniuk](https://www.linkedin.com/in/oleksandr-khlivniuk-27a413352)<br>
Languages: Ukrainian (native), English (B1)
