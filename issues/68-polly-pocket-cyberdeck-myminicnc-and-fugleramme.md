# TinkerNews #68: Polly Pocket Cyberdeck, MyMiniCNC, and Fugleramme

Builds in this issue: Polly Pocket cyberdeck, MyMiniCNC router, Fugleramme bird art, and more.

*Issue #68 · 2026-12-28*

## DIY Electronics

### Build a Code-Free Animated Face with an RCA 1802

A vintage RCA 1802 turns floating electrical noise into changing LED expressions for a small face card. It uses no stored program, with a slow oscillator and processor bus signals controlling eyebrows, eyes, and mouth. Build details include LED voltage limits, battery choices, and basic or deluxe circuits.

**Source →** [makezine.com](https://makezine.com/projects/1802-animated-face-card-blinks-without-code/)

### A Low-Cost ESP32 Fire-Truck Sound Synthesizer

For a few dollars in parts, an ESP32-S2 Mini and MAX98357A amplifier become a real-time fire-truck sound synthesizer. It models a Federal Q2-style siren, electronic wail, and air horn, with independent controls, simultaneous playback, optional lights, and an OLED display. A horn speaker can make it dangerously loud.

**Source →** [done.land](https://done.land/components/audio/playback/i2sdigital/usfiretrucksiren/)

### Groovehog Connects DIY Controllers to Browser Audio

Groovehog connects DIY controllers to a browser that makes the sound. Feather and NeoKey hardware sends musical events through a custom protocol, while Web Audio assigns instruments that can change during play. The system grew from local-network jam sessions into a platform with recording, compositions, MIDI input, and custom-device support.

**Source →** [blog.adafruit.com](https://blog.adafruit.com/2026/12/22/built-a-web-platform-that-uses-the-same-audio-system-written-for-diy-groovetaur-macropad-midi-devices-and-an-interactive-music-player/)

### Build, Flash, and Debug STM32 in Your Browser

Plug in a supported STM32 board, open a browser, and work through a complete bare-metal development loop. This open-source IDE compiles CMSIS firmware locally with WebAssembly, flashes it through WebUSB, and offers live SWD debugging without a desktop compiler, backend service, or GDB installation.

**Source →** [eevblog.com](https://www.eevblog.com/forum/microcontrollers/in-browser-stm32-bare-metal-ide/)

### Glasgow Interface Explorer Rev C3

One compact board can handle serial links, flash chips, debug probes, and protocol tests when its FPGA loads the right applet. Glasgow Rev C3 combines USB control, two voltage-adjustable I/O ports, per-pin level shifting, and power measurement in an open-source instrument for working with unfamiliar digital hardware.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/Glasgow_Interface_Explorer_Rev_C3_61657d8e.html)

### Cynthion Puts USB Analysis on a Reconfigurable FPGA Board

At 56.1 mm square, Cynthion places three USB 2.0 high-speed PHYs, an ECP5 FPGA, and HyperRAM between a target device and a control computer. Gateware can make the board capture traffic, emulate a host or device, measure USB power, or provide a platform for USB and FPGA experiments.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/Cynthion_Open_Source_USB_Test_Instrument_f42906fc.html)

### OpenESC-30x30 Packs Four FPV ESCs Into One Board

Four complete AM32 motor controllers fit on one 30.5 mm square PCB. OpenESC-30x30 gives each channel its own MCU, gate driver, and three-phase MOSFET bridge, then shares the battery connection and current measurement. Its compact layout suits experienced FPV builders who can handle high-current power electronics and revision-specific limits.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/OpenESC_30x30_bbe01a58.html)

## Arduino

### Arduino Bridge Extends Classic B&O Multiroom Audio

Vintage Bang & Olufsen equipment keeps its Beo4 remote and wired MCL control while an Arduino Nano adds another room. The board reads the original IR Eye, decodes its 17-bit messages, sends matching commands through the MCL bus, and switches a local speaker relay. The rev5 PCB still awaits fabrication.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/Beo4_to_MCL_Arduino_Nano_Controller_for_Bang_Olufsen_01e64992.html)

## ESP32

### Round Gauge Puts Maps and Car Data on ESP32

Mounted beside a car's air vent, Round Gauge combines live OBD-II readings, offline maps, and drive logs on a round ESP32-S3 touchscreen. An Android phone supplies position and navigation details, while the board handles the gauges, map drawing, touch controls, storage, and Bluetooth links.

**Source →** [github.com](https://github.com/zhengnanli/round-gauge)

### Build a Low-Cost ESP32 GPS Logger

Track-day phones often rely on their internal GPS, while BonoGPS adds an external ESP32 and configurable u-blox receiver. The build sends position and speed data to lap-timing apps over BLE, Bluetooth Classic, or Wi-Fi. Costs range from about $30 for a basic 10 Hz setup to roughly $60 for 25 Hz hardware.

**Source →** [github.com](https://github.com/renatobo/bonogps)

### A Battery-Powered LoRa Tracker Without Wi-Fi

Beyond Wi-Fi and cellular coverage, two compact tracker nodes send GPS and environmental readings over LoRa to an ESP32-S3 gateway. One node can relay the other's packets, while the local FIELDLINK dashboard shows positions, sensor values, signal strength, history, and geofences for field experiments and temporary deployments.

**Source →** [instructables.com](https://www.instructables.com/LoRa-Based-GPS-Tracker-Environmental-Sensor-Nodes/)

### An ESP32-C5 Bridge for Odelic Lights

Odelic Connected Lighting fixtures use Bluetooth LE, which keeps them outside many smart-home systems. This ESP32-C5 bridge connects to the existing fixtures and presents them through MQTT, Zigbee, or Matter over Thread. It reads real fixture state, shares one Bluetooth connection, and supports up to 10 lights with one lighting ID.

**Source →** [dev.to](https://dev.to/lkay/i-taught-my-bluetooth-only-lights-to-speak-matter-zigbee-and-mqtt-2aio)

### MyMiniCNC: A Printed ESP32-S3 CNC Router

Built around a 3D-printed, low-backlash frame, MyMiniCNC pairs an ESP32-S3 running FluidNC with four-axis electronics and dedicated CAM software. It targets desktop routing, PCB isolation work, drilling, engraving, and small parts, while Wi-Fi, ER11 tooling, and ordinary workshop tools keep the design approachable for makers.

**Source →** [hackaday.io](https://hackaday.io/project/207891-myminicnc-heavy-duty-3d-printed-cnc-router-esp)

## IoT

### ESP32 USB-to-NUT UPS Network Bridge

USB-only UPS units usually need a Raspberry Pi, NAS, or PC to share their data. This ESP32 project connects directly to the UPS, serves NUT over TCP port 3493, and works with Home Assistant and other clients. It also handles commands, low-battery shutdown, diagnostics, recovery, Wi-Fi, and Ethernet.

**Source →** [github.com](https://github.com/maverick1982/esp32-nut)

### Build a Standalone Tuya Hub on ESP32-S3

One ESP32-S3 board can host a bilingual Tuya dashboard, manage supported devices, and connect Smart Life accounts through QR sharing. The firmware handles Wi-Fi setup, encrypted cloud requests, MQTT updates, device storage, scenes, and browser control, while still relying on Tuya services for account access and state checks.

**Source →** [github.com](https://github.com/smarthomeblack/esp32-tuya)

### Turn an Old Phone into a Free Stream Deck

DashHub puts an old phone or tablet to work as a touch panel for a PC, smart home, music, games, and automation. It runs locally across Windows, Linux, macOS, or Docker, supports browser clients, and lets each screen use its own pages, permissions, controls, and connected services.

**Source →** [github.com](https://github.com/alexistb2904/DashHub)

## Raspberry Pi

### A Polly Pocket Raspberry Pi Cyberdeck

Inside a Polly Pocket backpack, a Raspberry Pi 4 runs a small Linux computer with a 30-key mechanical keyboard, LCD, and flower-shaped trackball. A Pico 2 W handles keyboard input, while custom printed parts solve the cramped fit. Heat and cable strain keep this clever build best suited to short sessions.

**Source →** [instructables.com](https://www.instructables.com/Cyberdeck-in-a-Polly-Pocket-Shell/)

### Fugleramme Turns Bird Calls Into E Ink Art

A garden microphone and BirdNET-Go identify nearby birds, while Fugleramme turns those detections into an illustrated collage. Run it on a Raspberry Pi with an e-ink panel, or serve the page to a TV, browser, old laptop, or networked screen. The processing can stay on your own hardware.

**Source →** [github.com](https://github.com/arnegiacomo/fugleramme)

### Raspberry Pi 5 Retro VU Meter

A Raspberry Pi 5 can boot straight into animated stereo-style meters that react to microphone input, line-in audio, or VLC playback. PeppyMeter handles the visuals, while ALSA and peppyalsa carry level data to the display. Expect hardware-specific Linux setup, careful power planning, and better results with stereo USB audio.

**Source →** [elektormagazine.com](https://www.elektormagazine.com/labs/diy-peppymeter-vu-meter-emulator-on-raspberry-pi)

### EMF Explorer Badge Gets a Live Spectrum Display

A tiny EMF Explorer Badge can now show the sounds it hears as a live color spectrum. An RP2350 board samples the badge's analog output, while a 160x80 LCD, touch pads, and animated LEDs make electromagnetic noise visible. The build also brings higher current draw and extra soldering work.

**Source →** [instructables.com](https://www.instructables.com/EMF-Explorer-Badge-Spectrum-Analyzer-Waveshare-RP2/)

### Build Raspberry Pi Multi-Room Audio with snapMULTI

snapMULTI turns Raspberry Pis into a local multi-room audio system built around Snapcast. One Pi handles music sources, while player Pis send sound to each room. The setup supports Spotify, AirPlay, Tidal, MPD, USB and NAS libraries, with web controls for grouping and volume.

**Source →** [github.com](https://github.com/lollonet/snapMULTI)

### Pectin Puts macOS on a Raspberry Pi 5

A Raspberry Pi 5 can boot macOS from its own drive, with Metal graphics, dual displays, NVMe storage, GPIO, networking, cooling controls, and camera support. Pectin needs an Apple silicon Mac for setup, erases the target drive, and remains experimental, with missing Apple services and incomplete application support.

**Source →** [github.com](https://github.com/Cosmo/pectin)

### Build a Raspberry Pi 16 Channel Logic Analyzer

Sixteen digital inputs, FPGA triggering, and USB 3 streaming give Logic Boole 16 enough reach for serious embedded debugging. The board works from a computer or as a Raspberry Pi 4 or 5 HAT+, with browser, command line, Python, sigrok, and MCP tools for captures and analysis.

**Source →** [github.com](https://github.com/mgwalkerjr95/logic-boole-16)

## Recommended reads

### ESP32 Snake Game with MPU6050 and OLED

Embedded Nerd's motion-controlled build: MPU6050, OLED and a complete Arduino sketch. The tutorial we picked for this swap, wired end to end.

**Source →** [embeddednerd.com](https://embeddednerd.com/esp32-snake-game-with-mpu6050-and-oled-display/?utm_source=rec&utm_campaign=issue-68)

### Tindie Blog

What makers actually sell: new gear, seller stories and open hardware news.

**Source →** [blog.tindie.com](https://blog.tindie.com/?utm_source=rec&utm_campaign=issue-68)

### Circuit Cellar

Embedded design articles from the magazine that has covered microcontrollers since 1988.

**Source →** [circuitcellar.com](https://circuitcellar.com/?utm_source=rec&utm_campaign=issue-68)

## From the bench

### Resistor color code

One of 19 free no-signup bench tools for the projects in this issue.

**Source →** [link](/tools)

---

Full issue: https://www.tinkernews.com/issues/68-polly-pocket-cyberdeck-myminicnc-and-fugleramme · Subscribe: https://www.tinkernews.com
