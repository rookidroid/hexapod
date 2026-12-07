# <img src="./images/hexapod-logo.svg" alt="logo" width="128"/> Hexapod Nougat

An 18-DOF, 3D-printed hexapod robot powered by an ESP32 — walk it from your phone over WiFi, or stream poses to it live from a computer.

[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](../../LICENSE)
[![Platform: ESP32](https://img.shields.io/badge/platform-ESP32-black.svg)](https://www.espressif.com/en/products/socs/esp32)
[![Website](https://img.shields.io/badge/web-rookidroid.com-ff7f2a.svg)](https://rookidroid.com/)

<img src="./images/nougat_1.jpg" alt="hexapod_photo" width="600"/>

**Jump to:** [Bill of Materials](#bill-of-materials-bom) · [Assembly](#assembly-instructions) · [Software Setup](#software-setup) · [Control Interface](#control-interface) · [Calibration](#calibration-guide) · [Troubleshooting](#troubleshooting)

<details>
<summary><b>Table of Contents</b></summary>

- [Introduction](#introduction)
  - [Specifications](#specifications)
  - [What You'll Build](#what-youll-build)
  - [Skill Level](#skill-level)
- [Bill of Materials (BOM)](#bill-of-materials-bom)
  - [Electronics Components](#electronics-components)
  - [Connection Diagram](#connection-diagram)
- [Assembly Instructions](#assembly-instructions)
  - [Overview](#overview)
  - [Safety Notes](#safety-notes)
  - [Step 1: 3D-Printed Parts](#step-1-3d-printed-parts)
  - [Step 2: Hardware Components](#step-2-hardware-components)
- [Software Setup](#software-setup)
  - [Prerequisites](#prerequisites)
  - [Step-by-Step Installation](#step-by-step-installation)
  - [Repository Layout](#repository-layout)
  - [Project File Structure](#project-file-structure)
  - [Control Interface](#control-interface)
  - [Over-The-Air (OTA) Updates](#over-the-air-ota-updates)
  - [Troubleshooting](#troubleshooting)
  - [Android App](#android-app)
  - [Desktop Control Software](#desktop-control-software)
- [Calibration Guide](#calibration-guide)
  - [Understanding Servo Positions](#understanding-servo-positions)
  - [Calibration Procedure](#calibration-procedure)
  - [Reference Images](#reference-images)
  - [Calibration Tips](#calibration-tips)
- [Related Projects](#related-projects)
- [Contributing](#contributing)
- [License](#license)
- [Support](#support)

</details>

## Introduction

This agile, 3D-printed hexapod robot is designed to work with either a Raspberry Pi PICO or an ESP32, providing flexibility and enhanced performance. Equipped with stronger and faster 21G servos, it offers a range of advanced features, including:

- **Robust, durable structure**: 3D-printed parts designed for strength and easy assembly
- **WiFi-enabled remote control**: Control your hexapod wirelessly from your smartphone or computer
- **Smooth, agile movement**: Advanced motion algorithms for natural walking patterns
- **Drive from any browser**: the robot's own web page has drive controls, calibration and WiFi setup, with nothing to install (ESP32)
- **Web-based calibration interface**: Easy servo calibration through your browser with real-time adjustment (ESP32)
- **Real-time pose streaming**: Drive all 18 servos live from a computer over UDP (ESP32)
- **Over-the-air (OTA) firmware updates**: Update firmware without cables for easy maintenance

### Specifications

| Item | Value |
| ---- | ----- |
| **Degrees of freedom** | 18 (6 legs × 3 joints: coxa, femur, tibia) |
| **Actuators** | 18 × 21G digital servos, 180° travel |
| **Controller** | ESP32 with dual PCA9685 PWM drivers (I²C `0x40` / `0x41`); Raspberry Pi Pico W/2W firmware is also included |
| **Power** | 2 × 18650 Li-ion in series (2S1P) — 7.4 V nominal, 8.4 V fully charged |
| **Connectivity** | 2.4 GHz WiFi: hosts its own access point, or joins your home network (ESP32 firmware) |
| **Control** | Browser, Android app, or binary UDP protocol on port `1234` (ESP32); Android app on the legacy Pico firmware |
| **Web interface** | Drive, servo calibration and WiFi setup at `http://192.168.4.1` (ESP32 firmware) |
| **Real-time streaming** | All 18 joints at 50 Hz, with per-joint slew limiting and a 1 s failsafe (ESP32 firmware) |
| **Firmware updates** | USB or over-the-air (OTA) over WiFi |
| **Resolution** | ~0.44° per servo tick (410 ticks over 180°) |

### What You'll Build

This project will guide you through building a fully functional hexapod robot with 18 degrees of freedom (3 joints per leg × 6 legs). The complete build typically takes 8-12 hours, including 3D printing, assembly, and calibration.

### Skill Level

- **Beginner-Intermediate**: Mechanical assembly skills required. No soldering is needed with the pre-assembled [Controller Board](https://rookidroid.com/product/hexapod-controller-board-mochi-esp32/) — the servos, switch and battery leads plug straight in.
- **Tools needed**: Hex key set and a small screwdriver
- **Only if you build your own wiring harness**: soldering iron, wire cutters/strippers

## Bill of Materials (BOM)

### Electronics Components

| Name                 | Thumbnail                                                                                                                                    | Required # | Specifications                    | Note                                                                                                                                                                          |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Controller Board     | <img src="./images/controller_2.jpg" alt="controller_board" width="300"/>  | 1          | ESP32   | Purchase [Controller Board](https://rookidroid.com/product/hexapod-controller-board-mochi-esp32/). |
| 21G Servo            | <img src="./images/21g.jpg" alt="21g_servo" width="200"/>                                                                                    | 18         | 180° rotation, digital            | Ensure all servos are from the same batch for consistency                                                                                                                     |
| Toggle Switch        | <img src="./images/switch.jpg" alt="switch" width="300"/>                                                                                    | 1          | SPST, 12mm diameter                |   Purchase together with the [Controller Board](https://rookidroid.com/product/hexapod-controller-board-mochi-esp32/).                                                                                                                                                                             |
| 18650 Battery        | <img src="./images/battery.jpg" alt="battery" width="300"/>                                                                                  | 2          | 3.7V Li-ion, 2000mAh+ recommended | **Use protected batteries for safety**                                                                                                                                        |
| 18650 Battery Holder | <img src="./images/battery_box.jpg" alt="battery_holder" width="300"/>                                                                       | 1          | 2-cell holder with wire leads     | A 3D-printable holder is available [here](https://rookidroid.com/product/18650-battery-holder/), or purchase together with the [Controller Board](https://rookidroid.com/product/hexapod-controller-board-mochi-esp32/).                                     |

### Connection Diagram

![diagram_esp32](./images/controller_connections.jpg)

## Assembly Instructions

### Overview

Follow these steps in order for the best results:

1. **3D Print all parts** (see parts list below)
2. **Prepare hardware** (organize screws, nuts, bearings, and pins)
3. **Assemble body** (install servos and controller)
4. **Build legs** (joint → leg → foot for each leg)
5. **Attach legs to body**
6. **Wire and test** (connect servos, upload firmware, calibrate)

**⚠️ Important:** Do NOT tighten the servo horn screws during assembly! Leave them loose to allow for rotation. You'll tighten them properly during the calibration process after adjusting each servo to its correct neutral position.

![whole_assembly](./images/assembly_whole.gif)

### Safety Notes

- **Check battery polarity twice** before the first power-up — reversed polarity will destroy the controller board.
- **Keep fingers clear of the joints when powered.** Eighteen servos have enough torque between them to pinch hard.
- **Support the robot on the first power-on.** It runs its stand-up sequence automatically as soon as a client joins its WiFi network, so hold it or stand it on a box with the legs free.
- **Treat the Li-ion pack with respect**: protected cells only, a proper 2S charger, and never charge unattended.
- If a leg moves somewhere unexpected, **cut power with the toggle switch** rather than trying to hold the leg back.

### Step 1: 3D-Printed Parts

All STL files are located in the [`3d print`](./3d%20print/) folder, along with a ready-to-print Bambu Studio project (`nougat.3mf`).

**Print Settings Recommendations:**

- Layer height: 0.2 mm
- Infill: 20-30%
- Material: PLA or PETG for the structure, TPU for the foot tips
- Supports: Required for some parts (check STL orientation)
- Print one leg's worth of parts first and test-fit it before committing to all six

#### Step 1.1: Body Components (x1 complete body)

**Assembly Tips:**

- Install servos before closing the body
- Route wires neatly to avoid pinching
- Test fit all parts before final assembly

![body_assembly](./images/assembly_body.gif)

| Filename         | Thumbnail                                                                   | Required # |
| ---------------- | --------------------------------------------------------------------------- | ---------- |
| body_base        | <img src="./images/body_base.jpg" alt="body_base" width="400"/>             | 1          |
| body_side        | <img src="./images/body_side.jpg" alt="body_side" width="400"/>             | 6          |
| body_top         | <img src="./images/body_top.jpg" alt="body_top" width="400"/>               | 1          |
| body_head        | <img src="./images/body_head.jpg" alt="body_head" width="400"/>             | 1          |
| body_battery     | <img src="./images/body_battery.jpg" alt="body_battery" width="400"/>       | 1          |
| body_servo_side  | <img src="./images/body_servo_side.jpg" alt="body_servo_side" width="400"/> | 12         |

#### Step 1.2: Joint Components (x6 total: 3 standard + 3 mirrored)

**Important:** Pay attention to joint orientation! Three legs use standard joints, three use mirrored joints.

Legs are named Left/Right Leg 1-3 from front to back, seen from above with the head pointing away from you.

| Joints   | Legs                                  |
| -------- | ------------------------------------- |
| Mirrored | **R1** (right front), **L2**, **L3** |
| Standard | **L1** (left front), **R2**, **R3**  |

> **Note:** Nougat's front pair is swapped compared with Mochi and Macaroon: **L1 uses a standard joint and R1 a mirrored one**. The middle and back legs follow the usual rule (left mirrored, right standard).

![joint_assembly](./images/assembly_joint.gif)

| Filename     | Thumbnail                                                             | Required # |
| ------------ | --------------------------------------------------------------------- | ---------- |
| joint_bottom | <img src="./images/joint_bottom.jpg" alt="joint_bottom" width="400"/> | 12         |
| joint_cross  | <img src="./images/joint_cross.jpg" alt="joint_cross" width="400"/>   | 6          |
| joint_top    | <img src="./images/joint_top.jpg" alt="joint_top" width="400"/>       | 12         |

#### Step 1.3: Leg Components (x6)

**Assembly Notes:**

- Ensure bearings are properly seated
- Pins should slide in smoothly without forcing
- Check for smooth joint rotation before proceeding

![leg_assembly](./images/assembly_leg.gif)

| Filename   | Thumbnail                                                         | Required # |
| ---------- | ----------------------------------------------------------------- | ---------- |
| leg_bottom | <img src="./images/leg_bottom.jpg" alt="leg_bottom" width="400"/> | 6          |
| leg_side   | <img src="./images/leg_side.jpg" alt="leg_side" width="400"/>     | 12         |
| leg_top    | <img src="./images/leg_top.jpg" alt="leg_top" width="400"/>       | 6          |

#### Step 1.4: Foot Components (x6 total: 3 standard + 3 mirrored)

**Important:** Match foot orientation with joint orientation!

- **R1, L2, L3**: Use mirrored feet with mirrored joints
- **L1, R2, R3**: Use standard feet with standard joints

Each foot matches its joint, so the front pair is swapped here too: L1 standard, R1 mirrored.

![foot_assembly](./images/assembly_foot.gif)

| Filename    | Thumbnail                                                           | Required # | Note                        |
| ----------- | ------------------------------------------------------------------- | ---------- | --------------------------- |
| foot_bottom | <img src="./images/foot_bottom.jpg" alt="foot_bottom" width="400"/> | 6          |                             |
| foot_top    | <img src="./images/foot_top.jpg" alt="foot_top" width="400"/>       | 6          |                             |
| foot_ground | <img src="./images/foot_ground.jpg" alt="foot_ground" width="400"/> | 6          |                             |
| foot_tip    | <img src="./images/foot_tip.jpg" alt="foot_tip" width="400"/>       | 6          | Recommend to print with TPU |

### Step 2: Hardware Components

**Pro Tip:** Organize all hardware into labeled containers before assembly to save time!

| Name    | Spec                                  | Required # | Usage                 |
| ------- | ------------------------------------- | ---------- | --------------------- |
| Screw   | M2 × 6 mm hex socket                  | 36         | Servo mounting        |
| Screw   | M2 × 12 mm countersunk                | 180        | General assembly      |
| Nuts    | M2 hex nut                            | 216        | Securing screws       |
| Pin     | M4 × 6 mm stainless steel (304)       | 18         | Joint pivots          |
| Bearing | MR74-2RS (4 mm ID × 7 mm OD × 2.5 mm width) | 18   | Smooth joint rotation |

**Where to Buy:** These are standard metric hardware available from Amazon, AliExpress, or local hardware stores.

## Software Setup

![hexapod_model_label](./images/hexapod_model_label.svg)

### Prerequisites

- **Arduino IDE** (version 2.x recommended)
- **USB cable** compatible with your controller board
- **Required Libraries** (install via Arduino Library Manager):
  - ESP32: `Adafruit_PWMServoDriver` (for PCA9685 control)
  - ESP32: `AsyncUDP`, `ArduinoOTA`, `Preferences`, `EEPROM`, `WebServer` and `ESPmDNS` (included with arduino-esp32)
  - Pico: No additional libraries needed (uses custom PicoPWM)

### Step-by-Step Installation

#### Option 1: ESP32 Setup

1. **Install Arduino IDE** from [arduino.cc](https://www.arduino.cc/en/software)

2. **Add ESP32 Board Support**:
   - Follow the official [ESP32 Arduino installation guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)
   - Or add to Arduino IDE → File → Preferences → "Additional Board Manager URLs":

     ```
     https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
     ```

   - Then install via Tools → Board → Boards Manager → Search "ESP32"

3. **Install Required Library**:
   - Go to Sketch → Include Library → Manage Libraries
   - Search for "Adafruit PWM Servo Driver"
   - Click Install

4. **Configure Board Settings**:
   - Board: "ESP32 Dev Module"
   - Upload Speed: "115200"
   - Flash Frequency: "80MHz"
   - Partition Scheme: "Default 4MB with spiffs"

5. **Open and Configure Code**:
   - Open [`./software/hexapod_esp32/hexapod_esp32.ino`](../../software/hexapod_esp32/hexapod_esp32.ino)
   - **Shortcut:** download `hexapod_nougat_<version>.zip` from the [latest release](https://github.com/rookidroid/hexapod/releases/latest) and open `hexapod_nougat/hexapod_nougat.ino`. It has this robot already selected, so you can skip the `robot.h` step below.
   - Select this robot in [`robot.h`](../../software/hexapod_esp32/robot.h): `#define ROBOT_NOUGAT` must be the only uncommented `ROBOT_*` line. The same firmware drives every robot in the family; this picks Nougat's motion tables and settings.

     ```cpp
     #define ROBOT_NOUGAT
     // #define ROBOT_MOCHI
     // #define ROBOT_MACAROON
     ```

   - WiFi (default: SSID="hexapod_nougat", password="hexapod_1234"): the SSID is `APSSID` in [`src/robots/nougat/robot_config.h`](../../software/hexapod_esp32/src/robots/nougat/robot_config.h), the password is `APPSK` in [`config.h`](../../software/hexapod_esp32/config.h)

   - Configure servo pin mappings if using custom wiring:

     ```cpp
     static int left_legs[3][3] = { { 1, 2, 3 }, { 5, 6, 7 }, { 9, 8, 10 } };
     static int right_legs[3][3] = { { 10, 9, 8 }, { 13, 14, 15 }, { 7, 6, 5 } };
     ```

   - Calibration offsets are set through the web interface after assembly (see Calibration section)

6. **Upload Firmware**:
   - Connect ESP32 via USB
   - Select correct COM port in Tools → Port
   - Click Upload button
   - Open Serial Monitor (115200 baud): the banner should read `Robot: nougat, firmware …` (any other name means the wrong robot is selected), followed by the WiFi IP address (default: 192.168.4.1)

#### Option 2: Raspberry Pi Pico Setup (legacy)

> **Note:** The Pico firmware is no longer maintained. It predates the web calibration and real-time streaming features, and its `motion.h` was generated for Nougat's geometry. The ESP32 firmware is recommended.

1. **Install Arduino IDE and Arduino-Pico Core**:
   - Install [Arduino IDE](https://www.arduino.cc/en/software)
   - Follow [arduino-pico installation guide](https://github.com/earlephilhower/arduino-pico)
   - Add board manager URL: `https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json`

2. **Configure Board Settings**:
   - Board: "Raspberry Pi Pico W" (or "Raspberry Pi Pico 2W")
   - **Flash Size: Must select option with "FS: 1MB"** (e.g., "2MB (Sketch: 1MB, FS: 1MB)")
   - Upload Method: "Default (UF2)"

3. **Open and Configure Code**:
   - Open [`./software/hexapod_pico/hexapod_pico.ino`](../../software/hexapod_pico/hexapod_pico.ino)
   - Edit [`config.h`](../../software/hexapod_pico/config.h) for WiFi credentials (default: SSID="hexapod", password="hexapod_1234")
   - Configure servo pin mappings and calibration offsets as needed

4. **Upload Firmware**:
   - Hold BOOTSEL button while connecting Pico via USB
   - Release button when Pico appears as mass storage device
   - Select the Pico board and upload through Arduino IDE
   - Robot will perform boot-up sequence after upload

### Repository Layout

Nougat is one of several hexapods that share the same firmware and tools. Its hardware lives in this folder; the software is common to all of them.

```text
hexapod/
├── robots/
│   └── nougat/             # This robot: README, 3d print/ (STL + Bambu Studio project), images/
├── images/                 # Images shared by all robots
└── software/
    ├── hexapod_esp32/      # ESP32 firmware (Arduino sketch), shared by all robots
    │   ├── robot.h         # Selects which robot the firmware is built for
    │   └── src/robots/nougat/ # Nougat's robot_config.h and generated motion.h
    ├── hexapod_pico/       # Legacy Raspberry Pi Pico firmware
    └── path_tool/          # Gait generator that produces motion.h
        └── robots/nougat.json # Nougat's geometry and gait parameters
```

See the [ESP32 firmware README](../../software/hexapod_esp32/README.md) for the firmware's file structure.

#### Regenerating the Motion Tables

The gaits in `motion.h` are generated, not hand-written. Every table is derived from [`robots/nougat.json`](../../software/path_tool/robots/nougat.json), which holds the leg mount positions, link lengths, postures and gait parameters. To change one:

1. Install Python with `numpy`, then edit `robots/nougat.json` (or add a generator in `path_tool.py`).
2. From [`software/path_tool`](../../software/path_tool/), run `python generate_motion.py nougat`. It writes `software/hexapod_esp32/src/robots/nougat/motion.h` directly. `lut_generator.ipynb` does the same interactively.
3. Re-upload the firmware.
4. A brand-new table also needs an entry in `motion_config[]` in `motion_control.ino`. See [Adding Custom Motions](../../software/hexapod_esp32/README.md#adding-custom-motions).

### Control Interface

#### Connection

Out of the box the robot hosts its own WiFi access point: connect your phone or computer to it directly. It can also [join your home network](#join-your-home-wifi).

| Setting | Default | Where to change it |
| ------- | ------- | ------------------ |
| WiFi SSID | `hexapod_nougat` | `APSSID` in `src/robots/nougat/robot_config.h` |
| WiFi password | `hexapod_1234` | `APPSK` in `config.h` |
| Robot IP | `192.168.4.1` | Fixed on the robot's own access point |
| Hostname | `hexapod-nougat.local` | Set from the robot name; used on your home network and for OTA |
| UDP port | `1234` | `UDP_PORT` in `config.h` |
| Web page | `http://192.168.4.1` | Drive, Calibrate and WiFi tabs |

The legacy Pico firmware uses the SSID `hexapod`, has no web page, and is driven with the [Android app](#android-app).

1. **Power on the hexapod** - connect the batteries and flip the toggle switch
2. **Join its WiFi network** - the robot runs its stand-up sequence as soon as a client connects, so give its legs room
3. **Open `http://192.168.4.1`** to drive it from the browser, or send UDP commands to `192.168.4.1:1234`

#### Drive from a Browser

The robot serves its own controller page, so a phone, tablet or laptop can drive it with nothing installed.

![Drive tab](../../images/web_drive.png)

- The page opens on the **Drive** tab. **Hold** a control to move and let go to stop.
- The **dial** (right) walks in eight directions on its inner ring; the outer ring does fast forward/backward at the top and bottom and turns in place at the sides. The centre is Stop.
- The **grid** (left) plays the body moves (rotate X/Y/Z, twist) and the climbing gait.
- On a keyboard, **W A S D** or the arrow keys walk, **Q** / **E** turn and **Space** stops.
- **Gait speed** starts at 60 % after every power-up. **Relax** cuts power to the servos so the robot sinks to the ground; **Wake**, or any control, powers them again.
- If the phone drops off the WiFi or the page goes to the background, the robot stops by itself within 500 ms.

The header shows a status light (**Idle**, **Driving**, **Calibrating**, **Relaxed** or **Offline**) and a button that switches between the light and dark themes. See [Drive from a Browser](../../software/hexapod_esp32/README.md#drive-from-a-browser) in the firmware README for the full controls.

#### Join Your Home WiFi

The robot can join an existing 2.4 GHz network instead, so your phone or laptop keeps its internet connection while driving it.

![WiFi tab](../../images/web_wifi.png)

1. Open the robot's page and switch to the **WiFi** tab.
2. Click **Scan for networks** and pick yours (or type its name), enter the password and click **Save and reboot**.
3. Reconnect your device to that network and open `http://hexapod-nougat.local/`, or the address your router gave the robot (the Serial Monitor prints it too).

At every boot the robot tries the saved network for 10 seconds. If it cannot connect, it starts its own `hexapod_nougat` access point as usual, so a mistake never locks you out: join it, open `http://192.168.4.1/` and fix the settings. **Forget network** clears the saved network and reboots into access point mode. On your home network the robot stands up when a client first talks to it (the page loads or a UDP packet arrives) rather than when a device joins its access point.

#### Sending UDP Commands

The hexapod listens on UDP port `1234` (`192.168.4.1` on its own access point, or its address on your network). Four binary packet types share the port, and the **first byte selects the packet type**. All packets are little-endian and unpadded.

| Magic  | Packet          | Size   | Purpose                                         |
| ------ | --------------- | ------ | ----------------------------------------------- |
| `0xA5` | Motion command  | 6-7 B  | Play one of the built-in gaits, optionally at a set speed |
| `0xA6` | Real-time pose  | 44 B   | Stream raw servo positions for all 18 joints    |
| `0xA7` | Session control | 6 B    | Enter/leave real-time mode, relax, keep-alive   |
| `0xA8` | Version query   | 5 B    | Ask for the firmware version; the robot replies |

##### Motion Commands (`0xA5`)

Byte 0 is the magic number, byte 1 the command ID, and bytes 2-5 a 32-bit sequence number. An optional byte 6 sets the gait speed in percent of the tuned speed (20-100; `0` leaves it unchanged). Speed starts at **60 %** after boot, and the **Gait speed** slider on the Drive tab changes it too. See [Motion speed](../../software/hexapod_esp32/README.md#motion-speed).

**Failsafe:** the robot returns to standby if no packet arrives for 500 ms, so keep resending the command while it should move.

| ID  | Action                 |
| --- | ---------------------- |
| 0   | Stop and hold position |
| 1   | Walk forward           |
| 2   | Walk backward          |
| 3   | Walk right at 45°      |
| 4   | Walk right at 90°      |
| 5   | Walk right at 135°     |
| 6   | Walk left at 45°       |
| 7   | Walk left at 90°       |
| 8   | Walk left at 135°      |
| 9   | Fast walk forward      |
| 10  | Fast walk backward     |
| 11  | Turn left in place     |
| 12  | Turn right in place    |
| 13  | Climbing gait forward  |
| 14  | Climbing gait backward |
| 15  | Body rotation — pitch  |
| 16  | Body rotation — roll   |
| 17  | Body rotation — yaw    |
| 18  | Body twist motion      |

**Example (Python):**

```python
import socket
import struct

# 0xA5 (magic), 1 (Walk forward), 0 (sequence number), 60 (speed %)
packet = struct.pack("<BBIB", 0xA5, 1, 0, 60)
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.sendto(packet, ("192.168.4.1", 1234))
```

##### Session Control (`0xA7`)

Same 6-byte layout as a motion command, with an action in byte 1:

| Action | Name  | Effect                                                 |
| ------ | ----- | ------------------------------------------------------ |
| 0      | Exit  | Leave real-time mode, resume LUT playback from standby |
| 1      | Enter | Enter real-time mode, holding the current posture      |
| 2      | Relax | Disable both PWM drivers so the servos go limp; any motion command, pose or Enter wakes them |
| 3      | Ping  | Keep-alive; resets the failsafe timer                  |

##### Real-Time Pose (`0xA6`)

A 44-byte packet carrying raw servo ticks for all 18 joints, which bypasses the motion look-up tables entirely. Receiving one implicitly enters real-time mode, and each joint then slews toward its target by at most `max_step` ticks per 20 ms cycle. If no packet arrives for 1 second the robot eases back to standby and returns to LUT control, so send a ping while idle. Sending a motion command (`0xA5`) also leaves real-time mode, so the two control styles cannot fight over the servos.

##### Version Query (`0xA8`)

The only packet the robot answers: it replies with the protocol version, the firmware version and the build tag. Firmware older than this packet does not answer, so use a receive timeout.

See the [ESP32 UDP command reference](../../software/hexapod_esp32/README.md#udp-command-reference) for the full field layouts, tick scale and examples, and [Robot Config (HTTP)](../../software/hexapod_esp32/README.md#robot-config-http) for `GET /robot_config`, which describes the robot to clients such as Hexapod Link.

**Boot Behavior:** The robot automatically performs a boot sequence (stands up) when a client connects to its access point, or, on your home network, when a client first opens its page or sends it a packet.

### Over-The-Air (OTA) Updates

After the first USB upload, the ESP32 can be updated over WiFi:

1. **Power on** the robot and **connect** to its WiFi network (or the home network it has joined)
2. In Arduino IDE, go to **Tools → Port → Network Ports** and select `hexapod-nougat`
3. Click **Upload** as normal. The servos go limp while the new firmware is written

**Important Notes:**

- OTA is switched off by the first motion command or real-time session from any client, including the Drive tab. Reboot the robot before uploading.
- OTA has no password by default, so anyone on the robot's network can flash it. Define `OTA_PASSWORD` in `config.h` to require one.
- For Pico: Ensure Flash Size includes "FS: 1MB" in board settings for OTA to work.

### Troubleshooting

**Upload fails:**

- Check USB cable (must support data transfer)
- Try different USB port
- Ensure correct board and port selected
- For ESP32: Hold BOOT button during upload

**Servos not responding:**

- Verify battery voltage (should be 7.4V nominal for 2S Li-ion setup)
- Check all servo connections match the wiring diagram
- For ESP32: Verify PCA9685 I2C addresses (default: 0x40 left, 0x41 right)
- For ESP32: Check enable pins (GPIO 19 for left, GPIO 26 for right)
- Test individual servos using `posture_calibration()` function
- Confirm servo pin mappings in `config.h` match your wiring

**WiFi connection issues:**

- Verify the SSID (`src/robots/nougat/robot_config.h`) and password (`config.h`) (default: hexapod_nougat/hexapod_1234 for ESP32, hexapod/hexapod_1234 for Pico)
- By default the hexapod creates its own **Access Point**: connect to it directly
- If it has joined your home network, open `http://hexapod-nougat.local` or the address your router gave it. If it cannot join within 10 s it falls back to its own access point
- Ensure your device supports 2.4GHz WiFi (5GHz not supported)
- Default IP is always `192.168.4.1` when connected to the hexapod's AP

**OTA not working:**

- For ESP32: the first motion command or real-time session (including from the Drive tab) turns OTA off - reboot to re-enable
- Ensure you're connected to the hexapod's WiFi network (or the home network it joined)
- Check firewall settings on your computer
- For Pico: Verify Flash Size setting includes "FS: 1MB"

### Android App

Control your hexapod directly from your Android smartphone:

<a href="https://play.google.com/store/apps/details?id=com.rookiedev.hexapod">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="80"/>
</a>

The app provides an intuitive interface to:

- Connect to your hexapod's WiFi network
- Control movement with on-screen buttons
- Execute all available motion commands
- Monitor connection status

**Requirements:** Android device with WiFi capability

### Desktop Control Software

The [Hexapod Link](https://github.com/rookidroid/hexapod-link) can drive the ESP32 version live through the real-time pose streaming protocol.

## Calibration Guide

Proper calibration is **critical** for smooth walking. Take your time with this step!

### Understanding Servo Positions

All servos should be at 90° (neutral position) when the legs are in the reference positions shown below.

### Calibration Procedure

The ESP32 firmware has a **web-based calibration page**: no editing code or re-uploading firmware. Offsets are saved to the ESP32's flash.

_For the Pico version, adjust `left_offset_ticks` and `right_offset_ticks` in [`config.h`](../../software/hexapod_pico/config.h) and re-upload the firmware instead._

> **Tip:** calibration only trims a few degrees. It works best when every servo horn was fitted with its servo centred: before assembly, plug the servos into the board, open the **Calibrate** tab and click **Enter calibration**. On a freshly flashed board every servo moves to 90°. Then fit each horn with its joint in the neutral pose below.

#### Step 1: Open the Calibrate Tab

1. **Power on**: stand the robot on a box with its legs free, connect the batteries and turn it on. It stands up as soon as you connect
2. **Connect**: join the `hexapod_nougat` WiFi network (password `hexapod_1234`), or use your home network if the robot has joined it
3. **Open the page**: go to `http://192.168.4.1` (or `http://hexapod-nougat.local`) and switch to the **Calibrate** tab

![Calibrate tab](../../images/web_calibrate.png)

#### Step 2: Enter Calibration

1. Click **Enter calibration**
   - The robot moves to its calibration posture: every servo at 90° plus its offset
   - The status light shows **Calibrating**
   - The grid shows all 18 servos as seen from above, facing forward: Left Leg 1-3 on the left, Right Leg 1-3 on the right, front to back; Joint 1-3 run outward from the body (coxa, femur, tibia)

2. **Check Leg Positions**: Compare each leg with the reference images below
   - **Coxa (hip) joint**: Should be perpendicular to body
   - **Femur (thigh) joint**: Should be horizontal
   - **Tibia (shin) joint**: Should form 90° angle with femur

#### Step 3: Adjust Offsets

For each misaligned servo:

1. Use the **+** and **-** buttons (1 tick ≈ 0.44° per click) or type a value. Changes apply immediately; offsets are limited to ±100 ticks
2. Work through **one leg at a time** until every joint matches the neutral pose
3. If a joint needs more than ±25 ticks, its horn is a spline tooth off: switch off, refit the horn one tooth over, and set that offset back near 0

#### Step 4: Save Your Calibration

1. Click **Save to robot** and wait for *Offsets saved to flash!*
   - The offsets survive power cycles; **unsaved changes are lost at the next reboot**
   - The Serial Monitor also prints the offset arrays as a backup
   - **Reload** re-reads the offsets the robot is currently using
   - Calibrations saved in EEPROM by older firmware are imported automatically on first boot
2. Check that every servo horn screw is tight

#### Step 5: Test Walking

Click **Exit** (or switch to the **Drive** tab) and the robot eases back to its standby posture. Put it on the floor and walk it forward from the Drive tab. If walking looks uneven, re-enter calibration and fine-tune.

### Reference Images

**Front View**

![calibration_1](./images/calibration_1.jpg)

**Top View**

![calibration_2](./images/calibration_2.jpg)

### Calibration Tips

- **Use the web interface**: Much faster than editing code and re-uploading
- **Start with one leg**: Calibrate completely before moving to the next
- **Make small adjustments**: Use the +/- buttons for precise control (±1 tick per click)
- **Real-time feedback**: Servos respond immediately as you adjust values
- **Save your work**: Don't forget to click **Save to robot** when done!
- **Check screw tightness**: Loose servo horns will affect calibration
- **Servo horn position**: If offsets exceed ±25 ticks, consider repositioning the servo horn physically

## Related Projects

| Project | What it is |
| ------- | ---------- |
| [Hexapod Link](https://github.com/rookidroid/hexapod-link) | Desktop application that drives the robot live over the real-time pose protocol |
| [Hexapod Android app](https://play.google.com/store/apps/details?id=com.rookiedev.hexapod) | Phone controller for the built-in gaits |
| [Hexapod Controller Board](https://rookidroid.com/product/hexapod-controller-board-mochi-esp32/) | The ESP32 controller board this build is designed around |
| [ESP32 firmware README](../../software/hexapod_esp32/README.md) | Firmware internals and the full UDP protocol reference |

## Contributing

Issues and pull requests are welcome — bug reports, print-setting tweaks, new gaits and documentation fixes all help. A few things that make a pull request easy to merge:

- Say which hardware you tested on (controller board, servo model, firmware branch).
- Match the existing style of the Arduino sketch tabs in `software/hexapod_esp32/` and `software/hexapod_pico/`.
- Regenerate `motion.h` with the path tool instead of hand-editing the look-up tables.

## License

This project is licensed under the **GNU General Public License v3.0** — see [LICENSE](../../LICENSE) for the full text.

Copyright (C) 2024 - PRESENT rookidroid.com

## Support

- Website: [rookidroid.com](https://rookidroid.com/)
- Email: [info@rookidroid.com](mailto:info@rookidroid.com)
- Bugs and build questions: [GitHub Issues](https://github.com/rookidroid/hexapod/issues)
