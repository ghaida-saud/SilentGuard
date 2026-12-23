# SilentGuard

A smart home safety prototype for people who are deaf or hard of hearing. It detects fire, gas and motion, then alerts the person through a different phone vibration and full-screen animation for each hazard.

![Model house with the SilentGuard sensors installed](images/prototype.jpg)

Senior project by a team of three, Arab Open University, November 2025 to May 2026.

## The problem

Most home alarms rely on sound, so a person who cannot hear the alarm may miss the warning.

## How it works

```mermaid
flowchart LR
    S[Gas, flame and motion sensors] --> E[ESP32]
    E --> L[LED and buzzer]
    E -->|Wi-Fi| F[Firebase Realtime Database]
    F --> A[Flutter app]
    A --> V[Vibration, animation and sound]
```

1. The ESP32 reads the three sensors and turns on a local LED and buzzer when it detects a hazard.
2. It sends the sensor status to Firebase over Wi-Fi.
3. The app listens for changes and shows a full-screen alert with its own vibration pattern.

| Hazard | Screen color | Vibration pulse |
| --- | --- | --- |
| Fire | Red | 1000 ms |
| Gas | Orange | 800 ms |
| Motion | Blue | 600 ms |

![Fire, gas and motion alert screens](images/alerts.png)

## The app

The Arabic interface has a live sensor dashboard, an alert history with charts, and settings for Wi-Fi, vibration and sound.

![Dashboard, alert history and settings screens](images/app-screens.png)

If the ESP32 has no saved network, it opens its own access point and the app sends it the home Wi-Fi details.

## Network simulation

We modeled the system's network in Cisco Packet Tracer.

![Packet Tracer topology with a wireless router, server, phone, laptop and microcontroller](images/network-topology.png)

- A WRT300N wireless router at the center of a star topology
- A server with a static IP address (192.168.0.10) hosting the control panel
- A phone and a laptop that receive their addresses through DHCP
- A microcontroller connected to the sensors, LED and speaker

A ping test from the phone to the server returned 4 of 4 replies with 0% packet loss, and the control panel opened in the phone's browser.

![SilentGuard control panel in the Packet Tracer browser](images/control-panel.png)

## Results

- Average time from sensor trigger to phone alert: 2.3 seconds over 50 test runs
- Gas detection: 18 of 20 test exposures
- All seven black-box test cases passed, covering detection, sign-in, Wi-Fi setup and stopping an alarm

## Problems we solved

- **False fire alerts:** sunlight triggered the infrared flame sensor, so we recalibrated its threshold.
- **Faulty Wi-Fi:** the first ESP32 board could not scan or join any network, so we replaced it.
- **Unstable readings:** we measured the sensor supply with a multimeter and had the power regulation adjusted.

## Limitations

- Android only
- Direct sunlight can still affect the flame sensor
- This is an academic prototype, not a certified safety device

## Built with

ESP32, MQ-2 gas sensor, HC-SR501 motion sensor, infrared flame sensor, Arduino IDE, Flutter, Firebase, Cisco Packet Tracer

![ESP32 wiring on a breadboard](images/wiring.jpg)

## Author

Ghaida Saud Al-ganab, [LinkedIn](https://www.linkedin.com/in/ghaida-saud-al-ganab-502093345/)
