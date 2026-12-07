This research brief covers all 22 hardware builds and technical projects featured in *TinkerNews #65*.

---

# TinkerNews #65 Episode Brief

---

## 1. Raspberry Pi Builds & Tools

### Reclaimed Speaker Raspberry Pi Internet Radio
* **What it is:** A standalone, desktop internet radio housed in a custom walnut enclosure, designed to play a favorite station without needing a smartphone, companion app, or Bluetooth pairing.
* **How it works technically:** A Raspberry Pi Zero 2 W pulls audio streams directly over Wi-Fi. It interfaces with tactile hardware controls for station and playback management, outputs track/stream data to a Vacuum Fluorescent Display (VFD), and drives a salvaged speaker driver using custom software written in Rust.
* **Standout details:** 
  * SBC: Raspberry Pi Zero 2 W.
  * Display: Vacuum Fluorescent Display (VFD).
  * Audio transducer: Reclaimed/salvaged speaker driver.
  * Controls: Physical tactile buttons/switches.
  * Software: Custom Rust application.
  * Fabrication: Full multi-disciplinary workflow including CAD, functional prototyping, woodworking, and electronics assembly.
* **Why makers care:** Demonstrates how to build a dedicated, network-connected appliance from scratch, pairing modern systems programming (Rust) with salvaged analog parts and fine woodworking to avoid app-reliant smart speakers.

### CircuitMuse: Desktop Workbench for Raspberry Pi Circuits
* **What it is:** An all-in-one local desktop application designed for designing, simulating, testing, and preparing Raspberry Pi and RP2040 hardware projects.
* **How it works technically:** Combines schematic circuit drawing, embedded firmware editing, circuit simulation, measurements, design-rule/wiring checking, and KiCad manufacturing export into a single offline desktop interface. 
* **Standout details:**
  * RP2040 simulation: Supports Raspberry Pi Pico and Pico W.
  * Linux SBC simulation: Uses QEMU to emulate the Raspberry Pi 3B, 4B, and 5.
  * Hardware verification: Automated wiring error detection.
  * Export: Generates native KiCad files for PCB fabrication.
* **Why makers care:** Eliminates the fragmented toolchain typical of Raspberry Pi development. Makers can simulate dual-core microcontrollers (RP2040) alongside full Linux single-board computers (Pi 3/4/5) on their desktop before buying components or spinning boards.

### 100 × 50 mm Pico Prototyping Carrier
* **What it is:** A 100 × 50 mm prototyping carrier board designed to transition Raspberry Pi Pico circuits from fragile breadboards into rigid enclosures.
* **How it works technically:** Accepts a Raspberry Pi Pico via a dedicated female socket, allowing the microcontroller to be removed at will. It provides duplicated breakouts for every pin, a permanent through-hole soldering area, and mechanical mounting points.
* **Standout details:**
  * Dimensions: 100 × 50 mm.
  * Pitch: Standard 0.1-inch (2.54 mm) prototyping grid.
  * Mechanical: Dedicated M3 corner mounting holes.
  * Connectivity: Socketed Pico connection with duplicated, labeled I/O pin breakouts.
* **Why makers care:** Breadboards frequently fail due to loose jumper wires and a lack of secure mounting. This carrier bridges the gap between early breadboard experiments and custom PCB design, providing a stable, enclosure-ready mounting platform.

---

## 2. DIY Electronics

### Flat-Panel Exciter Speaker
* **What it is:** A low-profile, distributed-mode flat-panel loudspeaker built using an acoustic exciter attached to a foam sheet.
* **How it works technically:** Instead of using a traditional conical speaker cone, an electrodynamic exciter is bonded directly to a lightweight polystyrene panel, turning the entire surface of the sheet into an acoustic radiator.
* **Standout details:**
  * Transducer: 8-watt audio exciter.
  * Radiating medium: Polystyrene sheet.
  * Acoustic characteristics: Strong transient response on percussion and clear high/upper frequencies; exhibits sharp low-end roll-off (minimal deep bass).
  * Optimization variables: Evaluated panel surface area, material composition, edge-mounting mechanical boundaries, and exciter placement coordinates.
* **Why makers care:** Provides an alternative to conventional boxed loudspeakers, ideal for flat, hidden wall installations, desktop speakers, or dedicated mid-to-high frequency drivers.

### Kachi Button: Three-Key USB Clicker
* **What it is:** A custom-built, three-key USB desktop macropad used to fire preset text strings and system keyboard shortcuts.
* **How it works technically:** Three mechanical switches interface with a custom printed circuit board that enumerates over USB-C to execute macro functions upon actuation.
* **Standout details:**
  * Interface: USB-C.
  * Inputs: 3 mechanical keyboard switches.
  * Enclosure: Two-piece 3D-printed housing with 3D-printed keycaps.
  * Design status: Open-hardware design preview with printable files and an unpopulated bill of materials (BOM).
* **Why makers care:** A compact, accessible reference project for makers learning how to design ultra-small custom USB human interface devices (HIDs) with fully 3D-printed outer assemblies.

### 32-Byte Magnetic Core USB External Hard Drive
* **What it is:** A functional USB external storage device that stores data inside a hand-woven core memory matrix.
* **How it works technically:** A Raspberry Pi Pico runs custom USB mass-storage class firmware. When a host computer writes text files to the drive, the Pico translates the characters into bit patterns and magnetizes individual ferrite rings. Read/write states are simultaneously visualized in real time on an integrated LED matrix.
* **Standout details:**
  * Storage capacity: 32 bytes (256 bits).
  * Storage architecture: Hand-strung 16 × 16 grid of magnetic ferrite cores.
  * Microcontroller: Raspberry Pi Pico (RP2040).
  * Feedback: Integrated LED matrix showing magnetic bit states.
  * Protocol: Standard USB mass storage.
* **Why makers care:** A working demonstration of mid-century non-volatile computing memory interfaced directly with modern USB host controllers, serving as a masterclass in magnetic memory physics and firmware design.

---

## 3. ESP32

### ESP32-S3 Voice Synthesis with MAX98357A
* **What it is:** A hardware and software recipe for adding text-to-speech (TTS) and audio output to an ESP32-S3 without requiring an external digital-to-analog converter (DAC).
* **How it works technically:** The ESP32-S3 streams digital audio data over an I2S bus directly to a Maxim MAX98357A Class-D amplifier module, which decodes the digital signal and drives an analog speaker directly. The software connects to Wi-Fi to fetch and stream TTS audio via the ESP32-audioI2S library.
* **Standout details:**
  * Controller: ESP32-S3.
  * Audio amplifier: MAX98357A I2S digital mono amplifier breakout board.
  * Speaker compatibility: 4-ohm to 8-ohm drivers.
  * Verification protocol: 500 Hz synthetic test tone for low-level bus and wiring verification.
  * Software: ESP32-audioI2S library handling network audio streaming and I2S communications.
* **Why makers care:** Eliminates the noise, low dynamic range, and PCB layout issues associated with microcontrollers' internal analog DACs or PWM audio, offering a clean, plug-and-play digital audio pipeline for IoT devices.

### ESP32 AirPlay 2 Multi-Node Surround System
* **What it is:** An open-source, multi-channel surround sound system built out of distributed, networked ESP32 microcontrollers.
* **How it works technically:** One central ESP32 functions as a wireless "Streamer" node, ingesting Apple AirPlay 2 network audio and multicasting synchronized, time-aligned streams to multiple satellite ESP32 boards, each powering an individual surround speaker.
* **Standout details:**
  * Architecture: Single Streamer ESP32 node with multiple peripheral ESP32 audio receiver nodes.
  * Protocol: Apple AirPlay 2.
  * Audio DSP features: Synchronized multi-channel playback, bass management, acoustic room impulse response measurements, and per-channel speaker delay/timing compensation.
  * User interface: Local browser-based configuration dashboard, non-volatile parameter storage, and over-the-air (OTA) firmware update capabilities.
* **Why makers care:** Multi-room and multi-channel synchronized audio is notoriously difficult to achieve due to network jitter and clock drift. This project runs complex timing compensation and room correction algorithms directly on low-cost microcontrollers.

### ParolOra: ESP32 Italian Word Clock
* **What it is:** A typographic wall/desk clock that spells out the current time in words using the Italian language, updating every five minutes.
* **How it works technically:** A standard ESP32 retrieves accurate network time via Wi-Fi and evaluates Italian linguistic rules to select the appropriate words (e.g., lighting up "È L'UNA MENO DIECI" at 12:50). It then drives a sequential data line connected to 110 individually addressable RGBW LEDs seated behind a laser-cut or 3D-printed letter mask.
* **Standout details:**
  * Controller: Classic 30-pin ESP32 development board.
  * Illumination: 110 SK6812 RGBW addressable LEDs.
  * Display layout: 10 rows by 11 columns character matrix.
  * Time resolution: 5-minute quantized increments.
  * Connectivity: Wi-Fi NTP time synchronization.
  * Housing: Custom 3D-printed enclosure.
* **Why makers care:** Demonstrates how to map complex natural language parsing and grammar rules onto a physical LED matrix, while highlighting the use of SK6812 RGBW LEDs (which include a dedicated white phosphor channel) for clean, readable typographic displays.

### rf-scope-p4-c5: ESP32-P4 Software-Defined Radio
* **What it is:** A standalone software-defined radio (SDR) spectrum analyzer and receiver station powered directly by an ESP32-P4 microcontroller.
* **How it works technically:** The ESP32-P4 interfaces with an external Nooelec RTL-SDR receiver over its high-speed peripheral bus, processing raw RF I/Q samples to perform real-time Fast Fourier Transform (FFT) spectrum calculations, analog signal demodulation, and digital data decoding without relying on a PC.
* **Standout details:**
  * Processing unit: ESP32-P4 processor paired with an integrated touchscreen display.
  * RF hardware: External Nooelec RTL-SDR USB tuner.
  * Software features: Analog audio demodulation, digital packet decoding, waterfall/spectrum analysis, and an embedded AI-agent interface.
  * Mechanics: Printable custom benchtop enclosure.
* **Why makers care:** SDR signal processing is traditionally compute-intensive, requiring desktop processors or Raspberry Pi-class single-board computers. This project demonstrates the raw DSP, memory bandwidth, and display-driving capabilities of Espressif’s new P4 silicon.

### METAR Mini: Pocket Airport Weather Display
* **What it is:** A compact, dedicated desktop aviation terminal that displays current decoded METAR (Meteorological Aerodrome Report) conditions for pilots and aviation enthusiasts.
* **How it works technically:** An ESP32 integrated touchscreen connects to Wi-Fi, queries aviation weather servers, parses raw METAR text for up to 20 configured airports, calculates which runway is favored based on current wind vectors, and applies standard aviation flight category color-coding (e.g., VFR, IFR).
* **Standout details:**
  * Hardware: "Cheap Yellow Display" (CYD) ESP32 development board with integrated touchscreen.
  * Capacity: Tracks and cycles through up to 20 user-specified airport codes.
  * Algorithmic features: Decodes raw meteorological data and calculates favored runway headings.
  * Housing: Custom 3D-printed desktop case.
* **Why makers care:** A great example of using low-cost off-the-shelf integrated display boards (CYD) to create single-purpose, highly reliable appliance displays that pull and parse specialized domain-specific web data.

### SquachWatch-CYD: $15 Wireless Signature Detector
* **What it is:** A portable, standalone wireless network monitor and signals-intelligence tool that alerts users when specific Wi-Fi or Bluetooth devices appear nearby.
* **How it works technically:** Puts the ESP32 radio into promiscuous/listening mode to continuously scan Wi-Fi packets and Bluetooth Low Energy (BLE) advertisements. It checks broadcasted network names, MAC/hardware identifiers, service UUIDs, and protocol payload fields against a signature database, logging hits and raising confidence-weighted alerts.
* **Standout details:**
  * Base hardware: $15 "Cheap Yellow Display" (CYD) ESP32 touchscreen module.
  * Logging: Writes detection events to internal flash memory or an external microSD card.
  * Software modes: Three selectable interface layouts (casual monitoring, desk station, and detailed packet examination).
  * Detection engine: Includes signature-matching logic with false-positive limits.
* **Why makers care:** Delivers functional wireless surveillance and RF auditing capabilities at an accessible price point ($15), serving as a practical reference for building packet-sniffing and passive telemetry applications on Espressif hardware.

### ESP32-S3-BOX-3 Home Assistant Voice Assistant
* **What it is:** A dedicated, fully hackable smart home desktop voice terminal featuring dynamic touchscreen graphics and animated companion faces.
* **How it works technically:** Built on the Espressif ESP32-S3-BOX-3 development kit, the device connects to Home Assistant via ESPHome. It features full-duplex audio processing with continuous acoustic barge-in support, allowing users to interrupt the assistant while it speaks. The local UI runs on the Light and Versatile Graphics Library (LVGL).
* **Standout details:**
  * Hardware: ESP32-S3-BOX-3 development kit (integrated display, microphone array, audio codec).
  * Software stack: ESPHome framework configured via YAML, rendering through LVGL.
  * Audio capabilities: Full-duplex echo-canceling audio supporting speech barge-in.
  * UI elements: Dynamic timers, connected entity toggle switches, and custom animated characters.
  * Hardware constraints: Significant SPI flash memory consumption due to large LVGL image assets, custom screens, and animations; fully dependent on a local Home Assistant server.
* **Why makers care:** Provides an open-source alternative to proprietary smart speakers (like Amazon Echo or Google Nest), leveraging YAML-based configuration to deliver a customized, privacy-respecting voice and touch terminal.

---

## 4. IoT & Home Automation

### Homescape: Live 3D Dollhouse for Home Assistant
* **What it is:** A browser-based user interface for Home Assistant that visualizes an entire home as an interactive, real-time 3D dollhouse model.
* **How it works technically:** Renders an interactive 3D floor plan locally within any standard web browser. Real-time state updates from Home Assistant's entity registry drive 3D visual assets: virtual light fixtures illuminate rooms based on smart bulb states, digital doors physically open and close with contact sensors, and outdoor meteorological sensors alter the environmental skybox and weather effects.
* **Standout details:**
  * Architecture: 100% local, client-side browser execution.
  * Integrations: Direct entity binding to Home Assistant events (lights, binary contact sensors, occupancy sensors, weather states).
  * Customization: Built-in real-time floor plan modeling and object-binding engine.
* **Why makers care:** Replaces traditional, static 2D dashboards with a dynamic digital-twin representation of a living space without transmitting CAD or behavioral data to third-party cloud platforms.

### GarminHomeAssistant: Smart Home Watch Dashboard
* **What it is:** A dedicated smartwatch control client that allows users to monitor and actuate Home Assistant devices directly from a Garmin wearable.
* **How it works technically:** A lightweight Connect IQ application installed on the watch loads a menu structure defined in a hosted JSON configuration file. When a user navigates the menu or presses a button, the watch sends direct API calls to the Home Assistant REST API via the user's local network or remote proxy.
* **Standout details:**
  * Host platform: Garmin Connect IQ.
  * Data transport: Home Assistant REST API.
  * Configuration: Declarative JSON menu structure defining layouts and entity targets.
  * Supported functions: Triggering scenes, cycling switches, adjusting target thermostat values, and querying arbitrary sensor telemetry.
  * Setup requirement: Demands precise network/routing configuration to establish reliable smartwatch-to-instance communication.
* **Why makers care:** Bridges the gap between specialized, low-power sports watches and home automation platforms, granting instant access to household controls during workouts or daily tasks without requiring a phone.

### Bermuda: BLE Room-Level Presence Tracking
* **What it is:** A multi-receiver Bluetooth Low Energy (BLE) indoor positioning system that provides room-by-room presence detection within Home Assistant.
* **How it works technically:** Leverages distributed ESP32 microcontrollers and Shelly smart relays scattered throughout a building as remote BLE proxies. As mobile devices (smartphones, fitness bands, smartwatches, tracking tags) broadcast advertisements, Bermuda aggregates the Received Signal Strength Indication (RSSI) from each proxy node and calculates distance estimates, populating room presence entities.
* **Standout details:**
  * Proxy nodes: Distributed ESP32 boards and Shelly IoT relays running BLE proxy firmware.
  * Tracked targets: Smartphones, smartwatches, BLE beacons, and peripheral sensors.
  * Output entities: Dynamically generates `area`, `distance`, and `device_tracker` states inside Home Assistant.
  * Physical constraints: Relies on algorithmic RSSI path-loss approximation, which is subject to physical attenuation and reflection from interior walls and furniture placement.
* **Why makers care:** Room-level presence tracking traditionally requires expensive, proprietary ultra-wideband (UWB) anchors or high-maintenance multi-sensors. Bermuda implements this functionality entirely in software using existing smart home relays and microcontrollers.

### Raspberry Pi Health Dashboard Card
* **What it is:** A specialized diagnostic monitoring card for Home Assistant designed to safeguard single-board computers (SBCs) running as dedicated 24/7 automation servers.
* **How it works technically:** Queries local system metrics to surface critical operating parameters—including core processor temperature, volatile memory (RAM) allocation, disk storage consumption, and hardware power bus status (such as under-voltage flags).
* **Standout details:**
  * Metric tracking: Real-time CPU core temperature, RAM usage, storage volume overhead, and power-rail stability flags.
  * Sensor discovery: Automatic detection and binding of available system-level health sensors.
  * Diagnostic support: Maps detected abnormalities to physical hardware failure modes (e.g., inadequate power supplies, insufficient cooling, or failing storage media).
* **Why makers care:** Raspberry Pis deployed as headless servers often suffer silent performance degradation or catastrophic SD card corruption due to undervoltage, power spikes, or thermal throttling. This card alerts users to hardware faults before data loss occurs.

### Fermax Video Intercom Home Assistant Integration
* **What it is:** A custom software integration (`fermax-blue-hass`) that bridges commercial Fermax video intercom systems directly into Home Assistant.
* **How it works technically:** Connects to Fermax's official cloud backend and leverages Google Firebase Cloud Messaging (FCM) notifications to intercept incoming doorbell rings. It initiates low-latency WebRTC streams to deliver live video feeds and full-duplex talk-back audio to Home Assistant dashboards, while offering software actuators to trigger door strike relays remotely.
* **Standout details:**
  * Media protocol: Bidirectional WebRTC live video and talk-back audio.
  * Notification layer: Firebase Cloud Messaging integration.
  * Cloud connectivity: Authenticates with Fermax Blue cloud services.
  * Supported features: Remote electric door release, incoming call event handling, doorbell notifications, video recording, and still photo capture.
* **Why makers care:** Commercial multi-tenant or residential video intercoms are notoriously locked down. This integration incorporates closed, proprietary intercom hardware into open smart home setups, enabling automated door access and live camera feeds without relying on the vendor's mobile app.

---

## 5. Robotics

### Surgical LLM Policy Repair for Robotics
* **What it is:** An experimental robotics machine learning project investigating whether large language models (LLMs) can repair malfunctioning robot control policies by modifying a tiny fraction of their internal weights.
* **How it works technically:** When an autonomous robot policy fails to execute an unfamiliar language instruction, an LLM analyzes the failure and selectively edits exactly 65 rows inside the robot network's token-embedding layer. The system tests the adjusted policy across paired simulation runs to verify whether the instruction is successfully executed without retraining the entire model.
* **Standout details:**
  * Modification scope: Exactly 65 token-embedding weight rows altered.
  * Verification methodology: Paired simulation rollouts, execution transcript logs, and automated audit scripts.
  * Empirical outcome: Successfully achieved instruction-following repair for targeted linguistic prompts; broader algorithmic searches failed to yield general robustness improvements across unrelated tasks.
* **Why makers care:** Retraining robotics foundation models is computationally expensive. This research demonstrates the possibilities—and current limitations—of performing surgical, low-cost weight edits to patch robotic behavior without full retraining cycles.

### PincOpen Tactaxis: Hall-Effect Touch-Sensing Gripper
* **What it is:** An open-source, force-sensitive robotic end-effector capable of measuring both normal and shear forces on handled objects.
* **How it works technically:** Mounts two custom Tactaxis magnetic sensors into the fingertips of a 3D-printed two-finger parallel gripper. When the gripper touches or slips against an object, internal magnetic fields deflect, and integrated Hall-effect arrays register the deformation. An ESP32-S3 reads the multi-axis force vectors and streams the data into a Robot Operating System 2 (ROS 2) environment for closed-loop grasp adjustment.
* **Standout details:**
  * Mechanical base: Two-finger PincOpen parallel gripper mechanism.
  * Sensing elements: Fingertip-mounted Tactaxis Hall-effect tactile sensors.
  * Forces tracked: Multi-axis resolution detecting both pressing (normal) and lateral (shear/slip) forces.
  * Microcontroller: ESP32-S3.
  * Software framework: ROS 2 drivers, embedded C/C++ firmware, and Python data analysis/calibration packages.
* **Why makers care:** Advanced tactile and slip sensing is usually cost-prohibitive for hobbyist and academic robotics labs. This project provides an open-hardware, 3D-printable solution that brings multi-axis tactile feedback within reach of desktop robotic arms.

### AURIX TC264D Autonomous Competition Car
* **What it is:** A competition-grade autonomous racing vehicle platform featuring a custom-designed integrated mainboard, high-speed vision processing, and dual-core real-time task scheduling.
* **How it works technically:** An automotive-grade Infineon AURIX TC264D dual-core microcontroller coordinates vehicle operations. Core 0 and Core 1 split duties between low-level hardware control and high-speed sensor ingestion: the board captures real-time track imagery from an MT9V03X global shutter camera and telemetry from an IMU660RC inertial sensor to execute on-chip edge-detection, trajectory planning, steering servo control, and closed-loop motor drive algorithms.
* **Standout details:**
  * Microcontroller: Infineon AURIX TC264D (dual-core 32-bit automotive MCU).
  * Vision: MT9V03X global-shutter CMOS camera sensor.
  * Inertial sensing: IMU660RC 6-axis motion tracking sensor.
  * PCB design: Custom integrated main drive controller board engineered in LCEDA (EasyEDA).
  * Firmware architecture: Dual-core RTOS task scheduling, embedded computer vision pipelines, and closed-loop steering/throttle control loops.
* **Why makers care:** High-speed autonomous racing requires deterministic, hard real-time performance that Linux single-board computers often struggle to provide. This project provides an open-source reference for automotive-grade dual-core MCUs, complete with production-ready EDA schematics and low-level firmware.

---

## 6. Recommended Reads & Bench Tools

### Motion-Controlled ESP32 Snake Game
* **What it is:** A physical arcade game running the classic Snake game, controlled by tilting the hardware rather than pressing directional buttons.
* **How it works technically:** An MPU6050 six-axis Inertial Measurement Unit (IMU) samples physical tilt angles and feeds directional vectors to an ESP32, which calculates game physics and renders the graphics onto an attached OLED micro-display using an Arduino sketch.
* **Standout details:**
  * Controller: ESP32.
  * Sensor: MPU6050 accelerometer/gyroscope.
  * Display: I2C/SPI OLED display.
  * Software: Arduino sketch.
* **Why makers care:** A classic entry-level embedded systems build that demonstrates how to interface I2C sensors, sample inertial data, and update framebuffers on an OLED display in real time.

### Community Bench Tools
* **Raspberry Pi Pico Pinout Tool:** One of 19 free, no-registration-required reference utilities provided by *TinkerNews* to help makers map GPIO pins, ADC channels, and communication buses when prototyping RP2040 circuits.