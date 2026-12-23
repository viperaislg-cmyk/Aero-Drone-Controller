# AERO Drone Controller

React + TypeScript + Vite web controller for the AERO ESP32 drone project.

## Requirements
- Node.js 20 or newer
- ESP32 firmware that implements the WebSocket protocol below

## Install and run
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Connect
Enter the WebSocket address implemented by the ESP32 firmware, for example `ws://192.168.4.1/ws`, then press Connect. The phone/computer running this app must be able to reach the ESP32 over the network.

## WebSocket commands sent by this app
```json
{"type":"control","throttle":0.0,"yaw":0.0,"pitch":0.0,"roll":0.0}
{"type":"arm"}
{"type":"disarm"}
```

Throttle range: 0..1. Yaw, pitch and roll range: -1..1. Control packets are sent at 10 Hz while a joystick is being touched. Neutral input is sent on release and before disconnect.

## Telemetry expected from ESP32 firmware
```json
{"type":"telemetry","battery":3.85,"roll":1.2,"pitch":-0.8,"yaw":0,"armed":false}
```

## GitHub Pages
The included GitHub Actions workflow can build from either the repository root or an `aero-drone-controller/` subfolder. Configure the repository's Pages source as **GitHub Actions**. The workflow should be saved as `.github/workflows/deploy.yml` in the repository.

## Safety
This web app is a command interface, not a flight controller. It does not implement IMU stabilization, PID control, motor mixing, battery protection, or a failsafe on the ESP32. Those protections must be implemented and tested independently in ESP32 firmware. Confirm that the firmware rejects unsafe arming and stops motors on connection loss. Bench-test with propellers removed until the complete aircraft is verified.
