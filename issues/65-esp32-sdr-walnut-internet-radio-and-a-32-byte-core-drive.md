# TinkerNews #65: ESP32 SDR, Walnut Internet Radio, and a 32 Byte Core Drive

Builds in this issue: ESP32 SDR, walnut Pi radio, and 32 byte magnetic core USB drive.

*Issue #65 · 2026-12-07*

## Raspberry Pi

### Reclaimed Speaker Raspberry Pi Internet Radio

A favorite station should not require a phone, app, and Bluetooth pairing. This walnut radio uses a Raspberry Pi Zero 2 W, reclaimed speaker driver, tactile controls, and a VFD display instead. It combines network audio with a careful maker workflow spanning CAD, prototyping, woodworking, electronics, and Rust software.

**Source →** [makezine.com](https://makezine.com/projects/minimalistic-internet-radio/)

### CircuitMuse: A Desktop Workbench for Raspberry Pi Circuits

CircuitMuse keeps circuit drawing, firmware editing, simulation, measurements, and PCB preparation in one local desktop app. It supports Raspberry Pi Pico and Pico W through RP2040 simulation, while Raspberry Pi 3B, 4B, and 5 use QEMU. The project also checks wiring and exports designs for KiCad.

**Source →** [github.com](https://github.com/meshackbahati/circuit-muse)

### A 100 × 50 mm Pico Prototyping Carrier

Breadboards make early Pico experiments quick, but loose wires and weak mounting become awkward when a project needs to move into an enclosure. This 100 × 50 mm carrier adds a removable Pico socket, duplicated pin access, a solderable 0.1-inch grid, labels and M3 mounting holes for sturdier prototypes.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/Raspberry_Pi_Pico_Proto_Board_100_x_50_mm_799bc519.html)

## DIY Electronics

### Building and Testing a Flat-Panel Speaker

An 8-watt exciter turns a lightweight polystyrene sheet into a working loudspeaker. This build tests how panel size, material, mounting, and exciter position affect the result. The finished speaker handles percussion and upper frequencies well, but offers little deep bass, making it more suitable for desktop use or as a mid-high driver.

**Source →** [hackaday.io](https://hackaday.io/project/207403-diy-flat-panel-speaker-build-and-sound-test/details)

### Kachi Button: Three-Key USB Clicker

Three mechanical keys turn the Kachi Button into a small USB clicker for preset phrases and shortcuts. The project pairs a custom PCB with USB-C, printed keycaps, and a two-piece enclosure. Its files include printable parts, while the empty BOM and design preview leave several build details for inspection.

**Source →** [oshwlab.com](https://oshwlab.com/takehide22/project_cwtrdyds)

### A 32-Byte USB Drive Built from Magnetic Cores

Thirty-two bytes is all this USB drive can hold, because its storage is a hand-built 16×16 grid of ferrite cores. A Raspberry Pi Pico turns text files into magnetic states, while an LED matrix shows the results. The project links old computer memory with USB firmware and careful physical wiring.

**Source →** [hackaday.io](https://hackaday.io/project/207518-magnetic-core-memory-usb-external-hard-drive)

## ESP32

### Give an ESP32-S3 a Voice

A small MAX98357A board lets an ESP32-S3 send digital audio to a 4 to 8 ohm speaker without a separate DAC. Start with a 500 Hz test tone to check the wiring, then use Wi-Fi and ESP32-audioI2S to turn text into speech through the same speaker.

**Source →** [randomnerdtutorials.com](https://randomnerdtutorials.com/esp32-max98357a-i2s-digital-amplifier/)

### Build an ESP32 AirPlay 2 Surround System

Several ESP32 devices can form an AirPlay 2 surround system with one Streamer and a group of networked speakers. The project handles synchronized playback, bass management, room measurements, speaker timing, browser control, saved settings, and firmware updates, giving makers a detailed platform for building their own wireless audio setup.

**Source →** [github.com](https://github.com/Kristian8606/esp32-airplay2-surround)

### ESP32 Italian Word Clock with 110 RGBW LEDs

At 12:50, ParolOra can light È L'UNA MENO DIECI across a 10 by 11 letter grid. A classic 30 pin ESP32, 110 SK6812 RGBW LEDs, Italian time rules, Wi-Fi, and a printed enclosure make this a practical clock and a useful electronics build. It shows time in five minute steps.

**Source →** [ccworld.it](https://www.ccworld.it/en/2026/11/parolora-word-clock-esp32/)

### ESP32-P4 Runs an SDR With an External Receiver

An ESP32-P4 touchscreen panel runs the software side of an SDR, including spectrum views, analog demodulation, and digital decoding. The rf-scope-p4-c5 project pairs it with an external Nooelec RTL-SDR, adds an AI-agent interface and printable enclosure, and shows how compact microcontrollers can handle serious radio work.

**Source →** [hackaday.com](https://hackaday.com/2026/12/06/sdr-software-running-on-a-microcontroller/)

### Build a Pocket METAR Display for Your Hangar

A small ESP32 touchscreen can show current METAR conditions without a phone or computer. The METAR Mini uses a Cheap Yellow Display, Wi-Fi, and a printed case to monitor up to 20 airports, cycle through decoded weather, highlight the favored runway, and present flight categories with clear colors.

**Source →** [vansairforce.net](https://vansairforce.net/threads/metar-mini-esp-32-device-and-3d-print.248052/)

### $15 ESP32 Wireless Signature Detector

A $15 ESP32 display becomes a standalone wireless monitor that listens for Wi-Fi and Bluetooth advertisements. It compares names, identifiers, service data, and protocol fields, then shows confidence-aware alerts and keeps logs in flash or microSD. Three interface modes support casual, desk, and detailed use, with false-match limits.

**Source →** [github.com](https://github.com/skizzophrenic/SquachWatch-CYD)

### ESP32-S3-BOX-3 Home Assistant Voice Control with LVGL

An ESP32-S3-BOX-3 becomes a touchscreen Home Assistant voice terminal with LVGL pages, animated characters, timers, and household controls. Full-duplex audio supports barge-in, while ESPHome packages keep customization in YAML. The trade-offs are Home Assistant dependence, firmware setup, and flash usage from character artwork and optional screens.

**Source →** [github.com](https://github.com/MichalZaniewicz/esphome-esp32-s3-box-3-va)

## IoT

### Turn Home Assistant into a Live 3D Dollhouse

Home Assistant usually presents rooms as cards and lists. Homescape turns that data into a navigable 3D home, where lights glow, doors move, people react to sensors, and weather changes the scene. You can reshape the generated floor plan, bind objects to entities, and run everything locally in your browser.

**Source →** [github.com](https://github.com/muratozturkdev/homescape)

### A Garmin Watch Dashboard for Home Assistant

A Garmin watch can become a quick Home Assistant control surface. GarminHomeAssistant uses a Connect IQ app, a hosted JSON menu, and the Home Assistant REST API to show states and trigger actions. Switch lights, run scenes, read sensors, or adjust a thermostat without reaching for a phone. Setup needs careful network configuration.

**Source →** [github.com](https://github.com/house-of-abbey/GarminHomeAssistant)

### Track BLE Devices by Room in Home Assistant

Room-level Bluetooth presence becomes practical when several ESP32 or Shelly devices listen around the house. Bermuda gathers their observations through Home Assistant, then creates area, distance, and device tracker entities for selected phones, watches, beacons, and sensors. RSSI estimates help locate devices, though walls and placement limit precision.

**Source →** [github.com](https://github.com/agittins/bermuda)

### Raspberry Pi Health in Home Assistant

Heat and weak power can make a Raspberry Pi slow down, crash, or damage data without an obvious warning. This Home Assistant card gathers CPU temperature, memory, storage, and power status in one place, finds compatible sensors automatically, and points you toward practical hardware fixes when readings look wrong.

**Source →** [raspberry.tips](https://raspberry.tips/en/raspberrypi-tutorials/raspberry-pi-health-card-home-assistant)

### Bring Fermax Intercom Control to Home Assistant

A custom Home Assistant integration connects compatible Fermax video intercoms to doorbell alerts, visitor photos, live video, talk-back audio, and remote door opening. It uses Fermax cloud services, Firebase notifications, and WebRTC, with useful controls for recording, camera panels, call handling, and building access.

**Source →** [github.com](https://github.com/bvis/fermax-blue-hass)

## Robotics

### Can 65 Weight Rows Repair a Robot Policy?

A robot policy can sometimes recover from unfamiliar instructions after an LLM edits 65 token-embedding rows. This project tests that idea in simulation, with paired rollouts, saved transcripts, and audit scripts. Its clearest result is language repair, while broader robustness searches produced no retained fixes.

**Source →** [github.com](https://github.com/jushengzhang/robot-weight-debugging)

### Hands-On Robotics Build: A Touch-Sensing Gripper

A two-finger PincOpen gripper gains touch through fingertip-mounted Tactaxis Hall-effect sensors, an ESP32-S3, and ROS 2 software. The build measures both pressing and sideways forces, which helps with slip detection and adaptive grip control. Makers get CAD files, electronics documentation, firmware, Python tools, and repeatable setup options.

**Source →** [zenodo.org](https://zenodo.org/records/24711208)

### 拆解竞赛智能车的双核固件与主驱电路板

这套智能车系统以 AURIX TC264D 为主控，连接 MT9V03X 摄像头、IMU660RC、驱动电路和调试接口。仓库同时公开双核固件、任务调度、视觉处理、转向与速度控制代码，以及核心板、主驱一体板和相关硬件的嘉立创 EDA 源工程。

**Source →** [github.com](https://github.com/wqx0304/smartcar21-crazy-circuit)

## Recommended reads

### ESP32 Snake Game with MPU6050 and OLED

Embedded Nerd's motion-controlled build: MPU6050, OLED and a complete Arduino sketch. The tutorial we picked for this swap, wired end to end.

**Source →** [embeddednerd.com](https://embeddednerd.com/esp32-snake-game-with-mpu6050-and-oled-display/?utm_source=rec&utm_campaign=issue-65)

### Tindie Blog

What makers actually sell: new gear, seller stories and open hardware news.

**Source →** [blog.tindie.com](https://blog.tindie.com/?utm_source=rec&utm_campaign=issue-65)

### Circuit Cellar

Embedded design articles from the magazine that has covered microcontrollers since 1988.

**Source →** [circuitcellar.com](https://circuitcellar.com/?utm_source=rec&utm_campaign=issue-65)

## From the bench

### Raspberry Pi Pico pinout

One of 19 free no-signup bench tools for the projects in this issue.

**Source →** [link](/tools)

---

Full issue: https://www.tinkernews.com/issues/65-esp32-sdr-walnut-internet-radio-and-a-32-byte-core-drive · Subscribe: https://www.tinkernews.com
