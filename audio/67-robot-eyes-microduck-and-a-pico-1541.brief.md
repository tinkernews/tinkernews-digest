Here is the detailed research brief for your upcoming podcast episode covering TinkerNews #67.

---

# TinkerNews #67: Episode Research Brief

---

## 1. Arduino

### Animated OLED Robot Eyes
* **What it is:** A compact, expressive robotics display module that renders procedural eye animations on a small OLED screen.
* **Technical Architecture:** Built around an Arduino Nano or ESP32. It uses procedural shapes combined with buffered animation pipelines. It runs autonomously in a standalone loop cycling through eight built-in expressions, or it can accept external commands over USB serial via a host-side Python script.
* **Standout Details:**
  * **Controllers:** Arduino Nano or ESP32.
  * **Display:** Small OLED screen.
  * **Software/Protocols:** USB serial interface; Python control script; procedural shape-rendering and frame-buffering engine; 8 pre-programmed expressions.
* **Why Makers Care:** Provides an off-the-shelf, low-cost face/expression system for interactive props, robotic heads, and DIY voice assistant front-ends without requiring heavy graphical display engines or massive frame-by-frame bitmap storage.

---

## 2. 3D Printing

### K2 OpenKlipper
* **What it is:** An open-source firmware replacement project that swaps Creality’s closed control stack on the K2 3D printer for upstream Klipper.
* **Technical Architecture:** Integrates pinned upstream Klipper with open, printer-specific hardware modules. It directly interfaces with the factory motherboard, strain-gauge probe, drive motors, Creality Filament System (CFS), and built-in screen, while providing a tested rollback path to stock firmware.
* **Standout Details:**
  * **Software Stack:** Mainsail, Moonraker, and pinned upstream Klipper.
  * **Key Features:** Strain-gauge calibration, input shaping routines, fully user-editable macros, and per-slot filament configurations for multi-material printing.
* **Why Makers Care:** Removes proprietary lock-in on newer commercial hardware while preserving all functional stock hardware features (like the multi-material CFS system and screen), giving power users total control over low-level configuration and calibration.

### Chopper Autotune
* **What it is:** An automated physical diagnostic tool for tuning Trinamic (TMC) stepper driver chopper settings under real operating loads in Klipper.
* **Technical Architecture:** Exercises the printer's motion system across set toolhead paths, collects real-time mechanical vibration data via a toolhead-mounted accelerometer, and iteratively measures the actual physical impacts of different TMC driver register settings.
* **Standout Details:**
  * **Sensors/Hardware:** Accelerometer on the toolhead; Trinamic (TMC) stepper motor drivers.
  * **Software Workflow:** Motion path previewing, multi-speed comparative vibration analysis, selective saving of user-reviewed register values, and built-in rollbacks if test prints reveal degradation.
* **Why Makers Care:** Driver chopper tuning (stealthChop/spreadCycle thresholds, hysteresis, off-time) has historically been guesswork. This replaces trial-and-error with hard accelerometer data directly from the machine's chassis.

### Positron Prusawire Klipper Configuration
* **What it is:** A unified reference wiring, firmware, and macro configuration package bringing Klipper and toolhead boards to Prusa-style motion setups.
* **Technical Architecture:** Merges MainsailOS and Klipper configurations specifically targeted at toolhead boards connected via CAN bus or serial/USB, pairing directly with Einsy mainboards.
* **Standout Details:**
  * **Supported Hardware:** Nitehawk-SB and BigTreeTech SB2209 toolhead boards; Prusa Einsy mainboards (with flashing instructions).
  * **Protocols/Features:** CAN bus network configuration, selectable probe operating voltages, sensorless homing setup routines, and dedicated slicer macro suites.
* **Why Makers Care:** Eliminates massive, prone-to-failure wire looms going to the toolhead on MK3-style architectures by switching to modern toolhead boards with CAN bus, without requiring the user to architect the configuration files from scratch.

### Pushraker
* **What it is:** An event-driven remote notification utility for Klipper-based 3D printers.
* **Technical Architecture:** Monitors Moonraker event hooks and dispatches rich, configurable status updates over standard internet notification APIs and webhooks.
* **Standout Details:**
  * **Integrations:** ntfy, Telegram, Discord, email, and others.
  * **Hardware Targets:** Includes specific preview profiles for Snapmaker U1 and Creality Hi.
  * **Payload Data:** Embeds snapshots/images, print duration estimates, real-time machine telemetry, and print pause/finish/fail triggers.
* **Why Makers Care:** Provides local-first, privacy-respecting push alerts directly from Moonraker without locking the user into closed third-party cloud apps or proprietary slicing platforms.

### 3D-PrintDash
* **What it is:** A centralized, locally hosted management dashboard for running small, heterogeneous 3D printing farms.
* **Technical Architecture:** Communicates directly over local network interfaces with mixed printer families. It consolidates independent control protocols into a single unified web front end.
* **Standout Details:**
  * **Supported Platforms:** Bambu Lab, Klipper, Creality, and supported Elegoo machines.
  * **Dashboard Capabilities:** Camera stream aggregation, live machine statuses, filament storage/location mapping, aggregated print histories, operational cost calculations, and bidirectional Home Assistant controls.
* **Why Makers Care:** Fixes the fragmented software workflow of running printers across multiple walled gardens (e.g., Bambu Handy alongside Mainsail) by aggregating control onto a single LAN-hosted screen.

### OpenAMS
* **What it is:** A bridging system that enables stock Bambu Lab Automatic Material System (AMS) units to operate seamlessly with standard Klipper printers.
* **Technical Architecture:** Uses an intermediary hardware "Cortex Bridge" to translate communication between the proprietary Bambu AMS hardware bus and Klipper. Slicer-generated tool changes drive mechanical filament loading and retract cycles automatically.
* **Standout Details:**
  * **Hardware:** Cortex Bridge interface board; stock Bambu AMS units.
  * **Software Interfaces:** Integrates directly with Mainsail and Fluidd; provides bay and spool tracking, automatic fallback to backup spools upon runout/depletion, and an optional dedicated touchscreen interface for manual handling.
* **Why Makers Care:** The Bambu AMS is widely regarded as some of the most reliable multi-material consumer hardware available. OpenAMS frees it from the Bambu ecosystem, letting makers use it on custom Vorons, RatRigs, or other custom Klipper machines.

---

## 3. DIY Electronics

### IronBCI-32
* **What it is:** An open-source, battery-powered 32-channel electroencephalogram (EEG) biosignal recorder.
* **Technical Architecture:** Uses an array of four high-precision analog front-end ADCs paired with a high-performance ARM Cortex-M7 microcontroller that handles analog-to-digital signal management and stream packaging over USB.
* **Standout Details:**
  * **Silicon:** Four Analog Devices AD7771 multichannel converters; STMicroelectronics STM32H743 MCU.
  * **Channel Count:** 32 individual biosignal channels.
  * **Power/Data:** Battery-powered architecture; high-speed USB output.
  * **Software Stack:** Open hardware schematics/Gerbers, embedded firmware, Python data-ingestion scripts, and real-time visualization/recording tools with sample datasets.
* **Why Makers Care:** Commercial research-grade 32-channel EEG setups cost thousands to tens of thousands of dollars. IronBCI-32 provides an accessible, fully open-source hardware baseline for serious brain-computer interface (BCI) research and physiological telemetry.

### CircuitPlan
* **What it is:** An assembly-assistance software platform designed to convert abstract electrical schematics directly into physical breadboard layouts.
* **Technical Architecture:** Ingests schematic files, SPICE netlists, or graphic images, parses part references and connectivity nodes, maps them to physical tie points on a standard solderless breadboard, and presents an interactive step-by-step physical assembly guide.
* **Standout Details:**
  * **File Inputs:** LTspice files, KiCad schematics, SPICE netlists, circuit photos, and hand-drawn diagrams.
  * **Validation Logic:** Automatically analyzes placement for common wiring mistakes, missed nodes, and component polarity errors.
* **Why Makers Care:** Bridges the conceptual gap between schematic capture and physical prototyping, drastically lowering error rates when testing dense analog or digital breadboard circuits.

### OpenVVVF
* **What it is:** An open-hardware, high-power three-phase Variable Voltage Variable Frequency (VVVF) motor inverter built for heavy-duty electric vehicle or industrial motion applications.
* **Technical Architecture:** Designed around a robust split-architecture control board utilizing dual microcontrollers, galvanically isolated gate drivers, and a field-serviceable modular capacitor bank. It manages a 200–450 V DC high-voltage bus and can push current loads up to 600 A.
* **Standout Details:**
  * **Electrical Specs:** 200–450 V DC input; up to 600 A phase current output.
  * **Safety Architecture:** 6 dedicated, independent physical/firmware shutdown paths.
  * **Hardware Stack:** Dual MCU control architecture, isolated gate drivers, replaceable DC-link capacitor bank. (Note: Project status notes that full-load verification, thermal testing, and firmware features are actively under development).
* **Why Makers Care:** Open hardware at the 600 A / 400 V power class is vanishingly rare. It gives high-power EV converters and robotics engineers an auditable, safety-critical architecture without proprietary inverter black boxes.

---

## 4. ESP32

### $5 ESP32-S3 DECT Base Station (esp-dect)
* **What it is:** A project turning a low-cost ESP32-S3 module into a functional Digital Enhanced Cordless Telecommunications (DECT) cordless phone base station.
* **Technical Architecture:** Uses the 2.4 GHz radio hardware on an ESP32-S3 to execute precise timing loops required to interface with regular DECT cordless handsets over short distances. The ESP32 delegates heavy network telephony processing over a serial/USB link to a host Linux computer.
* **Standout Details:**
  * **Silicon:** Espressif ESP32-S3 (costing roughly $5).
  * **Clocking:** Requires tight clock calibration to maintain DECT frame synchronization.
  * **Host Software Stack:** Host Linux machine runs SIP stacks, audio streaming, speech processing, and smart-home automation bridges.
* **Why Makers Care:** Shows an incredible low-level radio timing hack: running a proprietary telecommunications radio protocol on a low-cost Wi-Fi/BLE microcontroller without needing dedicated baseband silicon.

### ESP32-C3 mmWave Radar Hub
* **What it is:** A human presence and spatial motion-tracking tracking hub.
* **Technical Architecture:** Reads raw high-speed serial outputs from a compact mmWave sensor, unpacks coordinate data via an ESP32-C3, and passes formatted USB telemetry to an RDK X5 processing board for computer vision or logic mapping.
* **Standout Details:**
  * **Sensor:** $6 RD-03D mmWave radar module.
  * **Silicon/Bridges:** Seeed Studio XIAO ESP32-C3; RDK X5 host board.
  * **Features:** Multi-zone coordinate detection, camera snap-triggering, and motion-driven human interaction/gaming routines.
* **Why Makers Care:** mmWave presence tracking fixes the passive infrared (PIR) problem of "static" presence detection. For under $15, makers get high-resolution millimeter-wave tracking and coordinate bounding without heavy video pipelines.

### Operation-Phantom32
* **What it is:** A comprehensive wireless offensive and defensive security lab packaged into standalone ESP32 firmware.
* **Technical Architecture:** Hosts an internal web server that generates a responsive browser GUI over local Wi-Fi, packing more than 80 independent wireless tools. It monitors and tests local RF environments using onboard and external transceivers.
* **Standout Details:**
  * **Hardware Variations:** Runs capabilities dynamically based on available board PSRAM limits; supports optional secondary radio modules.
  * **Tooling:** Over 80 wireless utilities covering 802.11 Wi-Fi, Bluetooth Low Energy (BLE), traffic monitoring, automated scripting, onboard data storage, and security audit reporting.
* **Why Makers Care:** Turns common, inexpensive development boards into complete, pocketable RF analysis laboratories without needing a connected PC or single-board computer.

### RF-Clown
* **What it is:** A dedicated multi-transceiver RF development and authorized penetration-testing handheld platform based on the ESP32.
* **Technical Architecture:** Uses a custom carrier PCB containing three modular plug-in sockets for Nordic nRF24-based transceivers, routing their RF paths to discrete external antenna connections, all driven by a central ESP32.
* **Standout Details:**
  * **Radios:** 3 plug-in nRF24-based transceivers, 4 external antenna connectors.
  * **Interface/Power:** Integrated OLED screen, hardware navigation buttons, onboard USB-UART programming, and a built-in lithium-battery management circuit.
* **Why Makers Care:** Rather than dealing with a nest of jumper wires to connect multiple SPI-based radios, this offers a tidy, portable hardware platform for comparative wireless protocol experimentation and RF research.

---

## 5. IoT

### esphome-fiido-bms
* **What it is:** An ESPHome custom component allowing local telemetry and management of Fiido electric bikes.
* **Technical Architecture:** Uses an ESP32’s BLE radio to listen to and parse the proprietary, unencrypted Bluetooth Low Energy frames transmitted by the bike’s Battery Management System (BMS), mapping raw registers straight into Home Assistant entities.
* **Standout Details:**
  * **Protocols:** Private BLE (Bluetooth Low Energy) BMS framing.
  * **Platform:** ESPHome integration into Home Assistant.
  * **Data:** Exposes live battery metrics and writable control endpoints (which vary by Fiido model).
* **Why Makers Care:** Removes reliance on proprietary mobile phone apps for micromobility vehicles, allowing users to trigger garage automations, monitor battery health, and handle charging cycles completely offline.

### BSH D-Bus Adapter (Appliance Monitor)
* **What it is:** A non-intrusive, read-only telemetry tap for Bosch and Siemens home appliances.
* **Technical Architecture:** Taps physically into the internal 3-wire serial communication bus found inside Bosch/Siemens (BSH) machines. The ESP32 passively sniffs packets without sending any signals on the bus, decoding the serial stream using JSON configuration profiles.
* **Standout Details:**
  * **Physical Interface:** 3-wire internal bus (passive, read-only configuration).
  * **Decoders/Protocols:** JSON-defined frame translation; outputs to MQTT, REST APIs, WebSockets, and native Home Assistant entities.
  * **Software Tool:** Includes an embedded live bus monitoring tool for identifying new commands and telemetry keys.
* **Why Makers Care:** Tapping home appliances usually risks frying expensive controller boards. A purely passive, read-only hardware sniffer safely surfaces deep machine status (cycle progress, sensor states) without voiding system behaviors or risking bus interference.

### Somfy IO Bridge
* **What it is:** A local, vendor-cloud-free controller for Somfy IO motorized roller shutters.
* **Technical Architecture:** Emulates Somfy remote controls at the radio layer using an SX1276 LoRa transceiver driven by an ESP32. It pairs with motorized shutters as a virtual remote via local configuration files.
* **Standout Details:**
  * **Hardware:** LilyGO TTGO T3 LoRa32 module featuring an onboard Semtech SX1276 radio.
  * **Software:** ESPHome firmware configured via local YAML.
  * **Operational Modes:**
    * *One-Way Mode:* Preserves operation of all existing physical hardware remotes.
    * *Two-Way Mode:* Alters pairing behavior to receive real-time, bidirectional shutter position feedback.
* **Why Makers Care:** Bypasses expensive, cloud-dependent Somfy hubs (TaHoma or Connexoon), keeping motorized blind and shutter controls fully local, fast, and resilient to internet outages.

### Family-Friendly Home Assistant Dashboard
* **What it is:** An opinionated design and software implementation guide for making a dedicated wall-mounted smart-home tablet display on a Raspberry Pi.
* **Technical Architecture:** Uses a Raspberry Pi running Home Assistant paired with a display. The front end runs Home Assistant’s "Kiosk Mode" extension to strip away administrative navigation, menus, and sidebars.
* **Standout Details:**
  * **Platform:** Raspberry Pi; Home Assistant; Kiosk Mode plugin.
  * **Layout Focus:** Centralized single-view controls for lights, climate/thermostats, weather, media distribution, and standard household actions.
* **Why Makers Care:** Solves the classic "smart home UX" hurdle: non-technical household members are often frustrated by sprawling, nested, administrative Home Assistant interfaces.

### PVbrain V2
* **What it is:** An industrial-grade, multi-protocol solar and battery energy storage management hardware controller.
* **Technical Architecture:** An ESP32-S3-powered carrier board loaded with physical transceivers that talks simultaneously to mismatched solar equipment, reading their registers and piping everything back to Home Assistant via ESPHome over local Wi-Fi.
* **Standout Details:**
  * **Processor:** ESP32-S3.
  * **Hardware Interfaces:** CAN bus, RS485/Modbus, Victron VE.Direct, hardware UART serial, optocoupled inputs/outputs, I2C, and SPI.
  * **Software:** ESPHome-based integration with Home Assistant.
* **Why Makers Care:** Home solar and battery storage systems are notoriously fragmented: an inverter uses Modbus, a battery uses CAN, and an energy meter uses VE.Direct. This single board handles physical and protocol translation for all of them at once.

---

## 6. Raspberry Pi

### picframe3
* **What it is:** A turnkey digital photo frame image built for modern Raspberry Pi hardware.
* **Technical Architecture:** Built on top of a lean 64-bit Raspberry Pi OS Lite image. It runs an automated single-command installation pipeline, boots immediately into an active photo playback engine, and hosts a local lightweight web interface for adjustments.
* **Standout Details:**
  * **Hardware:** Raspberry Pi 4, Pi 400, or Pi 5 driving a wall-mounted panel.
  * **OS:** 64-bit Raspberry Pi OS Lite.
  * **Management:** Phone-friendly browser interface; multiple methods for receiving incoming photo uploads.
* **Why Makers Care:** Avoids heavy, bloated desktop distributions and complex manual software setups to deliver a fast-booting, appliance-like picture frame that non-technical users can upload photos to.

### PicoD64
* **What it is:** A cycle-accurate Commodore 1541 5.25" floppy drive emulator implemented on the new RP2350 platform.
* **Technical Architecture:** Emulates the drive’s MOS 6502 internal CPU, dual 6522 Versatile Interface Adapters (VIAs), Commodore serial IEC bus timing, and low-level Group Coded Recording (GCR) magnetic track encoding inside a single microcontroller.
* **Standout Details:**
  * **Hardware Platform:** Raspberry Pi Pico 2 (RP2350 microcontroller) paired with a 3D-printed enclosure.
  * **Features:** Mounts and reads standard `.D64` disk image files, supports on-screen directory browsing from the Commodore 64, and handles genuine bidirectional write operations.
  * **Compatibility:** Matches strict drive-timing constraints required by proprietary fast-loaders and demoscene software (within documented format limits).
* **Why Makers Care:** The Commodore 1541 was actually a full computer unto itself with its own onboard 6502 processor and internal clocking. Many emulators fail on fast loaders because they only emulate file transfers, not the drive hardware itself. PicoD64 delivers cycle-accurate drive hardware emulation for the cost of a Pico 2.

### pico_spdif_rx
* **What it is:** An open-source RP2040/RP2350 library for capturing and decoding digital S/PDIF audio into standard I2S.
* **Technical Architecture:** Uses the Raspberry Pi Pico’s programmable I/O (PIO) state machines to sample the incoming S/PDIF bitstream, decode the biphase mark code, recover the clock, automatically detect input sampling rates, and convert the digital audio into aligned 32-bit samples pushed out over an I2S bus.
* **Standout Details:**
  * **Core Tech:** Hardware state machines run entirely via PIO.
  * **Support:** Works on both Raspberry Pi Pico (RP2040) and Pico 2 (RP2350), with supported sample rates varying based on the chip generation.
  * **Data Output:** 32-bit decoded stereo I2S samples.
* **Why Makers Care:** S/PDIF receivers usually demand dedicated external interface receiver chips (like the WM8804 or DIR9001). This library handles the high-frequency digital reception entirely inside software-defined PIO blocks, saving cost, PCB traces, and board space on custom DACs or headphone amplifiers.

### GT7 Telemetry Station (gt7-datalogger)
* **What it is:** A real-time data logger and telemetry visualization dashboard for Sony's *Gran Turismo 7*.
* **Technical Architecture:** Intercepts, decrypts, and unpacks the encrypted UDP packets broadcast by the game console over the local network. It pushes raw lap and mechanical states into a local SQLite database while concurrently serving live data out over WebSockets to a web dashboard.
* **Standout Details:**
  * **Host:** Raspberry Pi (deployable natively or via Docker).
  * **Protocols/Storage:** Decrypted UDP datagram reception, SQLite time-series storage, WebSocket live broadcast.
  * **Features:** Live lap comparison, corner-by-corner coaching metrics, fuel usage/consumption planning, replayable lap analysis, and track map traces.
* **Why Makers Care:** Demonstrates how to turn encrypted console game network traffic into an actionable racing-sim telemetry platform using an everyday Raspberry Pi.

---

## 7. Robotics

### 15-Servo Walking Microduck
* **What it is:** A 3D-printed, duck-inspired dynamic multi-pedal robot capable of walking, rolling, hopping, and performing dynamic handstands.
* **Technical Architecture:** Employs an array of 15 serial bus servos driven by custom bus-distribution PCBs. The high-level kinematics, path planning, and wireless communications are managed by an onboard Radxa single-board computer running a specialized operating system image.
* **Standout Details:**
  * **Actuators:** 15 Feetech HD-1910 bus servos.
  * **Compute:** Radxa ZERO 3W single-board computer.
  * **Hardware Stack:** 3D-printed articulated body, custom servo bus distribution boards.
  * **Software Stack:** Turnkey flashable OS image, paired remote-controller support, and a browser-based motion-tuning and control console.
* **Why Makers Care:** Dynamic multi-servo balance and complex gait kinematics (including handstands and rolling recoveries) are usually limited to high-budget quadrupeds. The Microduck makes dynamic non-traditional robotics approachable through an open mechanical design and an SBC-driven stack.

### HyperLine (WRO 2026 Future Engineers V4.1)
* **What it is:** The complete, fully open-source design of the autonomous vehicle that took 5th place at the 2026 World Robot Olympiad (WRO) World Finals.
* **Technical Architecture:** Uses an Ackermann-style steering geometry with rear-wheel drive. The structural backbone is an active PCB chassis that integrates power and signal traces directly into the structural frame, minimizing separate wiring harnesses.
* **Standout Details:**
  * **Kinematics:** Front-wheel Ackermann steering, rear-wheel drive.
  * **Chassis:** Structural PCB frame.
  * **Sensor Suite:** Computer vision camera module, multi-zone distance/ranging sensors, and an Inertial Measurement Unit (IMU).
  * **Documentation:** Covers the complete engineering evolution across design iterations, testing logs, and mechanical changes.
* **Why Makers Care:** Competitive autonomous robotics documentation is rarely this open. HyperLine publishes the precise mechanical, sensor, and PCB integration choices that earned a top-5 world ranking.

### Project Caribou
* **What it is:** An industrial, open-source heavy-lift electric hexacopter designed for severe payloads.
* **Technical Architecture:** Built around a 6-rotor propulsion array capable of an approximate 200 kg maximum takeoff weight (MTOW). It runs an industrial-voltage electrical bus distributed through high-voltage modular structural arms.
* **Standout Details:**
  * **Electrical Bus:** 60 V to 100 V DC high-voltage power system.
  * **Scale:** Target MTOW of ~200 kg (~440 lbs) across six motor pods.
  * **Mechanical:** Modular structural arm assemblies designed for field maintenance.
  * **Repository Deliverables:** Complete CAD packages, custom PCB files, flight controller parameters, motor drive configs, full bills of materials (BOM), and physical flight test logs.
* **Why Makers Care:** Large-scale commercial heavy-lift drones are strictly proprietary, closed platforms. Project Caribou gives developers, researchers, and advanced makers transparent access to the high-voltage schematics, structural requirements, and flight settings necessary to lift 200 kg.

---

## 8. Recommended Reads & Bench Tools

* **ESP32 Motion Snake Game:** An end-to-end Arduino tutorial pairing an ESP32 with an MPU6050 6-axis IMU and an I2C OLED screen to create a tilt-controlled classic snake game.
* **Tindie Blog:** Articles covering independent hardware commerce, maker stories, and emerging community electronics releases.
* **Circuit Cellar:** Long-running technical print and digital magazine covering professional embedded systems and microcontroller design since 1988.
* **USB-C Pinout Tool:** A free, web-based reference sheet detailing the pin configuration, power delivery resistors, and signal routing for USB Type-C connectors (part of a suite of 19 free bench tools).