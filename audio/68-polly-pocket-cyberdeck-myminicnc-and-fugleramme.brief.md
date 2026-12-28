# Maker Podcast Episode Brief: TinkerNews #68

---

## 1. DIY Electronics

### RCA 1802 Code-Free Animated Face Card
* **What it is:** A novelty animated face card driven by a vintage RCA 1802 microprocessor that runs without any stored software.
* **How it works:** Rather than executing instructions from a ROM or flash memory, the 1802 uses floating electrical noise combined with a slow oscillator. The processor's bus signals are tapped directly to switch LEDs that animate the facial features.
* **Standout Technical Details:** 
  * Processor: Vintage RCA 1802.
  * No code/firmware used.
  * Controls discrete LEDs for eyebrows, eyes, and mouth.
  * Build variations include both basic and deluxe circuit topologies.
  * Requires attention to LED voltage limits and battery selection.
* **Why makers care:** It offers a radical, hardware-only way to explore vintage silicon architectures, repurposing an early microprocessor into a chaotic, pseudorandom state generator without writing a line of code.

### Low-Cost ESP32 Fire-Truck Sound Synthesizer
* **What it is:** An inexpensive real-time emergency audio synthesizer capable of modeling classic siren sounds.
* **How it works:** An ESP32-S2 Mini generates digital audio streams synthesized in real time, routing the output over an I2S digital audio bus to a dedicated amplifier driving a speaker (or high-output horn speaker).
* **Standout Technical Details:**
  * MCU: ESP32-S2 Mini.
  * Audio Amp / DAC: MAX98357A (I2S digital input).
  * Audio Models: Real-time modeling of a Federal Q2-style electromechanical siren, an electronic wail, and an air horn.
  * Peripherals: Independent control inputs, OLED display for status, optional lighting control.
  * Features simultaneous audio track playback.
* **Why makers care:** High-power sound effects usually rely on pre-recorded PCM samples triggered sequentially. This project provides true low-cost, simultaneous real-time mathematical synthesis over I2S on budget microcontroller hardware.

### Groovehog: Browser-Audio Controller Bridge
* **What it is:** A hybrid hardware-software music performance system connecting physical macro-controllers to a browser-based sound generator.
* **How it works:** Dedicated input boards send musical events over a custom protocol into a host computer browser, where the Web Audio API renders instruments dynamically in real time.
* **Standout Technical Details:**
  * Hardware: Adafruit Feather and NeoKey hardware.
  * Architecture: Custom event protocol bridging physical controllers to the browser's Web Audio API.
  * Platform Capabilities: Dynamic on-the-fly instrument re-assignment, recording, sequence composition, standard MIDI input, and support for arbitrary custom input devices.
* **Why makers care:** It eliminates the need for expensive native DAWs or complex onboard synthesizer hardware on the microcontrollers, leveraging modern Web Audio for rapid-prototyping custom physical musical interfaces.

### In-Browser STM32 Bare-Metal IDE
* **What it is:** A zero-install, complete in-browser software development environment for bare-metal STM32 microcontrollers.
* **How it works:** Compiles C/C++ firmware locally inside the browser using WebAssembly against CMSIS headers, directly flashes the target STM32 over USB via WebUSB, and interfaces with on-chip debug hardware via live SWD.
* **Standout Technical Details:**
  * Core Technologies: WebAssembly (local client-side compilation), WebUSB (device communication), CMSIS firmware library support.
  * Capabilities: Compilation, device flashing, and live interactive SWD debugging.
  * Infrastructure: Completely client-side; operates without desktop cross-compilers, backend compilation servers, or local GDB installations.
* **Why makers care:** Drastically lowers the barrier to entry for STM32 bare-metal development by eliminating the traditional toolchain headache (setting up `arm-none-eabi-gcc`, OpenOCD, and GDB) on client machines.

### Glasgow Interface Explorer Rev C3
* **What it is:** An open-source, FPGA-powered digital hardware swiss-army-knife instrument for reverse engineering, debugging, and testing unknown interfaces.
* **How it works:** A host computer downloads purpose-built applets to an onboard FPGA, reconfiguring the hardware to match whatever bus or protocol is under test.
* **Standout Technical Details:**
  * Hardware: Reconfigurable FPGA core controlled via USB.
  * I/O: Two independent, voltage-adjustable I/O ports.
  * Features: Per-pin bidirectional level shifting, integrated real-time power measurement.
  * Protocols / Roles: Serial links, SPI/I2C flash reading/writing, hardware debug probing, custom protocol validation.
* **Why makers care:** It removes the need for multiple single-purpose tools (logic analyzers, FTDI breakout cables, flash programmers) by dynamically synthesizing custom bus interfaces and level-shifting hardware via FPGA applets.

### Cynthion USB Test Instrument
* **What it is:** A compact, 56.1 mm square open-source FPGA-based USB test and analysis platform.
* **How it works:** Sits inline between a USB host and a target USB device, using an FPGA and dedicated PHYs to intercept, modify, emulate, or record high-speed USB traffic.
* **Standout Technical Details:**
  * Dimensions: 56.1 mm × 56.1 mm.
  * Silicon: Lattice ECP5 FPGA paired with HyperRAM.
  * Connectivity: Three dedicated USB 2.0 High-Speed PHYs.
  * Operating Modes: High-speed packet sniffer/analyzer, USB host emulator, USB device emulator, USB power measurement tool, FPGA development platform.
* **Why makers care:** High-speed (480 Mbps) USB analysis tools are historically proprietary and cost thousands of dollars; Cynthion provides a fully open-source hardware/gateware platform for raw USB analysis and exploitation.

### OpenESC-30x30 4-in-1 FPV ESC
* **What it is:** A dense 30.5 mm square 4-in-1 electronic speed controller board for multirotor FPV drones.
* **How it works:** Consolidates four complete brushless motor drives onto a single board, sharing raw high-current battery input and current sensing, while running open-source AM32 firmware.
* **Standout Technical Details:**
  * Dimensions / Mounting: 30.5 mm × 30.5 mm.
  * Channel Architecture: 4 independent channels, each featuring its own microcontroller (MCU), dedicated gate driver, and three-phase MOSFET bridge.
  * Shared Hardware: Common battery bus rails and central current-measurement shunt.
  * Firmware: AM32.
* **Why makers care:** Provides a fully open hardware reference design for modern, high-power drone ESC design, offering an open alternative to proprietary commercial 4-in-1 speed controllers.

---

## 2. Arduino

### Bang & Olufsen Beo4 to MCL Arduino Nano Bridge
* **What it is:** A hardware interface adapter that brings vintage Bang & Olufsen multiroom audio hardware into additional rooms.
* **How it works:** An Arduino Nano samples IR signals from an original B&O IR transceiver, decodes the proprietary pulses, drives the legacy Master Control Link (MCL) bus, and switches local analog speakers via a relay.
* **Standout Technical Details:**
  * Processing: Arduino Nano.
  * Protocol / Signaling: Decodes 17-bit proprietary Bang & Olufsen IR transmissions from the original B&O IR Eye.
  * Hardware Control: MCL wired bus communication, onboard relay for switching local speakers.
  * Status: Revision 5 PCB layout designed and awaiting fabrication.
* **Why makers care:** High-end legacy audio gear typically uses closed, proprietary wired protocols (like MCL); this reverse-engineers the bus to preserve and expand vintage audio gear without replacing expensive hardware.

---

## 3. ESP32

### Round Gauge Car Dashboard
* **What it is:** A circular, vent-mounted digital automotive dashboard display combining live vehicle metrics and navigation.
* **How it works:** An ESP32-S3 drives a round touchscreen, receiving engine telemetry over OBD-II and geographic data over Bluetooth from an Android companion smartphone, then renders local offline maps and instruments.
* **Standout Technical Details:**
  * MCU / Display: ESP32-S3 paired with a round capacitive touchscreen.
  * Connectivity: Bluetooth connectivity to an Android smartphone; OBD-II bus integration.
  * Data Processing: Offline map rendering, drive logging to local storage, gauge generation, and real-time touch processing.
* **Why makers care:** Demonstrates how to push the graphics and storage limits of the ESP32-S3 by rendering offline vector/raster maps and real-time automotive bus data simultaneously on a non-rectangular display.

### BonoGPS Track-Day Lap Logger
* **What it is:** A low-cost, high-refresh-rate external GPS receiver designed for motorsport lap-timing smartphone applications.
* **How it works:** Interfaces an ESP32 with an industrial u-blox GNSS module, packaging high-precision positioning data and streaming it to standard timing apps over wireless links.
* **Standout Technical Details:**
  * MCU: ESP32.
  * GNSS: Configurable u-blox GPS module.
  * Refresh Rates: Configurable between 10 Hz (budget ~$30 build) and 25 Hz (high-performance ~$60 build).
  * Wireless Interfaces: Bluetooth Low Energy (BLE), Bluetooth Classic, and Wi-Fi.
* **Why makers care:** Mobile phone internal GPS updates at a slow 1 Hz—unusable for track-day telemetry. BonoGPS lets makers build a 10–25 Hz telemetry box for a fraction of the cost of commercial lap timers.

### FIELDLINK Battery-Powered LoRa GPS & Environmental Tracker
* **What it is:** An off-grid telemetry network for tracking location and environmental metrics outside cellular and Wi-Fi networks.
* **How it works:** Two battery-operated sensor nodes gather GPS and environmental readings, broadcasting them over LoRa. One node can act as an intermediate relay to extend range back to an ESP32-S3 gateway running a local web UI.
* **Standout Technical Details:**
  * Architecture: 2 remote nodes + 1 ESP32-S3 centralized gateway.
  * RF Protocol: LoRa (mesh/relay capable: node-to-node packet forwarding).
  * Gateway Software: FIELDLINK dashboard showing real-time mapping, geofencing, historical trends, sensor values, and RF signal strength (RSSI/SNR).
* **Why makers care:** Demonstrates an easy-to-deploy, zero-infrastructure sensor topology with single-hop relaying, enabling sensor logging and tracking in remote or disaster-response environments.

### ESP32-C5 Bridge for Odelic Smart Lighting
* **What it is:** A multi-protocol smart home translator bridge that brings proprietary Bluetooth-only light fixtures into standard IoT ecosystems.
* **How it works:** The ESP32-C5 connects to Odelic Connected Lighting fixtures over Bluetooth Low Energy, intercepts state and control packets, and maps them directly to open smart home protocols.
* **Standout Technical Details:**
  * Silicon: ESP32-C5.
  * Fixture Wireless: Bluetooth Low Energy (BLE).
  * Supported Northbound Protocols: MQTT, Zigbee, and Matter over Thread.
  * Capacity: Controls up to 10 fixtures concurrently across a single shared Bluetooth connection via a single lighting ID; reports true physical state feedback.
* **Why makers care:** It highlights the multi-radio capabilities of the ESP32-C5 (BLE + 802.15.4 for Thread/Zigbee), allowing makers to break closed, proprietary commercial BLE fixtures out of vendor lock-in.

### MyMiniCNC: 3D-Printed Desktop CNC Router
* **What it is:** A compact, four-axis desktop CNC router optimized for small-scale precision milling.
* **How it works:** A 3D-printed, low-backlash mechanical frame carries an ER11 spindle, driven by 4-axis stepper electronics running FluidNC firmware on an ESP32-S3 over Wi-Fi.
* **Standout Technical Details:**
  * Motion Controller: ESP32-S3 running FluidNC.
  * Mechanics: Custom 3D-printed low-backlash structural frame; ER11 spindle tooling.
  * Capabilities: 4-axis coordinated motion control; PCB isolation routing, engraving, precision drilling, small parts milling.
  * Software / Workflow: Dedicated CAM pipeline, configuration and streaming over Wi-Fi; built using standard workshop hand tools.
* **Why makers care:** Reduces the cost and machining requirements of building a functional, high-precision desktop milling machine capable of single-pass PCB isolation milling without custom cast or milled aluminum parts.

---

## 4. IoT

### ESP32 USB-to-NUT UPS Network Server
* **What it is:** A micro-power hardware bridge that converts USB-only Uninterruptible Power Supplies (UPS) into network-accessible devices.
* **How it works:** The ESP32 acts as a USB host directly connected to the UPS control port, translates the proprietary USB HID power data, and exposes a Network UPS Tools (NUT) server over TCP.
* **Standout Technical Details:**
  * Host Interface: Direct USB communication to the UPS.
  * Network Interface: Serves standard NUT protocol over TCP Port 3493; supports both Wi-Fi and Ethernet.
  * Integration: Home Assistant native integration and standard NUT client compatible.
  * Features: Bidirectional command support, automated low-battery shutdown triggering, diagnostic reporting, and auto-recovery.
* **Why makers care:** Eliminates the need to keep a 10–20W single-board computer (like a Raspberry Pi) or a full server running 24/7 just to bridge a basic USB battery backup to the local home automation network.

### Standalone Tuya Hub on ESP32-S3
* **What it is:** A fully self-contained smart home hub running directly on an ESP32-S3 module for managing Tuya ecosystem devices.
* **How it works:** The ESP32-S3 runs local firmware hosting a web server dashboard, persists device databases, and executes automation scenes while communicating with Tuya cloud endpoints over encrypted MQTT/HTTPS.
* **Standout Technical Details:**
  * Silicon: ESP32-S3.
  * Onboarding: Direct Smart Life account binding via QR code scanning; automated Wi-Fi provisioning.
  * Protocol Stack: Encrypted cloud communications, MQTT real-time state updates, local HTTP web server.
  * Software Features: Bilingual interface, scene execution engine, local non-volatile device storage, browser-based management UI.
* **Why makers care:** Removes the need to run heavy home automation platforms (like Home Assistant) on dedicated PC hardware if the user only needs a fast, lightweight dashboard to automate and control Tuya devices.

### DashHub: Repurposed Smartphone Touch Panel
* **What it is:** A cross-platform application that converts retired smartphones or tablets into dedicated macro pads and smart home control surfaces (similar to an Elgato Stream Deck).
* **How it works:** A lightweight server runs locally on a host machine, serving interactive web-based touch interfaces to mobile browsers on older mobile devices over the local network.
* **Standout Technical Details:**
  * Host Compatibility: Runs on Windows, Linux, macOS, or inside a Docker container.
  * Client Requirements: Any standard mobile web browser (no native app required).
  * System Architecture: Independent per-screen configuration profiles, granular access permissions, custom button macros, and integration with local media, games, and automation software.
* **Why makers care:** Prevents functional hardware from ending up in landfills by turning obsolete iOS/Android devices into multi-page network macro pads without subscription fees or proprietary client software.

---

## 5. Raspberry Pi

### Polly Pocket Raspberry Pi Cyberdeck
* **What it is:** A fully portable, ultra-compact Linux cyberdeck shoehorned inside an original vintage Polly Pocket toy backpack shell.
* **How it works:** A Raspberry Pi 4 handles core Linux computation, outputting to a miniature LCD, while an auxiliary Raspberry Pi Pico 2 W acts as an input controller for a miniaturized mechanical keyboard and trackball.
* **Standout Technical Details:**
  * Core SBC: Raspberry Pi 4 (running Linux).
  * Input Subsystem: Raspberry Pi Pico 2 W reading a custom 30-key mechanical keyboard and a bespoke flower-shaped miniature trackball.
  * Structural: Custom 3D-printed internal chassis to fit the complex internal contours of the toy shell.
  * Constraints: Thermal accumulation and internal cable strain restrict usage to brief computing sessions.
* **Why makers care:** A masterclass in extreme volumetric packaging, resolving ergonomic, routing, and thermal design challenges in one of the most restrictive novelty cases possible.

### Fugleramme: E-Ink Bird Classification Canvas
* **What it is:** An ambient dynamic art frame that translates real-time backyard bird vocalizations into an evolving visual collage.
* **How it works:** An outdoor microphone streams audio to an instance of BirdNET-Go for ML acoustic identification; the detections trigger Fugleramme to compose and render an illustrated bird collage to an attached screen.
* **Standout Technical Details:**
  * Hardware: Raspberry Pi paired with an electronic ink (E-Ink / EPD) panel.
  * Pipeline: Local audio acquisition -> BirdNET-Go acoustic analysis -> Fugleramme composition engine -> e-paper refresh.
  * Flexibility: Self-hosted local processing (no cloud required); can also serve graphics over HTTP to web browsers, smart TVs, or legacy laptops.
* **Why makers care:** An exceptional model of local-first edge machine learning paired with ambient e-paper art, displaying complex ecological data without persistent display glow.

### Raspberry Pi 5 Retro PeppyMeter VU Display
* **What it is:** A standalone hardware stereo VU meter emulator built around the Raspberry Pi 5.
* **How it works:** Boots directly into PeppyMeter via a customized Linux configuration. System audio levels are scraped from ALSA via the `peppyalsa` plugin and rendered as fluid, animated analog meters.
* **Standout Technical Details:**
  * Core Hardware: Raspberry Pi 5.
  * Software Pipeline: Linux ALSA audio backend -> `peppyalsa` daemon -> PeppyMeter graphical UI.
  * Audio Inputs: Analog microphone, line-in interfaces, or local playback streams (VLC).
  * Operational Notes: High current draw necessitates deliberate power budgeting; optimal stereo needle response requires dedicated stereo USB sound input hardware.
* **Why makers care:** Shows how to tackle the real-time audio analysis pipeline in modern Linux, dealing with low-latency ALSA loopbacks to drive retro-styled visual interfaces without perceptible meter lag.

### EMF Explorer Badge Spectrum Analyzer
* **What it is:** An add-on instrumentation module that turns an EMF detection badge into a real-time visual RF/electromagnetic audio-frequency spectrum analyzer.
* **How it works:** An RP2350 microcontroller rapidly samples the raw analog audio-frequency output produced by an EMF Explorer Badge, performs a spectral transform, and maps the frequency components to a miniature display and lighting array.
* **Standout Technical Details:**
  * Processing: Waveshare RP2350 board (Raspberry Pi RP2350 MCU).
  * Display & UI: 160×80 color LCD, capacitive touch interaction pads.
  * Visual Indicators: Addressable animated LEDs reflecting signal activity.
  * Build Trade-offs: Increases base system current draw; requires precision soldering to tap the analog traces of the badge.
* **Why makers care:** Provides a tangible demonstration of utilizing the RP2350's ADC and processing speed for real-time signal analysis, bridging a basic analog sensor badge with modern high-speed embedded computing.

### snapMULTI: Pi-Based Synchronized Multi-Room Audio
* **What it is:** A distributed, synchronized, whole-home audio streaming system built entirely around single-board computers.
* **How it works:** Leverages Snapcast in a client-server architecture: a central Raspberry Pi routes multiple local and cloud audio inputs, multicasting time-synchronized PCM audio to remote Raspberry Pi endpoint players in every room.
* **Standout Technical Details:**
  * Architecture: Snapcast server/client ecosystem deployed across multiple Raspberry Pis.
  * Supported Ingest Streams: Spotify, Apple AirPlay, Tidal, MPD (Music Player Daemon), local USB drives, and Network Attached Storage (NAS).
  * Control Interface: Centralized responsive web GUI for synchronized room grouping, track routing, and independent zone volume attenuation.
* **Why makers care:** Replaces proprietary, cloud-tethered whole-home audio solutions (such as Sonos) with a completely local, open-source setup capable of low-latency sample-accurate audio sync across multiple rooms.

### Pectin: Native macOS on Raspberry Pi 5
* **What it is:** An experimental bare-metal operating system port allowing the Raspberry Pi 5 to boot Apple's macOS directly.
* **How it works:** Boots macOS on the Broadcom BCM2712 application processor from local storage, hooking into hardware components via custom drivers and patches.
* **Standout Technical Details:**
  * Supported Hardware: Raspberry Pi 5 (running macOS from native storage).
  * Working Subsystems: Apple Metal graphics acceleration, dual display outputs, NVMe high-speed storage, GPIO, onboard networking, thermal/cooling fans, and native camera sensors.
  * Installation / Requirements: Provisioning requires an Apple silicon Mac host; completely wipes the target NVMe drive.
  * Status: Strictly experimental; lacks full Apple cloud services and exhibits incomplete third-party macOS application compatibility.
* **Why makers care:** A monumental reverse-engineering feat that breaks macOS away from Apple-designed silicon, achieving working Metal acceleration and bare-metal operation on a standard $60 educational ARM SBC.

### Logic Boole 16: 16-Channel Logic Analyzer HAT+
* **What it is:** A high-speed 16-channel digital logic analyzer designed to mount directly as an add-on board for modern Raspberry Pis or operate as a standalone PC instrument.
* **How it works:** Utilizes an onboard FPGA to handle high-speed signal sampling, digital filtering, and trigger condition evaluation, streaming logic transitions directly over high-speed USB 3.
* **Standout Technical Details:**
  * Channel Count: 16 digital inputs.
  * Architecture: Onboard FPGA handling real-time trigger evaluation and capture buffering.
  * Interface: Form-factor compatible with Raspberry Pi HAT+ standard (for Raspberry Pi 4 and 5); streams high-bandwidth captures via USB 3.0.
  * Software Support: Sigrok/PulseView compatibility, web browser frontend, terminal command line, Python API, and Model Context Protocol (MCP) tool integration.
* **Why makers care:** Transforms a standard Raspberry Pi 5 into a fully compliant embedded debugging workstation, bypassing the throughput and latency bottlenecks of bit-banging native Linux GPIOs.

---

## 6. Recommended Reads & Workbench Links

* **ESP32 Snake with MPU6050:** Motion-controlled gaming build using an MPU6050 6-DOF IMU, an OLED display, and an ESP32 running an Arduino sketch.
* **Tindie Blog:** Covers independent electronics hardware development, small-scale seller stories, and new open hardware.
* **Circuit Cellar:** Professional embedded system engineering, firmware design, and microcontrollers.
* **Resistor Color Code Tool:** One of 19 free, no-signup engineering utilities from TinkerNews designed for bench electronics.