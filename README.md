# Illuminati BLE Sentinel

An installable module of the A Elite Estrangeira Institute platform. It detects nearby Bluetooth Low Energy devices and Flipper Zero spam, records detections in local logs with time and signal strength, and sends the log to WhatsApp when internet is available.

## Why this exists

Tracker stalking is a documented, repeated crime, not a hypothesis. Lawsuits over tracker misuse cite more than 40,000 stalking reports between 2021 and 2024, and victims keep finding hidden trackers under cars after a phone alert — including a November 2026 case in Porto Belo, Santa Catarina, Brazil, where a woman found a tracker fixed under her car near a wheel after her phone warned her an unknown device was traveling with her. In several reported cases the victim received no alert at all. The Sentinel exists so the warning, the timeline, and the evidence are always there.

## How it works

- Runs in the background while the user walks, scanning Bluetooth Low Energy devices continuously.
- Records the places it passes: each detection is stored with the recognized place, time, and signal strength.
- Recognizes the current place automatically from the device location, and can open the current area in Google Maps.
- Counts devices, not people: one person can carry several devices, and another can carry none.
- Estimates distance in bands from signal strength: very close, near, far. Walls and the human body change the signal, so the estimate is never exact.
- Marks when a device disappears and when it returns, and whether it came back closer or farther away.
- Alerts only on what matters: Flipper Zero spam suspects and trackers that keep following across places.
- Shows a live notification while scanning, with the device count and the current place.
- Raises an alert notification the moment a Flipper Zero spam suspect or a following tracker is detected, even with the screen locked.
- When internet is available, sends the summary to WhatsApp. A Groq API key entered at runtime can turn the aggregate counts into a short investigation note; only aggregates are sent, never the full raw device list.

## How it gets smarter along a route

A real route is not one place. It is home, street, platform, train, stairs, station exit — and each segment has its own crowd of signals. The Sentinel scores persistence across segments instead of reacting to raw counts:

- Segment baseline: each segment learns its normal device count, so 200 devices inside a train is normal and 3 devices on an empty street is not.
- Persistence score: a device seen in one segment is noise; the same device surviving three segment changes, while the crowd around it turns over completely, is a follower.
- Signal trend: a follower's signal stays near or rises as you move; a bystander's signal fades when the segment changes.
- Choke points: stairs, gates, and exits force everyone through the same narrow path, so a device that survives a choke point with you is weighted more than one seen in an open crowd.

## Spam protection, WAF-style

Bluetooth advertisements are broadcasts: no phone can stop another device from transmitting them, and there is no radio-level firewall for them. The Sentinel protects the way a WAF protects a server — by rules, filtering, and evidence:

- Rule engine: pairing-flood patterns (many new addresses in seconds, repeated pairing payloads) match a spam rule and raise one alert, not fifty.
- Alert filtering: repeated spam from the same source is grouped into a single incident, so the victim is warned once and not flooded by the protection itself.
- Source fingerprint: the incident records the advertisement pattern, timing, signal band, and place, which identifies the attacking device even when its addresses rotate.
- Follower correlation: if the same spam fingerprint moves with the victim across places, the incident escalates from spam nearby to a following attacker.
- Evidence first: every matched rule writes time, place, signal, and pattern to the log, ready to hand to the police.

What it cannot do: silence the attacker's radio or stop the operating system from showing its own pairing popups. The protection is detection, filtering, identification, and evidence.

## Use cases

### Case 1: the full route home

You leave home, walk to the station, ride the train, climb the stairs, and exit. Hundreds of signals appear and disappear. One device survives every segment with you.

```text
07:58 home street: 6 devices, baseline normal
08:04 platform: 58 devices, crowd turning over
08:07 train: 213 devices, one device near you (signal -68)
08:19 train: 187 devices, same device still near (signal -65)
08:22 stairs: crowd thins to 19 devices, same device survives the choke point (signal -63)
08:24 station exit: 11 devices, same device still with you (signal -62)
Alert: A device followed you across 5 segments — log saved
```

Victim action: do not continue home. Stop inside the station near staff or security, call the police or a trusted contact, and hand over the route timeline as evidence.

### Case 2: a follower in the crowd

Someone follows you on the street or inside the crowd. Their phone, watch, or tracker stays near you across places while everyone else changes.

```text
21:47 station: one device stays near you (signal -70, near)
21:52 street: you turn two corners, it turns with you (signal -64, near)
21:55 square: 8 minutes, 3 places, it never left (signal -61, very close)
Alert: A device is following you across 3 places — log saved
```

Victim action: stop in a lit public place, do not go home, call the police or a trusted contact, and keep the log as evidence.

### Case 3: a tracker hidden in your bag or car

A tracker was planted in your bag, coat, or car — the pattern in reported cases, fixed under the vehicle or slipped into belongings. It moves with you everywhere, at very close range, even when nobody is near.

```text
21:47 station: tracker detected (signal -55, very close)
21:52 street: still very close after two turns (signal -54)
21:55 square: present in every place, always very close
Alert: Tracker with you across 3 places — check your belongings
```

Victim action: stop in a safe public place, check your bag, clothes, and under the car near the wheels, do not go home with it, and hand the tracker and the log to the police.

### Case 4: Flipper Zero spam nearby

Someone near you is sending Bluetooth spam, flooding phones with pairing popups. The rule engine matches the flood, groups it into one incident, and fingerprints the source.

```text
21:49 train: pairing advertisements flooding (12 new devices in 30 seconds)
21:49 train: spam rule matched — source fingerprinted as Flipper Zero spam suspect
21:49 train: 47 further advertisements grouped into the same incident
Alert: Bluetooth spam nearby — one incident, log saved
```

Victim action: ignore every pairing popup, do not accept any pairing, move away from the area, and keep the log if the spam follows you.

### Case 5: the follower turns the device off and back on

The follower notices attention, turns their device off, and turns it back on later in the same place.

```text
21:52 street: following device disappears
21:58 square: same device returns (signal -82, far)
22:01 square: signal rising (signal -70, near) — coming closer again
Alert: Following device returned and is approaching
```

Victim action: treat the return as a new alert, stay in a lit public place, and call for help before the signal reaches very close.

### Case 6: same place, farther away

The suspect device is in the same place as you, but the signal says it is not close: across the platform, inside a parked car, or behind a wall.

```text
21:50 station: suspect device present (signal -85, far)
21:53 station: still far, not approaching
Notification: Suspect device in the area, far — monitoring
```

Victim action: no panic, keep walking your route, and let the Sentinel keep watching. If the signal rises to near or very close, the alert fires.

In every case the full log — place, time, signal, and distance band for each detection — is saved on the device and sent to WhatsApp when internet is available, ready to hand to the police as evidence.
