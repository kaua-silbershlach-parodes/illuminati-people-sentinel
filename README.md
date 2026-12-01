# Illuminati BLE Sentinel

An installable module of the A Elite Estrangeira Institute platform. It detects nearby Bluetooth Low Energy devices and Flipper Zero spam, records detections in local logs with time and signal strength, and sends the log to WhatsApp when internet is available.

## How it works

- Runs in the background while the user walks, scanning Bluetooth Low Energy devices continuously.
- Records the places it passes: each detection is stored with the recognized place, time, and signal strength.
- Recognizes the current place automatically from the device location, and can open the current area in Google Maps.
- Counts devices, not people: one person can carry several devices, and another can carry none.
- Alerts only on what matters: Flipper Zero spam suspects and trackers that keep following across places.
- Shows a live notification while scanning, with the device count and the current place.
- Raises an alert notification the moment a Flipper Zero spam suspect or a following tracker is detected, even with the screen locked.
- When internet is available, sends the summary to WhatsApp. A Groq API key entered at runtime can turn the aggregate counts into a short investigation note; only aggregates are sent, never the full raw device list.

## Use case: investigation timeline

```text
Illuminati BLE Sentinel — Investigation report
Period: 21:40-21:55 | Places: train, station, street, square

21:40 train: 41 devices, no suspects
21:44 train: 38 devices, 3 left
21:47 station: AirTag appears (signal -70)
21:50 station: AirTag present (signal -66)
21:52 street: same AirTag present (signal -64)
21:55 square: AirTag still present after 8 minutes (signal -61)

Unique devices in the period: 57
Suspects: 1 AirTag
Conclusion: tracker following across 3 places.
Evidence: full log saved, with time and signal.
```

Notifications during the same period:

```text
21:40 Notification: Scanning — 41 devices at train
21:47 Notification: Tracker detected — AirTag at station
21:55 Alert: Tracker following across 3 places — log saved
21:56 WhatsApp: summary sent when internet became available
```

The timeline shows which devices were nearby, when they arrived and left, and whether a tracker followed the person across places. The full log is kept as evidence, with time and signal strength for every detection.
