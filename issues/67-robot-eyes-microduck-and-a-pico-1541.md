# TinkerNews #67: Robot Eyes, Microduck, and a Pico 1541

Builds in this issue: Robot Eyes, Microduck, PicoD64, and an ESP32 DECT base station.

*Issue #67 · 2026-12-21*

## Arduino

### Build animated OLED robot eyes

A small OLED becomes a lively robot face with an Arduino Nano or ESP32, procedural shapes, and buffered animation. Eight built-in expressions run in a standalone loop, while USB serial and a Python script let a computer control the eyes for voice assistants, robot behaviors, or interactive props.

**Source →** [blog.adafruit.com](https://blog.adafruit.com/2026/12/18/animated-oled-robot-eyes-with-arduino-esp32-python/)

## 3D Printing

### Replacing the K2's Closed Stack with Klipper

K2 OpenKlipper replaces Creality's closed K2 control stack with pinned upstream Klipper and open printer-specific modules. It keeps the original board, probe, motors, CFS, screen, and rollback path, while adding editable macros, Mainsail, Moonraker, strain-gauge calibration, input shaping, and per-slot filament settings for experimental daily printing.

**Source →** [github.com](https://github.com/grant0013/K2-OpenKlipper)

### Measure Vibration to Tune Klipper TMC Drivers

Chopper Autotune moves a printer’s toolhead, measures vibration with an accelerometer, and tests TMC driver settings on the actual machine. Klipper users can preview the motion, compare proposed values at several speeds, save only reviewed results, and restore earlier settings when a controlled print shows the change was worse.

**Source →** [github.com](https://github.com/anton-vinogradov/chopper-autotune)

### Klipper Wiring for the Positron Prusawire

The Positron Prusawire configuration brings Klipper, MainsailOS, and toolhead-board wiring into one practical package. It covers supported Nitehawk-SB and SB2209 boards, slicer macros, probe voltage choices, CAN setup, calibration, sensorless homing, and Einsy flashing. The hardware assumptions are specific, so this suits hands-on builders rather than stock-wired MK3 owners.

**Source →** [github.com](https://github.com/Positron3D/prusawire-klipper-config)

### Pushraker Sends Photo-Rich Alerts From Klipper Printers

Leaving a Klipper printer running remotely can mean waiting until you get home to learn whether it finished, paused, or failed. Pushraker connects Moonraker events to editable alerts through ntfy, Telegram, Discord, email, and more, adding images, estimates, printer data, and live previews for the Snapmaker U1 and Creality Hi.

**Source →** [github.com](https://github.com/noon92/pushraker)

### Build a Local Dashboard for Your 3D Printers

Four separate tools can make a small print farm awkward to manage. 3D-PrintDash puts printer status, cameras, filament locations, print history, costs, and Home Assistant controls in one local dashboard, while still talking to Bambu, Klipper, Creality, and supported Elegoo machines through their own network interfaces.

**Source →** [github.com](https://github.com/Freaky-Jay-22/3d-printdash)

### Give Klipper Automatic Multi-Material Changes with OpenAMS

Stock Bambu AMS units can feed a Klipper printer through OpenAMS and a Cortex Bridge, with slicer tool changes driving filament swaps. The system tracks bays and spools in Mainsail or Fluidd, can use a spare spool after depletion, and offers a touchscreen path for local control.

**Source →** [github.com](https://github.com/OpenAMSOrg)

## DIY Electronics

### Build a 32-Channel EEG Recorder

Four AD7771 converters give IronBCI-32 enough inputs for a full 32-channel biosignal recorder, while an STM32H743 sends data over USB. Open hardware files, firmware, Python examples, and a sample dataset cover the path from electrode wiring to live plots, saved recordings, and offline analysis on a battery-powered setup.

**Source →** [github.com](https://github.com/pieeg-club/ironbci-32)

### CircuitPlan Maps Schematics to Breadboards

A correct schematic can still leave a beginner staring at an empty breadboard. CircuitPlan reads photos, LTspice files, KiCad schematics, SPICE netlists, or hand-drawn circuits, then assigns parts to holes and guides assembly one step at a time, with checks for common wiring and polarity mistakes.

**Source →** [github.com](https://github.com/boraiks/circuitplan.com)

### OpenVVVF: A Safety-First 600 A Inverter

OpenVVVF is an open-source three-phase motor inverter built for 200-450 V DC buses and currents up to 600 A. Its dual-MCU control board, isolated gate drivers, replaceable capacitor bank, and six shutdown paths support serious safety work. Full-load testing, thermal validation, and several firmware features remain unfinished.

**Source →** [github.com](https://github.com/OpenVVVF/Hardware)

## ESP32

### A $5 ESP32-S3 Makes a DECT Base Station

A tiny ESP32-S3 can register a regular cordless phone and carry real calls through a Linux computer. The board handles DECT radio timing and protocol work, while the computer supplies SIP, speech, streaming, and home automation. Careful clock calibration makes the unusual setup usable over a short range.

**Source →** [github.com](https://github.com/gianklug/esp-dect)

### Build an ESP32-C3 mmWave Radar Hub

A six-dollar RD-03D radar becomes a people-tracking system when a XIAO ESP32-C3 decodes its serial data and sends clean USB messages to an RDK X5. The same setup drives live displays, custom detection zones, camera snapshots, and games controlled by body movement.

**Source →** [electroniclinic.com](https://www.electroniclinic.com/this-6-sensor-does-insane-things-mmwave-radar-rdk-x5-esp32-c3/)

### Phantom32 Packs a Wireless Lab into ESP32

More than 80 wireless tools fit inside Phantom32, an ESP32 firmware project with its own Wi-Fi dashboard. It combines Wi-Fi and BLE testing, defensive monitoring, storage, scripting, reports, and optional radio hardware, while PSRAM limits decide which features each board can run.

**Source →** [github.com](https://github.com/MehaanM/Operation-Phantom32)

### RF-Clown: A Portable ESP32 Radio Research Platform

Three plug-in nRF24-based radio modules give this ESP32 board a flexible wireless hardware layout. RF-Clown adds four antenna connections, an OLED menu, physical buttons, USB programming, and lithium-battery power on one custom PCB for studying embedded design and authorized wireless-security experiments.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/RF_Clown_ESP32_Based_Multi_Module_RF_Research_Platform_fcdc8783.html)

## IoT

### Connect a Fiido E-Bike to Home Assistant

Fiido e-bikes can report battery data and accept controls in Home Assistant through an ESP32 running ESPHome. This component reads the bike’s private BLE frames, maps BMS registers to entities, and supports local automations, with model support and writable features varying between bikes.

**Source →** [github.com](https://github.com/dzikus/esphome-fiido-bms)

### Build a Read-Only ESP32 Appliance Monitor

Inside Bosch and Siemens appliances, a three-wire bus carries useful status data. This ESP32 adapter listens without transmitting, decodes frames through editable JSON profiles, and publishes readings to MQTT, REST, WebSocket clients, and Home Assistant. Its live monitor helps builders identify signals on their own machines.

**Source →** [github.com](https://github.com/bruestel/bsh-dbus-adapter)

### Local Somfy IO Control for Home Assistant

Somfy IO shutters can join Home Assistant without TaHoma or Connexoon. This ESPHome bridge uses a LilyGO TTGO T3 LoRa32 with an SX1276 radio, local YAML configuration, and virtual remote pairing. One-way mode preserves existing controllers, while two-way mode adds motor position feedback with different pairing behavior.

**Source →** [github.com](https://github.com/danielpetrovic/somfy-io-bridge)

### A Family-Friendly Home Assistant Dashboard

Home Assistant on a Raspberry Pi can become the main smart-home control panel for everyone in the house. A focused dashboard puts lights, thermostats, weather, media, and household shortcuts in familiar places, while Kiosk Mode hides administrative menus and keeps daily controls simple for people who do not manage the system.

**Source →** [raspberrytips.com](https://raspberrytips.com/family-smart-home-dashboard/)

### PVbrain V2 Solar Hardware Controller

Mixed-brand solar installations can feed their inverter, battery, meters, sensors, and loads into one ESP32-S3 board. PVbrain V2 connects these devices through serial, CAN, Modbus, VE.Direct, I2C, SPI, and optocoupler interfaces, then sends data and control to Home Assistant through ESPHome and Wi-Fi.

**Source →** [github.com](https://github.com/SeByDocKy/pvbrain2)

## Raspberry Pi

### Build a Raspberry Pi Wall-Mounted Picture Frame

A wall-mounted display can boot straight into your photo library on a Raspberry Pi 4, Pi 400, or Pi 5. picframe3 runs on 64-bit Raspberry Pi OS Lite, installs with one command, receives photos over several methods, and provides everyday controls from a phone browser.

**Source →** [thedigitalpictureframe.com](https://thedigitalpictureframe.com/how-to-build-the-best-raspberry-pi-digital-picture-frame-2026-edition-pi-4-5/)

### PicoD64 Rebuilds a Commodore 1541 on Pico 2

Fast loaders and picky demos depend on the Commodore 1541's timing. PicoD64 recreates its 6502, 6522 VIAs, IEC bus, and GCR path on a Raspberry Pi Pico 2, then adds D64 storage, C64 browsing, real writes, and a 3D printed case. The open build has clear format limits.

**Source →** [github.com](https://github.com/bitbarista/picod64)

### Use a Pico as an S/PDIF to I2S Bridge

A Raspberry Pi Pico can take stereo S/PDIF audio, identify its sample rate, and send decoded 32-bit samples to I2S hardware. This library handles the timing in PIO, supports different rates on Pico and Pico 2, and gives makers a practical base for DACs, recorders, converters, and headphone systems.

**Source →** [github.com](https://github.com/elehobica/pico_spdif_rx)

### Turn a Raspberry Pi into a GT7 Telemetry Station

A Raspberry Pi can sit between Gran Turismo 7 and a browser, decoding encrypted UDP telemetry, storing laps in SQLite, and sending live data over WebSockets. The result is a compact racing workstation for lap comparison, corner coaching, fuel planning, replayable analysis, and track data, with native and Docker setup options.

**Source →** [github.com](https://github.com/jbhoorasingh/gt7-datalogger)

## Robotics

### Build a Walking Microduck with 15 Servos

Fifteen Feetech HD-1910 servos give this 3D-printed Microduck the hardware for walking, rolling, handstands, and jumps. A Radxa ZERO 3W, custom bus boards, ready-to-flash image, and browser control console carry the build from printed parts through wiring, calibration, controller pairing, and tested physical motions.

**Source →** [github.com](https://github.com/fanhao375/microduck-replica/blob/master/README.en.md)

### HyperLine's Reproducible Autonomous WRO Robot

Fifth place at the 2026 WRO World Final came from a compact vehicle built around a PCB chassis, front steering, rear drive, camera vision, inertial feedback, and multi-zone ranging. HyperLine's V4.1 documents how those parts work together, why the team changed them, and how others can build and test the same design.

**Source →** [github.com](https://github.com/andreipopescufilimon/WRO2026_Future_Engineers)

### Project Caribou: An Open Heavy-Lift Hexacopter

Project Caribou pairs a six-motor layout with a roughly 200 kg takeoff target, modular arms, and a 60 to 100 V electrical system. Its repository includes CAD, PCB projects, firmware, flight settings, bills of materials, and test notes for advanced teams studying maintainable heavy-lift aircraft.

**Source →** [github.com](https://github.com/Arrow-air/project-caribou)

## Recommended reads

### ESP32 Snake Game with MPU6050 and OLED

Embedded Nerd's motion-controlled build: MPU6050, OLED and a complete Arduino sketch. The tutorial we picked for this swap, wired end to end.

**Source →** [embeddednerd.com](https://embeddednerd.com/esp32-snake-game-with-mpu6050-and-oled-display/?utm_source=rec&utm_campaign=issue-67)

### Tindie Blog

What makers actually sell: new gear, seller stories and open hardware news.

**Source →** [blog.tindie.com](https://blog.tindie.com/?utm_source=rec&utm_campaign=issue-67)

### Circuit Cellar

Embedded design articles from the magazine that has covered microcontrollers since 1988.

**Source →** [circuitcellar.com](https://circuitcellar.com/?utm_source=rec&utm_campaign=issue-67)

## From the bench

### USB-C pinout

One of 19 free no-signup bench tools for the projects in this issue.

**Source →** [link](/tools)

---

Full issue: https://www.tinkernews.com/issues/67-robot-eyes-microduck-and-a-pico-1541 · Subscribe: https://www.tinkernews.com
