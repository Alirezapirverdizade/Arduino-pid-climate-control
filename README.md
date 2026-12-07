# Adaptive Climate Control on Arduino Uno (PID + Relay Auto-Tune)

A temperature and humidity controller for a small greenhouse enclosure, written for an Arduino Uno (ATmega328P). Temperature is regulated by a PID loop that drives a heater through PWM; the PID gains can be found automatically with a relay-feedback auto-tuner. Humidity uses a simpler hysteresis (on/off) controller.

## Background

My undergraduate final project in electrical engineering was a discrete PID temperature controller for a greenhouse on an Arduino Uno. I simulated it in Proteus and then built and tested it in hardware.

This repository is a later extension of that project, written to go further than the original: relay-feedback auto-tuning, anti-windup, a filtered derivative, fault handling and a second control loop for humidity. It is new code, not the original project code.

| | Original project | This repository |
|---|---|---|
| Status | Built and tested in hardware | Compiles; not yet bench-tested |
| Board | Arduino Uno (ATmega328P) | Arduino Uno (ATmega328P) |
| Control | Discrete PID | PID with auto-tuning and anti-windup |
| Scope | Temperature | Temperature (PID) and humidity (hysteresis) |

## Status

The sketch compiles and links for the ATmega328P against the Arduino AVR core and the Adafruit DHT, Adafruit Unified Sensor and LiquidCrystal_I2C libraries. It uses about 59% of flash (19,160 of 32,256 bytes) and 37% of SRAM (765 of 2,048 bytes). A GitHub Actions workflow re-checks the build on every push.

I have not yet run this version on hardware. Wiring, the LCD's I2C address and the DHT22's timing still need a bench test.

## What the code does

| Feature | Where it is |
|---|---|
| PID temperature loop driving the heater by PWM | `computePID()`, `applyTemperatureControl()` |
| Anti-windup: the integral stops growing while the output is saturated | `computePID()` |
| Derivative taken on the measurement, so a setpoint change does not cause a kick | `computePID()` |
| Low-pass filter on the derivative to reduce sensor noise | `computePID()`, `DERIV_FILTER_ALPHA` |
| Relay-feedback auto-tune: estimates the ultimate gain Ku and period Pu | `runAutoTuneStep()`, `finishAutoTune()` |
| Gains from the Ziegler–Nichols "no overshoot" rule (Kp = 0.2 Ku, Ti = Pu/2, Td = Pu/3) | `finishAutoTune()` |
| Hysteresis control for humidity, for comparison with PID | `applyHumidityControl()` |
| Gains and setpoints saved in EEPROM across power cycles | `saveSettingsToEEPROM()`, `loadSettingsFromEEPROM()` |
| Sensor timeout: outputs switch off and an alarm sounds | `safeShutdownOutputs()`, `handleAlarms()` |

### How the auto-tuner works

During auto-tune the PID is replaced by an on/off relay around the setpoint: the heater goes to a high level below the setpoint and a low level above it, with a 0.3 °C band to avoid switching on noise. This produces a steady oscillation. From it the code measures the period Pu and the oscillation half-amplitude a. With relay half-amplitude d, the relay behaves approximately like a gain of 4d / (πa), which estimates Ku. I chose the "no overshoot" rule because the heater can only add heat, so overshoot is slow to recover.

## Hardware

| Component | Uno pin | Notes |
|---|---|---|
| DHT22 data | D2 | 10 kΩ pull-up to VCC if the breakout has none |
| Heater (through MOSFET or SSR) | D9 (PWM) | Never drive a heater directly from a pin |
| Cooling fan | D10 (PWM) | Through a transistor or MOSFET |
| Humidifier relay | D6 | Active LOW |
| Dehumidifier / exhaust relay | D7 | Active LOW |
| Status LED | D13 | Solid: OK. Slow blink: auto-tuning. Fast blink: sensor fault |
| Buzzer | D8 | Sounds on sensor fault |
| 16x2 I2C LCD | A4 (SDA), A5 (SCL) | Address 0x27 by default; some modules use 0x3F |

Heater, fan and relays need their own supply with a ground shared with the Uno. More detail is in `docs/wiring.md`.

## Repository layout

```
ClimateControlPID/ClimateControlPID.ino   main sketch
tools/serial_logger.py                    logs the CSV stream and plots it live
docs/wiring.md                            wiring notes
.github/workflows/compile.yml             build check on every push
```

## Build and upload

1. Install the Arduino IDE or `arduino-cli`.
2. Install the libraries: DHT sensor library (Adafruit), Adafruit Unified Sensor, LiquidCrystal_I2C.
3. Open `ClimateControlPID/ClimateControlPID.ino`, select Arduino Uno and the port, and upload.
4. Open the Serial Monitor at 9600 baud and type `HELP`.

## Serial commands

```
STATUS              current readings and outputs
SET T <val>         temperature setpoint (°C)
SET H <val>         humidity setpoint (%RH)
SET KP <val>        proportional gain
SET KI <val>        integral gain
SET KD <val>        derivative gain
AUTOTUNE            run the relay auto-tuner
LOG ON / LOG OFF    CSV telemetry on the serial port
SAVE                store setpoints and gains in EEPROM
```

With logging on, one CSV line is sent every 2 s:

```
millis,tempC,humRH,setT,setH,Kp,Ki,Kd,heaterPWM,fan,humidifier,dehumid,fault
```

`tools/serial_logger.py` saves this stream to a file and plots temperature, setpoint and heater PWM.

## Planned bench tests

- Open-loop step response of the enclosure at a fixed heater PWM, to fit a first-order-plus-dead-time model
- Auto-tune run: measured Ku and Pu and the resulting gains
- Closed-loop step response with the tuned gains: rise time, overshoot, settling time
- The same test with a deliberately high Ki, with and without anti-windup

## Known limits

- The DHT22 reads at most about once every 2 seconds. That is fine for a slow thermal enclosure; a small, fast setup would need a faster sensor such as a thermistor on the ADC.
- `AT_CYCLES_NEEDED = 6` and `AT_RELAY_AMPLITUDE = 80` depend on the enclosure and the heater and may need adjusting.

## License

MIT, see `LICENSE`.
