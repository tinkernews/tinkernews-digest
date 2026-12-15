# TinkerNews #66: Photobooth Purses, T900 Mesh, and Color ASCII DOOM

Builds in this issue: a Pi photobooth purse, T900 LoRa pager, color ASCII DOOM, relay ternary adder, and winter alarm clock.

*Issue #66 · 2026-12-14*

## Arduino

### Build an Arduino Water-Level Indicator

Rising water in a tank can trigger a simple visual warning with an Arduino Uno, a resistive sensor, and an LED. This beginner build covers three-wire wiring, analogRead(), PWM brightness, threshold calibration, and a three-LED option, while showing why the inexpensive sensor suits basic alerts better than precise, long-term measurement.

**Source →** [circuitdigest.com](https://circuitdigest.com/microcontroller-projects/interfacing-water-level-sensor-with-arduino)

## 3D Printing

### Altair Inspire Needs a Reproducible Build

Altair Inspire describes a Windows application that links CAD, structural studies, topology-based material reduction, and 3D-print preparation. The project could help design lighter functional parts, but its visible files provide no working example, solver output, printed object, or complete implementation that makers can inspect and reproduce.

**Source →** [github.com](https://github.com/r6128820-dev/altair-inspire)

## DIY Electronics

### How Spot Welding Prevents Battery Heat Damage

A damaged 21700 cell changed this 4S battery build. The rebuilt pack uses a PETG holder, spot-welded pure nickel, bench-soldered power tabs, and a checked balance lead. It delivers 14.4 to 14.8 V at 5 Ah, while careful measurements and balance charging keep the assembly under control.

**Source →** [roborear.com](https://roborear.com/blogs/build-4s-21700-lithium-battery-pack-spot-welding)

### A Relay Computer With Three States

What if a computer used negative, zero, and positive states instead of binary bits? This hands-on build answers with clicking relays, visible LEDs, diode logic, and custom circuit boards. Its balanced ternary adder makes each signal traceable while keeping the minus 5 V and plus 5 V rails safely apart.

**Source →** [hackaday.io](https://hackaday.io/project/205212-a-balanced-ternary-adder-built-from-relays)

## ESP32

### ESP32 Winter Scene Alarm Clock

Three framed time windows sit inside a snowy brick wall, while a skiing snowman reacts to every change. An Elecrow CrowPanel, touch controls, Wi-Fi time sync, and a small speaker make this ESP32 clock a complete desktop project with an original winter style inspired by platform games.

**Source →** [hackaday.io](https://hackaday.io/project/207677-diy-esp32-animated-winter-alarm-clock)

### Build Chitti Junior on an ESP32-S3

Seven common parts turn an ESP32-S3 into Chitti Junior, a Telugu-speaking voice companion with animated eyes. Press BOOT, speak, and a Windows PC handles speech recognition, Claude replies, and Telugu speech generation. The project includes wiring guides, firmware, server software, and an optional 3D-printed enclosure.

**Source →** [github.com](https://github.com/chaitanyaeshwarprasad/Chitti-Junior)

### This ESP32 Runs DOOM as Color ASCII

A Waveshare ESP32-S3 runs the original DOOM engine, loads its WAD file into PSRAM, and serves the game through a browser. The board reads touchscreen controls, shrinks each frame, converts brightness into ASCII characters, preserves color with RGB332 values, and shows the player’s health through a DOOM Guy face.

**Source →** [instructables.com](https://www.instructables.com/ASCII-DOOM-on-ESP32/)

### A T900 Pager Finds a New Life

A transparent blue Motorola T900 from 2000 now carries an ESP32, Bluetooth, Wi-Fi and LoRa. Its original screen, keyboard, lights and case remain in place. The project follows a careful path from probing old hardware to fitting a custom PCB and testing a practical Meshtastic communicator.

**Source →** [est900.com](https://est900.com/writeup)

### ESP32-P4 Builds a VESC Vehicle Dashboard

VESC data, battery readings, phone navigation, and sensor links meet on a compact ESP32-P4 touchscreen. The project pairs custom firmware with a Flutter app, several display profiles, and printable enclosure models. Its hardest work sits underneath: CAN timing, BLE connection limits, map rendering, memory use, and board-specific firmware handling.

**Source →** [github.com](https://github.com/payalneg/esp32p4-android-auto)

### ESP32 Gateway for Local Heat-Pump Data

An open ESP32 adapter brings local Viessmann heat-pump data into MQTT and Home Assistant. It reads isolated CAN traffic, supports several network hardware options, and creates sensors automatically. Passive monitoring and active bus communication cover different systems, so builders must match the wiring, firmware, profiles, and safety steps carefully.

**Source →** [github.com](https://github.com/chrkir/hcv)

### Tailscale Networking for ESPHome ESP32 Devices

Remote ESPHome devices usually need a subnet router or another computer on site. This component lets an ESP32 join Tailscale or Headscale itself, with a 100.x address for Home Assistant, API, OTA, and web access. ESP32-S3 boards with PSRAM are preferred, and careful flashing preserves the device identity.

**Source →** [github.com](https://github.com/Csontikka/esphome-tailscale)

## Raspberry Pi

### A Raspberry Pi Photobooth in a Purse

A Raspberry Pi 5, touchscreen, camera, thermal printer, battery, and optional LEDs fit inside a 3D printed purse. Guests tap the screen, pose for three photos, and print a themed strip. The build also covers direct ESC/POS printer control, split power, remote development, and careful fit testing.

**Source →** [makezine.com](https://makezine.com/projects/build-a-portable-photobooth-purse/)

## Robotics

### Inside MicroDuck's 50 Hz Control Loop

Fifteen servos and an IMU share one Dynamixel bus in MicroDuck's draft control design. A Radxa board reads them at 50 Hz, turns each fresh sensor frame into joint targets, and sends those targets through a single safety boundary. Startup pose holding, missed tick handling, and non-blocking health checks keep failures predictable.

**Source →** [github.com](https://github.com/pollen-robotics/microduck/blob/main/docs/design/robotd-design.md)

## Recommended reads

### ESP32 Snake Game with MPU6050 and OLED

Embedded Nerd's motion-controlled build: MPU6050, OLED and a complete Arduino sketch. The tutorial we picked for this swap, wired end to end.

**Source →** [embeddednerd.com](https://embeddednerd.com/esp32-snake-game-with-mpu6050-and-oled-display/?utm_source=rec&utm_campaign=issue-66)

### Tindie Blog

What makers actually sell: new gear, seller stories and open hardware news.

**Source →** [blog.tindie.com](https://blog.tindie.com/?utm_source=rec&utm_campaign=issue-66)

### Circuit Cellar

Embedded design articles from the magazine that has covered microcontrollers since 1988.

**Source →** [circuitcellar.com](https://circuitcellar.com/?utm_source=rec&utm_campaign=issue-66)

## From the bench

### NodeMCU ESP8266 pinout

One of 19 free no-signup bench tools for the projects in this issue.

**Source →** [link](/tools)

---

Full issue: https://www.tinkernews.com/issues/66-photobooth-purses-t900-mesh-and-color-ascii-doom · Subscribe: https://www.tinkernews.com
