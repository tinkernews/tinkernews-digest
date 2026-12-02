# TinkerNews #64: Tamagotchi Manga Reader, PocketOBI, and C5VRX

Builds in this issue: a giant Tamagotchi manga reader, Makita battery tester, and ESP32 5.8 GHz FPV receiver.

*Issue #64 · 2026-11-30*

## Arduino

### Arduino PWM: LED Fades, Motor Control, and Timer Tuning

A digital Arduino pin can dim an LED or control a motor by switching rapidly between HIGH and LOW. This practical guide moves from a pin 9 LED fade to an L298N motor setup, then covers potentiometers, gamma correction, timer conflicts, custom 40 kHz PWM, and ESP32 LEDC control.

**Source →** [controllerstech.com](https://controllerstech.com/arduino-pwm-analogwrite-tutorial/)

### Give Arduino and ESP Boards Long Range LoRa Links

Two Arduino or ESP boards can exchange serial text over Ebyte E32-TTL-100 LoRa modules. This build covers antennas, UART wiring, M0 and M1 mode pins, the voltage divider required for a 5 V Uno, and simple sketches before moving to structured library calls for messages and status reports.

**Source →** [mischianti.org](https://mischianti.org/lora-e32-device-for-arduino-esp32-or-esp8266-specs-and-basic-usage-part-1/)

### Local AI Watchdog for 3D Printer Failures

A local camera system pairs an Arduino UNO Q with an IMX219 sensor to watch 3D prints without sending images away. It learns normal scenes instead of needing a large failure database. This first build covers the removable mount, camera placement, and hardware needed for later testing, alerts, and training.

**Source →** [raspberry.tips](https://raspberry.tips/en/arduino/arduino-uno-q-print-watchdog-part-1)

### Three Arduino Physics Builds for the Classroom

An Arduino Uno, a few sensors, and a heated liquid can turn a classroom experiment into a working measuring instrument. This project set covers specific heat, momentum, and the design process behind both. Students collect timestamped data, compare results with theory, and modify the hardware for new questions.

**Source →** [researchgate.net](https://www.researchgate.net/publication/377992237_Arduino-Based_Experiments_Leveraging_Engineering_Design_and_Scientific_Inquiry_in_STEM_Lessons)

## DIY Electronics

### Neurband: An Open Eight-Channel EMG Wristband

Neurband puts eight bipolar EMG channels, a 24-bit front end, motion sensing, and Bluetooth LE in a small wrist-worn module. Makers can print the case, assemble the flexible electrode array, stream recordings to a computer, and use the included Python tools to collect samples and train gesture models.

**Source →** [github.com](https://github.com/jlcjak/neurband)

### Practice Board Repair in a Browser with DEADBOARD

A shorted 3.3 V rail can turn an expensive repair lesson into safe browser practice. DEADBOARD recreates probing, measuring, reworking, and verifying a board fault with circuit simulation. It suits makers, repair learners, and hardware developers, while repeated challenges and custom imports keep practice going.

**Source →** [github.com](https://github.com/tholtman1-del/deadboard)

## ESP32

### ESP32-S3 HUB75 Weather Alert Wall Clock

A 64x32 RGB LED panel becomes a wall clock for local weather, forecasts, and US National Weather Service alerts. An ESP32-S3 gathers data from NTP, Open-Meteo, and api.weather.gov, then presents it through rotating pages, colored banners, sounds, sensors, and a web interface with OTA updates.

**Source →** [github.com](https://github.com/ICBizLabs/MatrixWeatherClock)

### PIXELIX ESP32 RGB Matrix Display

An ESP32, WS2812B matrix, and external 5 V supply become a networked display for clocks, weather, notifications, animations, and Home Assistant. PIXELIX adds browser setup, REST and MQTT control, plugins, sensors, buttons, and a simulator, while hardware support varies and the project remains a work in progress.

**Source →** [github.com](https://github.com/BlueAndi/Pixelix)

### PocketOBI Builds a Makita LXT Tester

PocketOBI pairs an ESP32-C3 with a display to read Makita LXT battery data at the bench. It shows cell voltages, pack details, lock state, errors, and a diagnostic result. Supported packs can also receive guarded repair commands, while unsupported types remain read-only for safer troubleshooting.

**Source →** [github.com](https://github.com/TheRepairforge/PocketOBI)

### The Oversized Tamagotchi Manga Reader

A giant Tamagotchi shell hides a practical ESP32-P4 manga reader. It boots with an animated egg, chiptune audio, and pixel-art icons, then opens a touch gallery for microSD comics. Hardware JPEG decoding, PSRAM buffers, FreeRTOS task separation, and a Python conversion tool keep page reading responsive.

**Source →** [instructables.com](https://www.instructables.com/Mega-Tamagotchi-Manga-Reader/)

### Gume Makes an ESP32 Game Console

An ESP32 touchscreen board becomes a standalone console with Gume, also called Braino in the repository. Its firmware combines games, learning activities, sound, touch controls, display rotation, and Bluetooth Low Energy multiplayer. Board profiles, generated assets, case designs, and device-specific builds give makers a substantial base for custom hardware.

**Source →** [github.com](https://github.com/iamankushpandit/Gume)

### ESP32-C5 Builds an Analog 5.8 GHz FPV Receiver

Seven resistors and a XIAO ESP32-C5 make C5VRX an experimental analog 5.8 GHz FPV receiver. Firmware demodulates video and feeds PAL or NTSC composite output to goggles, DVRs, or monitors. Open hardware exposes calibration, demodulators, an optional LNA, and digital capture, with ground testing required.

**Source →** [github.com](https://github.com/Twotoz/C5VRX/blob/main/README.md)

### IRis: An ESP32 Universal IR Remote

IRis replaces a pile of infrared remotes with one handheld ESP32 device. It learns commands, replays unfamiliar signals, stores buttons by remote and category, and reads large remote libraries from microSD. Its printed case, repairable hardware, diagnostics, and detailed build documents make it a practical electronics project.

**Source →** [github.com](https://github.com/nruizneiman/IRis)

## IoT

### Build an ESP32 Chair Sensor for Break Alerts

Under a chair seat, an FSR gives an ESP32 a simple answer: occupied or empty. The board times each sitting session, flashes its LED, and can send Wi-Fi SMS reminders. A local dashboard shows the current session and daily totals, while demo mode makes testing possible in seconds.

**Source →** [circuitdigest.com](https://circuitdigest.com/microcontroller-projects/sedentary-reminder-using-esp32)

### Replace MELCloud with Local ESP32 MQTT Control

MELCloud can delay status updates and limit commands, while an ESP32 connected to CN105 reports the Mitsubishi unit locally through MQTT. This build adds immediate JSON telemetry, local controls, optional sensors and display support, plus Home Assistant or Node-RED integration, with careful attention to 12 V safety and model compatibility.

**Source →** [hackaday.io](https://hackaday.io/project/207361-melcloud-replacement-esp32mqtt)

### Off-Grid Farm Sensing With ESP32-S3

PolamSense combines an ESP32-S3, capacitive moisture probe, RS-485 N-P-K sensor, SHT31, and LoRa radio on a solar-charged 60 × 40 mm board. Its fabrication files and firmware skeleton provide a useful starting point for field monitoring, while the untested hardware and missing protection require careful validation before outdoor use.

**Source →** [pcbway.com](https://www.pcbway.com/project/shareproject/PolamSense_Node_a_solar_powered_LoRa_soil_and_crop_sensor_ESP32_S3_RS_485_NPK_21f6a55c.html)

### Cornelius, le miroir connecté qui reconnaît la famille

Derrière un miroir sans tain, Cornelius reconnaît les membres du foyer, attend le mot « Cornelius » et affiche des cartes utiles. La perception reste locale, tandis que les conversations passent par OpenAI. Home Assistant, les souvenirs par personne et les satellites ESP32 ajoutent des usages concrets dans la maison.

**Source →** [github.com](https://github.com/lfpoulain/Cornelius)

## Raspberry Pi

### Raspberry Pi 5 Offline Library

A Raspberry Pi 5, NVMe SSD, and local Wi-Fi hotspot can keep Wikipedia, maps, medical references, repair guides, and emergency information available without internet access. This project adds the storage setup, download scripts, checksum checks, diagnostics, health warnings, and phone-friendly homepage needed for dependable offline use.

**Source →** [github.com](https://github.com/schematrix/HAS_Disk)

### HouseMaxer Builds a Raspberry Pi Smart Apartment

HouseMaxer turns a Raspberry Pi 5 into an apartment controller that tracks rooms, unlocks the door on approach, starts bedtime mode from a toothbrush, schedules aquarium lighting, and maps a robot vacuum. ESP32 Bluetooth proxies, Zigbee devices, and Home Assistant connect equipment from several ecosystems on one local network.

**Source →** [github.com](https://github.com/MaxeThis/HouseMaxer)

## Robotics

### One Harness for Robot Agent Experiments

Robot experiments often break at the API boundary: each platform and agent runtime exposes different controls and data. uni-robot-agent provides a shared Python and CLI layer for simulation and hardware, with Direct and Hybrid control, recordings, monitoring, and custom strategies.

**Source →** [github.com](https://github.com/Open-RUA/uni-robot-agent)

## Recommended reads

### ESP32 Snake Game with MPU6050 and OLED

Embedded Nerd's motion-controlled build: MPU6050, OLED and a complete Arduino sketch. The tutorial we picked for this swap, wired end to end.

**Source →** [embeddednerd.com](https://embeddednerd.com/esp32-snake-game-with-mpu6050-and-oled-display/?utm_source=rec&utm_campaign=issue-64)

### Tindie Blog

What makers actually sell: new gear, seller stories and open hardware news.

**Source →** [blog.tindie.com](https://blog.tindie.com/?utm_source=rec&utm_campaign=issue-64)

### Circuit Cellar

Embedded design articles from the magazine that has covered microcontrollers since 1988.

**Source →** [circuitcellar.com](https://circuitcellar.com/?utm_source=rec&utm_campaign=issue-64)

## From the bench

### Raspberry Pi GPIO pinout

One of 19 free no-signup bench tools for the projects in this issue.

**Source →** [link](/tools)

---

Full issue: https://www.tinkernews.com/issues/64-tamagotchi-manga-reader-pocketobi-and-c5vrx · Subscribe: https://www.tinkernews.com
