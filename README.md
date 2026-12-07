# ESP-NOW Magic Bridge and hover motors

Firmware for the USB ESP32 bridge and the rover motor boards. This is **not** ROS 2. Flash it in Arduino IDE.

ROS 2 lives on the `main` branch. This `ESPNOW_bridge` branch is Arduino-only.

Sketches are in `ESP32_code/`. Open the **folder** in Arduino IDE (sketch name must match the folder). GitHub files under `HoverMotorControl/` and `HoverMotorControl_noespnow/` have **no `.ino` extension** — copy the file to `HoverMotorControl.ino` / `HoverMotorControl_noespnow.ino` inside that same folder before opening it, or Arduino will not treat it as a sketch.

| Sketch | Board | Flash when | What it does |
|---|---|---|---|
| `ESPNOW_sketch_forriley` | USB ESP32 (laptop) | Arm only | Serial JSON → ESP-NOW `devCode` 1 → RoArm MAC, channel 1 |
| `ESPNOW_sketch_forriley_dual` | USB ESP32 (laptop) | Arm + rover | Same, plus `devCode` 2 / `2:` prefix, `ping` / `ping 2`, ACK rtt stats |
| `HoverMotorControl` | Rover ESP32 | Wireless drive | ESP-NOW `devCode` 2 receiver; PWM / DIR / analog BRAKE / SPEED pulse pins; optional dump GPIO |
| `HoverMotorControl_noespnow` | Arduino Nano | Bench test, no radio | USB serial JSON; ZS-X11H **SPEED / DIR / STOP / S** (open-drain DIR/STOP) |

Serial: **115200**. Do not open Serial Monitor and `ros2 launch roarm_driver espnow_arm.launch.py` on the same port at once.

Do **not** flash `HoverMotorControl` on the USB Magic Bridge. That sketch is the rover. Pair it with `ESPNOW_sketch_forriley_dual` on the bridge (channel 1). Paste the rover ESP32 MAC into the dual sketch `roverMacAddress` (the rover prints its MAC at boot).

`left` / `right` and `lin` / `ang` are **-1.0 .. 1.0**. Start small, wheels off the ground. PWM is capped (`PWM_MAX = 200`) until the drive is trusted.

## HoverMotorControl (rover ESP32, ESP-NOW)

Pins in the sketch (change them if electrical wired differently). Avoid GPIO 6–11 (flash). 34–39 are input-only (ok for SPEED).

| Side | PWM | DIR | BRAKE (PWM) | SPEED (pulses) |
|---|---|---|---|---|
| Left | 18 | 19 | 21 | 34 |
| Right | 23 | 22 | 5 | 35 |

Dump solenoid: GPIO 4. `RIGHT_INVERT` is true so chassis-mirrored wheels both go “forward.” SPEED pulses are counted only; they are not closed-loop RPM.

This sketch **drives DIR high/low and PWMs BRAKE**. That matches an analog-brake layout, not the ZS-X11H bench pinout (use the Nano sketch for SPEED / DIR / STOP / S).

Laptop Serial Monitor on the **bridge** (115200), examples:

```
ping 2
{"dev":2,"left":0.4,"right":0.4}
{"dev":2,"lin":0.3,"ang":0.1}
{"dev":2,"stop":1}
{"dev":2,"brake":200}
{"dev":2,"dump":1}
```

If no packet for `COMMAND_TIMEOUT_MS` (400 ms) while motors are live, both wheels halt with brake.

## HoverMotorControl_noespnow (Arduino Nano, USB serial)

Bench firmware for the ZS-X11H driver: PWM on SPEED, open-drain DIR and STOP (float vs GND — never drive 5 V into those pins), S pulse count on INT0/INT1. Commands ramp (`ACCEL_PER_SEC` / `DECEL_PER_SEC`) instead of jumping. `COMMAND_TIMEOUT_MS = 0` holds the last command until you send another.

Serial Monitor: 115200, line ending **Newline**. One command, then Enter.

```
ping
{"left":0.25,"right":0.25}
{"left":-0.2,"right":-0.2}
{"lin":0.2,"ang":0}
{"lin":0,"ang":0.15}
{"stop":1}
```

| Side | SPEED (PWM ~4 kHz) | DIR | STOP | S |
|---|---|---|---|---|
| Left | D9 | D4 | D7 | D2 |
| Right | D10 | D8 | D12 | D3 |

Do not use D0/D1 (USB serial). Every second it prints `S Hz L=… R=…` from the S pins.

`stop` sets PWM to 0, then after `DIR_SETTLE_MS` grounds STOP (coast). `RIGHT_INVERT` is true, same as the ESP32 sketch.

## Copy onto the laptop for Arduino IDE

If you prefer sketches outside git, copy to `C:\Arduino\`:

- `ESP32_code/ESPNOW_sketch_forriley/`
- `ESP32_code/ESPNOW_sketch_forriley_dual/`
- `ESP32_code/HoverMotorControl/`
- `ESP32_code/HoverMotorControl_noespnow/`
