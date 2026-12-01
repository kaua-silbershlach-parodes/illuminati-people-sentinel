# Illuminati BLE Sentinel

An installable module of the A Elite Estrangeira Institute platform. It detects nearby Bluetooth Low Energy devices and Flipper Zero spam, records detections in local logs with time and signal strength, and sends the log to WhatsApp when internet is available.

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

The timeline shows which devices were nearby, when they arrived and left, and whether a tracker followed the person across places. The full log is kept as evidence, with time and signal strength for every detection.
