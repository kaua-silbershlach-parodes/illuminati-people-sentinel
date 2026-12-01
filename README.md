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

## Use case: the victim

You are walking home at night. Someone is following you — on the street, inside the crowd, a few meters behind. You cannot see who it is, but their phone, watch, or tracker is with them.

```text
21:40 train: you board. 41 devices around you, nothing suspicious.
21:47 station: you get off. One device stays near you (signal -70).
21:50 station: the crowd changes. That device is still there (signal -66).
21:52 street: you turn two corners. It turns with you (signal -64).
21:55 square: 8 minutes, 3 places, it never left (signal -61).
```

Your phone warns you before you reach your door:

```text
21:55 Alert: A device is following you across 3 places — log saved
21:56 WhatsApp: summary sent to your trusted contact when internet became available
```

You stop in a lit public place instead of going home. You look around knowing someone is there, call for help, and hand the full timeline — every place, time, and signal — to the police as evidence.

The same alert fires if the tracker is hidden in your bag instead of carried by the follower. Without the Sentinel, you would have walked home followed and shown them where you live. With it, the following is detected on the street, the alert reaches your contact, and the evidence is already saved.
