# Hexapod ESP32 Firmware

Arduino-based firmware for the ESP32-powered hexapod robot controller, shared by every robot in the family ([Nougat](../../robots/nougat/), [Mochi](../../robots/mochi/) and [Macaroon](../../robots/macaroon/)). Supports WiFi control via UDP commands, OTA updates, and 18-servo coordination through dual PCA9685 PWM drivers.

## Features

- **WiFi Control**: Joins your WiFi network, or falls back to its own access point, with a UDP command interface
- **Web Controller**: Drive, calibrate and set up WiFi from any browser, in a light or dark (cockpit) theme that matches [Hexapod Link](https://github.com/rookidroid/hexapod-link)
- **Binary UDP Protocol**: Fast and efficient binary packet structure for motion control
- **18-Servo Control**: Dual PCA9685 PWM drivers (I2C) for coordinated leg movement
- **OTA Updates**: Wireless firmware updates over WiFi
- **Motion Library**: Pre-programmed gaits and movements
- **Non-blocking Motion Engine**: Gaits, streamed poses and every transition between them run from one tick-driven engine, so the web UI, OTA and failsafes stay responsive while walking
- **Event-Driven Boot**: Automatic boot sequence when a client connects (or, on your network, first talks to the robot)

## Hardware Requirements

- ESP32 Dev Module
- [Hexapod Controller Board (ESP32)](https://rookidroid.com/product/hexapod-controller-board-esp32/) - ESP32-based controller with dual PCA9685 PWM drivers
- 18× Servos (3 per leg × 6 legs)

## Dependencies

Install these libraries through Arduino Library Manager:

| Library | Purpose | Link |
|---------|---------|------|
| arduino-esp32 | ESP32 board support | [GitHub](https://github.com/espressif/arduino-esp32) |
| Adafruit_PWMServoDriver | PCA9685 control | [GitHub](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library) |
| AsyncUDP | Non-blocking UDP | Included with arduino-esp32 |
| ArduinoOTA | OTA updates | Included with arduino-esp32 |
| Preferences | Calibration storage (NVS) | Included with arduino-esp32 |
| EEPROM | One-time import of older calibrations | Included with arduino-esp32 |
| WebServer | Web page (drive, calibration, WiFi) | Included with arduino-esp32 |
| ESPmDNS | `hexapod-<robot>.local` name and OTA discovery | Included with arduino-esp32 |

## Quick Start

### 1. Setup Arduino IDE

1. Install [Arduino IDE 2.x](https://www.arduino.cc/en/software)
2. Install ESP32 board support following [this guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)
3. Install required libraries via Library Manager (Sketch → Include Library → Manage Libraries)

### 2. Select Your Robot

Open `robot.h` and leave exactly one robot uncommented:

```cpp
// #define ROBOT_NOUGAT
// #define ROBOT_MOCHI
#define ROBOT_MACAROON
```

This picks the robot's motion tables and settings from `src/robots/<name>/`:

| Robot | `robot.h` define | WiFi SSID | `DELAY_MS` |
|-------|------------------|-----------|------------|
| Nougat | `ROBOT_NOUGAT` | `hexapod_nougat` | 12 |
| Mochi | `ROBOT_MOCHI` | `hexapod` | 12 |
| Macaroon | `ROBOT_MACAROON` | `hexapod_macaroon` | 25 |

`DELAY_MS` is the time between LUT frames. The frame period is now exactly
`DELAY_MS`: earlier firmware also spent ~10 ms per frame on a 100 kHz I2C bus,
so gaits play faster than before, most noticeably on Nougat and Mochi. Raise
`DELAY_MS` in `src/robots/<name>/robot_config.h` if a gait feels rushed.

With `arduino-cli`, you can pick the robot without editing the file:
`arduino-cli compile --fqbn esp32:esp32:esp32 --build-property "compiler.cpp.extra_flags=-DROBOT_MOCHI"`.

#### Per-robot packages

Each [GitHub release](https://github.com/rookidroid/hexapod/releases) also has
a ready-to-open sketch for every robot, `hexapod_<robot>_<version>.zip`. Unzip
it and open `hexapod_<robot>/hexapod_<robot>.ino`: `robot.h` is already set and
only that robot's tables are included, so you can skip this step.

To build the packages yourself, run `python software/package_esp32.py` from
the repository root. It writes a folder and a zip for every robot into `dist/`.
Name robots to package only those (`python software/package_esp32.py nougat`),
and pass `--no-zip` to write just the folders. Each package's `version.h` has
`FIRMWARE_BUILD` set to the package version (see [Firmware version](#firmware-version)).

### 3. Configure Hardware

Edit `config.h` if your wiring or WiFi password differs:

```cpp
// Servo pin mappings
static int left_legs[3][3] = { { 1, 2, 3 }, { 5, 6, 7 }, { 9, 8, 10 } };
static int right_legs[3][3] = { { 10, 9, 8 }, { 13, 14, 15 }, { 7, 6, 5 } };

// WiFi password (the SSID is set per robot in src/robots/<name>/robot_config.h)
#define APPSK "hexapod_1234"
```

### 4. Upload Firmware

1. Connect ESP32 via USB
2. Select **Tools → Board → ESP32 Dev Module**
3. Select correct COM port
4. Click **Upload**
5. Monitor Serial output (115200 baud) for IP address

### 5. Control the Robot

1. Connect to the robot's WiFi network (see the table above, password: `hexapod_1234`)
2. Robot will automatically perform boot sequence when client connects
3. Drive it from a browser at `http://192.168.4.1/` (see below), or send UDP commands to `192.168.4.1:1234`

The addresses here are for the robot's own access point. To put the robot on
your home network instead, see [Join a WiFi Network](#join-a-wifi-network).

## Join a WiFi Network

Out of the box the robot is its own access point. It can join an existing WiFi
network instead, so your phone or laptop stays on that network while driving it:

![WiFi tab](../../images/web_wifi.png)

1. Open the robot's page and switch to the **WiFi** tab. The top of the tab shows
   the current mode, network, address, hostname and signal.
2. **Scan for networks** and pick yours, or type its name. Enter the password
   (blank for an open network) and press **Save and reboot**.
3. The robot restarts and joins the network. Reconnect your device to that
   network and open `http://hexapod-<robot>.local/` (e.g.
   `http://hexapod-nougat.local/`), or the address your router gave the robot.
   The serial monitor also prints it.

At every boot the robot tries the saved network for `WIFI_STA_TIMEOUT_MS`
(10 s). If it cannot connect (wrong password, router off, out of range) it
starts its own access point as usual, so a mistake never locks you out: join
the access point, open `http://192.168.4.1/` and fix the settings. **Forget
network** on the WiFi tab clears the saved network and reboots into access
point mode.

On your network the robot stands up when a client first talks to it (the page
loads or a UDP packet arrives) rather than when a device joins its access point.
UDP commands go to the robot's address on that network, port 1234.

> Only 2.4 GHz networks work: the ESP32 has no 5 GHz radio. `.local` names
> need mDNS, which Windows, macOS, iOS and recent Android resolve; otherwise use
> the IP address.

## Drive from a Browser

The robot serves its own controller page, so a phone, tablet or laptop can drive
it with nothing installed.

![Drive tab](../../images/web_drive.png)

1. Connect to the robot's WiFi network and open `http://192.168.4.1/` (or the
   robot's address on [your network](#join-a-wifi-network)). The page
   opens on the **Drive** tab, a control panel that fills the whole window.
2. **Hold** to move, and slide your finger between zones without lifting it:
   - The **dial** (right) walks in eight directions on its inner ring. The outer
     ring does fast forward/backward at the top and bottom, and turns in place
     at the sides. The centre is Stop.
   - The **grid** (left) plays the body moves (rotate X/Y/Z, twist) and the
     climbing gait.
   - Let go and the robot settles back to standby.
3. On a keyboard, **W A S D** or the arrow keys walk (two at once for the
   diagonals), **Q** and **E** turn, and **Space** stops.
4. **Relax** cuts power to the servos so the robot sags to the ground. **Wake**,
   or any control, powers them again.
5. **Gait speed** sets how fast the gaits play (see [Motion speed](#motion-speed)).

The header shows the robot's name and the network it is on, and a status light:
green **Idle** when linked, pulsing yellow while **Driving** or **Calibrating**,
grey when **Relaxed** and red **Offline** when the robot does not answer. The
button at the far right switches between the light and dark (cockpit) themes;
until it is used the page follows the device's own setting.

![Drive tab, dark theme](../../images/web_drive_dark.png)

Landscape gives the Android app's layout, with the speed slider and buttons
between the two pads; in portrait they stack. Tap **Full screen** to hide the
browser bars on Android, iPad and desktop. iPhone Safari has no full-screen
mode: use **Share > Add to Home Screen** and open the page from the icon instead.

While a control is held the page resends the command every 150 ms over HTTP
(`POST /motion`), and the robot's usual 500 ms failsafe applies: if the phone
drops off the WiFi or the page goes to the background, the robot stops by
itself. The gait speed is sent with every move. Driving from the page and from
a UDP remote at the same time makes them fight over the robot; the last command
wins.

## How to Calibrate

The firmware includes a web-based calibration interface to easily adjust servo offsets without recompiling code. These offsets are saved to the ESP32's flash (NVS). Calibrations saved by older firmware in EEPROM are imported automatically on first boot.

![Calibrate tab](../../images/web_calibrate.png)

### Calibration Steps:

1. Power on the hexapod and connect your device to its WiFi network (see [Select Your Robot](#2-select-your-robot)).
2. Open a web browser, navigate to `http://192.168.4.1/` and switch to the **Calibrate** tab.
3. Click the **Enter calibration** button. The robot will move to its neutral calibration posture.
4. Use the `+` and `-` buttons (or type a value) for each joint to fine-tune the positions. Legs are named Right/Left Leg 1-3 from front to back, and joints 1-3 outward from the body (coxa, femur, tibia). Offsets are servo ticks, about 0.44° each, limited to ±100. Every change applies at once.
   - The goal is to align the legs such that the coxa (shoulder) is parallel to the body, the femur (thigh) is horizontal, and the tibia (calf) is vertical.
   - Adjust the offsets until all legs are perfectly aligned and the robot stands evenly.
5. Once satisfied with the posture, click **Save to robot**. This will permanently save the calibration values to flash; unsaved offsets are lost at the next reboot. **Reload** re-reads the offsets the robot is currently using.
6. Click **Exit**, or switch to the **Drive** tab. The robot eases back to its standby posture.

*Note: You no longer need to manually edit offsets in `config.h`. If you wish to backup your offsets, the web interface will print the configured arrays to the Serial Monitor when you click save.*

## UDP Command Reference

Four binary packet types share port 1234. The **first byte selects the
protocol**, so the firmware dispatches on the magic number before it checks the
length (the motion and session packets are both 6 bytes).

| Magic | Packet | Size | Purpose |
|-------|--------|------|---------|
| `0xA5` | Motion command | 6 or 7 B | Play one of the built-in gait LUTs, optionally at a set speed |
| `0xA6` | Real-time pose | 44 B | Stream raw servo positions for all 18 joints |
| `0xA7` | Session control | 6 B | Enter/leave real-time mode, relax, keep-alive |
| `0xA8` | Version query | 5 B | Ask for the firmware version; the robot replies |

All packets are little-endian and unpadded (`#pragma pack(1)`). Packets with any
other magic byte or the wrong length are ignored; the old plain-text commands
(`":walk0:"` and so on) are no longer accepted.

### Motion command (`0xA5`)

- **Byte 0**: Magic number (`0xA5`)
- **Byte 1**: Command ID (see enum below)
- **Bytes 2-5**: Sequence number (32-bit unsigned integer)
- **Byte 6** *(optional)*: Playback speed in percent (see [Motion speed](#motion-speed))

| Command ID | Action |
|------------|--------|
| 0 | Standby |
| 1 | Walk forward |
| 2 | Walk backward |
| 3-5 | Walk right (45°/90°/135°) |
| 6-8 | Walk left (45°/90°/135°) |
| 9-10 | Fast walk (forward/backward) |
| 11-12 | Rotate in place (left/right) |
| 13-14 | Climbing gait (forward/backward) |
| 15-17 | Body rotation (pitch/roll/yaw) |
| 18 | Body twist motion |

**Failsafe:** the robot returns to standby if no UDP packet arrives for 500 ms
(`MOTION_TIMEOUT_MS`), so keep resending the command while it should move.

Gaits change only at the start or midpoint of a cycle, and always pass through
the standby posture on the way to the next gait.

#### Motion speed

The 7-byte form appends a speed byte that sets how fast the gait LUTs play, as a
percentage of the robot's tuned frame rate (`DELAY_MS`). Values are clamped to
20-100 %; a gait at 50 % takes twice as long per cycle. The servos are still
updated every `DELAY_MS`: below 100 % the firmware blends between adjacent LUT
frames, so slow gaits stay smooth instead of stepping from frame to frame. `0`
leaves the speed unchanged, and the 6-byte form never
touches it. Only gait playback follows the speed: the transitions between gaits
keep their pace so the robot still stops promptly.

The speed starts at **60 %** after boot (`MOTION_SPEED_DEFAULT_PCT` in
`config.h`), so clients that only send the 6-byte form walk at 60 % unless the
speed is raised. It can also be set from the **Gait speed** slider on the web
page at `http://192.168.4.1/`; a client sending 7-byte packets, such as the
[arcade remote](https://github.com/rookidroid/remote-arcade), overrides it with
every packet. The setting is not saved across reboots.

#### Example (Python)

```python
import socket
import struct

# 0xA5 (magic), 1 (Walk forward), 0 (sequence), 60 (speed %)
packet = struct.pack("<BBIB", 0xA5, 1, 0, 60)
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.sendto(packet, ("192.168.4.1", 1234))
```

### Real-time pose (`0xA6`)

Streams servo positions directly, bypassing the motion LUTs. Used by the
[hexapod-robot-simulator](https://github.com/rookidroid/hexapod-robot-simulator)
to drive the robot live, from a single joint up to a whole-body pose.

| Offset | Type | Field | Notes |
|--------|------|-------|-------|
| 0 | `uint8` | magic | `0xA6` |
| 1 | `uint8` | flags | bit 0: snap immediately instead of obeying the slew limit |
| 2 | `uint16` | max_step | Per-joint slew limit in ticks per 20 ms cycle (0 = default, 8) |
| 4 | `uint32` | seq_num | Sequence number |
| 8 | `int16[6][3]` | ticks | Servo ticks, leg-major |

Leg order matches the motion LUTs: right front, right middle, right back, left
front, left middle, left back. Joint order is coxa, femur, tibia. Ticks use the
same scale as the LUTs (`SERVOMIN` 102 … `SERVOMAX` 512, mid 307), before
calibration: the saved per-joint offset is added on the robot, exactly as it is
for LUT playback. Ticks are clamped on arrival to the window that stays within
`SERVOMIN`…`SERVOMAX` after that offset, so calibration never costs a joint any
travel.

Receiving a pose packet implicitly enters real-time mode from whatever posture
the robot holds, even mid-gait. Each control cycle every joint moves toward its
target by at most `max_step` ticks, so a large jump becomes a controlled slew
rather than a step input to 18 servos at once.

**Ordering:** UDP can reorder packets. A pose whose `seq_num` is up to 63 behind
the newest one received is dropped. A bigger step back is taken as a client
restart and accepted. The window resets on `RT_ENTER`.

**Failsafe:** if no packet arrives for 1 s the robot eases back to standby and
returns to LUT control. Send a keep-alive (below) while idle.

### Session control (`0xA7`)

| Offset | Type | Field |
|--------|------|-------|
| 0 | `uint8` | magic (`0xA7`) |
| 1 | `uint8` | action |
| 2 | `uint32` | seq_num |

| Action | Name | Effect |
|--------|------|--------|
| 0 | Exit | Leave real-time mode, resume LUT playback from standby |
| 1 | Enter | Enter real-time mode, holding the current posture |
| 2 | Relax | Disable both PWM drivers so the servos go limp; any motion command, pose or Enter wakes them |
| 3 | Ping | Keep-alive; resets the failsafe timer |

Sending a motion command (`0xA5`) also leaves real-time mode, so the two control
styles cannot fight over the servos.

#### Example (Python)

```python
import socket
import struct

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
addr = ("192.168.4.1", 1234)

# Enter real-time mode
sock.sendto(struct.pack("<BBI", 0xA7, 1, 0), addr)

# Hold the standby posture (matches lut_standby)
ticks = [307, 239, 273] * 3 + [307, 375, 341] * 3
sock.sendto(struct.pack("<BBHI" + "h" * 18, 0xA6, 0, 8, 1, *ticks), addr)
```

### Version query (`0xA8`)

The only packet the robot answers. The reply goes back to the address and port
the query came from.

| Offset | Type | Field |
|--------|------|-------|
| 0 | `uint8` | magic (`0xA8`) |
| 1 | `uint32` | seq_num |

Reply (9-byte header, then the build tag):

| Offset | Type | Field | Notes |
|--------|------|-------|-------|
| 0 | `uint8` | magic | `0xA8` |
| 1 | `uint32` | seq_num | Copied from the query |
| 5 | `uint8` | protocol | `PROTOCOL_VERSION` in `protocol.h` |
| 6 | `uint8` | major | Firmware version, see [Firmware version](#firmware-version) |
| 7 | `uint8` | minor | |
| 8 | `uint8` | patch | |
| 9 | `char[]` | build | `FIRMWARE_BUILD`, UTF-8, unterminated; runs to the end of the datagram |

A query is not control input: it does not reset the motion or real-time
failsafe timers and does not disable OTA. Firmware older than this packet does
not answer, so use a receive timeout and treat silence as "unknown version".

```python
import socket
import struct

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.settimeout(0.5)
sock.sendto(struct.pack("<BI", 0xA8, 7), ("192.168.4.1", 1234))

data, _ = sock.recvfrom(64)
magic, seq, protocol, major, minor, patch = struct.unpack_from("<BIBBBB", data)
print(f"firmware {major}.{minor}.{patch} ({data[9:].decode()}), protocol {protocol}")
```

> **Note:** packets are not echoed or logged to serial by default. Build with
> `HEXAPOD_DEBUG` set to 1 in `config.h` to log and echo motion and session
> packets. Pose packets are never logged: at 50 Hz the logging would saturate
> the serial port and stall the UDP task.

## Robot Config (HTTP)

`GET http://192.168.4.1/robot_config` describes the robot the firmware was built
for, so a client such as [Hexapod Link](https://github.com/rookidroid/hexapod-link)
can model and drive it without its own copy of every robot's config:

```json
{
  "protocol": 1,
  "firmware": {"version": "3.3.0", "build": "v3.3.0"},
  "name": "nougat",
  "ssid": "hexapod_nougat",
  "wifi_mode": "ap",
  "delay_ms": 12,
  "servo": {"min": 102, "mid": 307, "max": 512},
  "speed": {"min": 20, "max": 100, "default": 60, "current": 60},
  "commands": ["standby", "walk0", "walk180", "...", "twist"],
  "geometry": {"name": "nougat", "label": "Nougat", "legMountX": ["..."], "...": "..."}
}
```

- `protocol` is `PROTOCOL_VERSION` in `protocol.h`.
- `ssid` is the robot's own access point name; `wifi_mode` is `"ap"` when the
  robot runs it, `"sta"` when it has joined a saved network.
- `firmware` is the [firmware version](#firmware-version) and build tag.
- `commands` lists the motion names in `RobotCommand` order: a name's index is
  the command ID for a `0xA5` packet.
- `geometry` is the robot's `software/path_tool/robots/<name>.json` (leg mounts,
  link lengths, `legScale`, postures, gait radii and joint limits), compiled in
  from `src/robots/<name>/robot_geometry.h`. After editing the JSON, refresh the
  header with `python generate_motion.py <name>` (or `--geometry-only` to leave
  the LUTs alone).

The other HTTP routes back the web page's drive, calibration and WiFi tabs:

| Route | Method | Purpose |
| --- | --- | --- |
| `/enter_calibration` | GET | Enter calibration mode; returns the offsets |
| `/exit_calibration` | GET | Leave calibration mode |
| `/get_offsets` | GET | `{"left":[[..],[..],[..]],"right":[[..],[..],[..]]}` |
| `/set_offsets` | POST | Apply offsets (same JSON; calibration mode only, each clamped to +/-100) |
| `/save_offsets` | POST | Save the offsets to flash |
| `/get_speed` | GET | `{"speed":N}` |
| `/set_speed?pct=N` | POST | Set the LUT playback speed; returns `{"speed":N}` |
| `/motion?id=N[&pct=S]` | POST | Play motion `N` (index into `commands`), optionally at speed `S`; same effect and 500 ms failsafe as a `0xA5` packet. Returns `{"motion":N,"speed":S}`; 409 in calibration mode |
| `/relax` | POST | Cut PWM drive so the servos go limp, like session action Relax; 409 in calibration mode |
| `/wifi_status` | GET | `{"mode":"ap"\|"sta","ssid":..,"ip":..,"rssi":..,"saved":..,"ap_ssid":..,"hostname":..,"timeout_ms":..}`; `rssi` only when joined, the saved password is never returned |
| `/wifi_scan` | GET | Networks in range: `[{"ssid":..,"rssi":N,"secure":bool}]`, strongest first (blocks for a few seconds) |
| `/wifi_config` | POST | Form fields `ssid`, `password`: save the network and reboot to join it. A blank password re-saving the same SSID keeps the stored one |
| `/wifi_forget` | POST | Clear the saved network and reboot into access point mode |

## Firmware Version

`version.h` holds the firmware version, `FIRMWARE_VERSION_MAJOR`, `_MINOR` and
`_PATCH`. Bump it by hand when releasing: major for changes that break clients
or saved calibrations, minor for new features, patch for fixes and tuning.
`FIRMWARE_BUILD` is a free-form tag, `"dev"` in the repository; the release
packages set it to the package version (the git tag, or `git describe`).

The version is printed on the serial port at boot, returned by the
[version query](#version-query-0xa8) and included in `GET /robot_config`.

## OTA Updates

After initial USB upload, use OTA for wireless updates:

1. Power on robot and connect to its WiFi (or the network it has joined)
2. In Arduino IDE: **Tools → Port → Network Ports**, then select `hexapod-<robot>` (e.g. `hexapod-macaroon`)
3. Upload as normal. The servos go limp while the new firmware is written
4. Note: OTA is disabled after the first motion command or real-time session (reboot to re-enable)

OTA has no password by default, so anyone who joins the robot's access point,
or shares the network the robot has joined, can flash it. Define `OTA_PASSWORD`
in `config.h` to require one. The same goes for the web page, including its
WiFi settings.

## File Structure

```text
hexapod_esp32/
├── hexapod_esp32.ino    # setup() / loop() and the shared system state
├── motion_control.ino   # PWM drivers, motion engine, every write to a servo
├── realtime.ino         # Real-time pose streaming and its slew limiter
├── network.ino          # WiFi (saved network or AP), mDNS, OTA, UDP, packet parsing
├── calibration.ino      # Servo offsets loaded from / saved to flash (NVS)
├── web_ui.ino           # HTTP routes: drive, calibration, speed, WiFi, /robot_config
├── hexapod.h            # Shared state and module interfaces
├── protocol.h           # UDP packet layouts and magic numbers
├── version.h            # Firmware version and build tag
├── web_page.h           # Drive, calibration and WiFi page served from flash
├── config.h             # Hardware config, pin mappings, calibration
├── robot.h              # Selects the robot the firmware is built for
├── motion.h             # Includes the selected robot's motion tables
├── robot_geometry.h     # Includes the selected robot's geometry JSON
├── src/robots/<name>/
│   ├── robot_config.h   # Robot-specific settings (WiFi SSID, DELAY_MS)
│   ├── robot_geometry.h # Geometry served at /robot_config (generated by path_tool)
│   └── motion.h         # Motion lookup tables (generated by path_tool)
└── README.md            # This file
```

[`../package_esp32.py`](../package_esp32.py) copies this sketch into one
`hexapod_<robot>/` sketch per robot (see [Per-robot packages](#per-robot-packages)).

The `.ino` files are Arduino sketch tabs: the build concatenates them into one
translation unit, so the `static` tables in `config.h` and `motion.h` exist once
and every module sees the same calibration offsets. Types used in function
signatures belong in `hexapod.h`, because the build hoists each tab's function
prototypes above that tab's own declarations.

Only the main loop writes to the servos. The UDP task records requests
(`next_motion_idx`, `realtime_mode`, `relax_requested`, the streamed pose) and
`serviceMotionEngine()` acts on them at its next tick, starting every transition
from `pose_current`, the pose last written to the servos.

## Configuration Parameters

Key constants in `config.h`:

```cpp
// Servo timing (DELAY_MS, the delay between LUT steps, is per robot in robot_config.h)
const uint16_t SERVO_INIT_DELAY_MS = 50;    // Boot sequence delay
const uint8_t TRANSITION_TICK_STEP = 6;      // Transition smoothness
#define MOTION_TIMEOUT_MS 500                // LUT failsafe
#define REALTIME_TIMEOUT_MS 1000             // Real-time failsafe

// Hardware
const uint8_t LEFT_PWM_ADDRESS = 0x40;       // Left PCA9685 I2C address
const uint8_t RIGHT_PWM_ADDRESS = 0x41;      // Right PCA9685 I2C address
const uint8_t LEFT_PWM_ENABLE_PIN = 19;      // Left driver enable (active LOW)
const uint8_t RIGHT_PWM_ENABLE_PIN = 26;     // Right driver enable (active LOW)
const uint32_t I2C_CLOCK_HZ = 400000;        // I2C bus speed
const uint32_t PCA9685_OSC_HZ = 25000000;    // Tune if servo angles are off

// Calibration
const int CALIBRATION_MAX_OFFSET = 100;      // Largest accepted offset (ticks)

// WiFi
#define WIFI_STA_TIMEOUT_MS 10000            // Wait for the saved network before starting the AP
```

## Troubleshooting

### WiFi connection issues

- Verify the SSID in `src/robots/<name>/robot_config.h` and the password in `config.h`
- Check serial monitor for IP address (192.168.4.1 in access point mode)
- If the robot joined your network but `hexapod-<robot>.local` does not resolve, use the IP address from the serial monitor or your router
- If it should join your network but keeps starting its access point, check the saved network and password on the **WiFi** tab and that the network is 2.4 GHz
- Ensure client device supports 2.4GHz WiFi

### Servos not moving

- Check PWM driver I2C addresses match hardware (0x40, 0x41)
- Verify enable pins are connected correctly (active LOW)
- Confirm servo pin mappings in `config.h`
- Test individual servos with `posture_calibration()` function

### OTA not visible

- OTA only works before first motion command
- Reboot robot to re-enable OTA
- Ensure connected to robot's WiFi network
- Check firewall settings on upload computer

## Adding Custom Motions

1. Add the path to `gen_luts()` in [`../path_tool/generate_motion.py`](../path_tool/generate_motion.py) so it is generated for every robot
2. Regenerate the LUTs with `python generate_motion.py --all`, which rewrites each `src/robots/<name>/motion.h`
3. Add a command ID before `CMD_COUNT` in `protocol.h`, then the matching entry at the same position in `motion_config[]` in `motion_control.ino` (a `static_assert` checks the counts match):

```cpp
const MotionConfig motion_config[] = {
  // ... existing motions ...
  { "mymotion", lut_mymotion_length, lut_mymotion }
};
```

## License

Copyright (C) 2024 - PRESENT rookidroid.com

## Support

- Website: [rookidroid.com](https://rookidroid.com/)
- Email: [info@rookidroid.com](mailto:info@rookidroid.com)
