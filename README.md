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

## Which signals are closest

The closest signals are normally your own: your phone, watch, and earbuds sit at very close range all day. The Sentinel keeps an allowlist of your own devices, learned at home, so they never raise an alert. After your own devices, the next closest persistent signals are the ones that matter: a follower a few meters behind stays near, and a tracker in your bag stays very close. A stranger passing by crosses from far to near and back to far within seconds; a follower holds near for minutes, across segment changes. Closest plus persistent is the danger signal — closest alone is just your own pocket.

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

### Case 1: the full route home, five devices following

You leave work at 18:02. The station is crowded, the train is packed, and by the time you exit, five devices have survived every segment with you. Five followers sounds like a lot — until the Sentinel separates them: two are your own watch and earbuds, one is a commuter who left at the exit, and two are unknown, near, and still with you on the empty street.

```text
18:02 office door: 9 devices, your own watch and earbuds very close (allowlisted)
18:05 street: 14 devices, crowd light
18:09 platform: 63 devices, crowd turning over every minute
18:11 train doors: 148 devices, five unknown devices near you
18:14 train: 201 devices, the same five still near (signals -66 to -71)
18:21 train: 176 devices, three of the five leave at a station
18:24 stairs: 22 devices, two unknown devices survive the choke point (signals -64, -67)
18:26 station exit: 8 devices, the same two still near on the empty street
18:27 street: crowd gone, two devices still following (signals -63, -66)
Alert: 2 unknown devices followed you across 6 segments — log saved
```

Victim action: do not continue home. Stop inside the station near staff or security, call the police or a trusted contact, and hand over the route timeline as evidence. Five devices at the exit is common; two unknown devices still near you on an empty street is not.

### Case 2: a follower in the crowd

Someone follows you on the street or inside the crowd. Their phone, watch, or tracker stays near you across places while everyone else changes.

```text
21:47 station: one device stays near you (signal -70, near)
21:49 platform: crowd changes completely, the device remains (signal -69)
21:52 street: you turn two corners, it turns with you (signal -64, near)
21:54 crossing: you stop at a red light, it stops too (signal -63)
21:55 square: 8 minutes, 3 places, it never left (signal -61, very close)
Alert: A device is following you across 3 places — log saved
```

Victim action: stop in a lit public place, do not go home, call the police or a trusted contact, and keep the log as evidence.

### Case 3: a tracker hidden in your bag or car

A tracker was planted in your bag, coat, or car — the pattern in reported cases, fixed under the vehicle or slipped into belongings. It moves with you everywhere, at very close range, even when nobody is near.

```text
21:47 station: tracker detected (signal -55, very close)
21:50 platform: still very close while the crowd empties (signal -54)
21:52 street: still very close after two turns (signal -54)
21:55 square: present in every place, always very close, nobody near you
Alert: Tracker with you across 3 places — check your belongings
```

Victim action: stop in a safe public place, check your bag, clothes, and under the car near the wheels, do not go home with it, and hand the tracker and the log to the police.

### Case 4: Flipper Zero spam nearby

Someone near you is sending Bluetooth spam, flooding phones with pairing popups. The rule engine matches the flood, groups it into one incident, and fingerprints the source.

```text
21:49:03 train: pairing advertisements flooding (12 new devices in 30 seconds)
21:49:31 train: spam rule matched — source fingerprinted as Flipper Zero spam suspect
21:50:12 train: 47 further advertisements grouped into the same incident
21:52:40 next station: spam fingerprint still present after the stop
Alert: Bluetooth spam nearby — one incident, source following, log saved
```

Victim action: ignore every pairing popup, do not accept any pairing, move away from the area, and keep the log if the spam follows you.

### Case 5: the follower turns the device off and back on

The follower notices attention, turns their device off, and turns it back on later in the same place.

```text
21:52 street: following device disappears
21:55 square: still absent, crowd normal
21:58 square: same device returns (signal -82, far)
22:01 square: signal rising (signal -70, near) — coming closer again
22:03 square: signal -64, near, holding position behind you
Alert: Following device returned and is approaching
```

Victim action: treat the return as a new alert, stay in a lit public place, and call for help before the signal reaches very close.

### Case 6: same place, farther away

The suspect device is in the same place as you, but the signal says it is not close: across the platform, inside a parked car, or behind a wall.

```text
21:50 station: suspect device present (signal -85, far)
21:53 station: still far, not approaching
21:56 station: signal unchanged while you move 40 meters
Notification: Suspect device in the area, far — monitoring
```

Victim action: no panic, keep walking your route, and let the Sentinel keep watching. If the signal rises to near or very close, the alert fires.

In every case the full log — place, time, signal, and distance band for each detection — is saved on the device and sent to WhatsApp when internet is available, ready to hand to the police as evidence.

## Evolution roadmap: from detection to direction

Today the Sentinel answers three questions: is something following me, how close is it, and since when. The evolution answers the fourth: from which direction. Each phase below is documented so the project can grow toward saving a life in danger, not only recording one.

### Phase 1: phone only (current design)

One phone, one antenna. Distance in bands, persistence across route segments, alerts, evidence. This already saves lives: the victim is warned on the street, before reaching home.

### Phase 2: antenna array for direction

Bluetooth 5.1 direction finding uses an array of antennas and measures the angle of arrival of each advertisement. With a small antenna array accessory, the Sentinel gains a compass bearing: the follower is 6 meters behind you, to the south; the tracker signal comes from inside your own bag. Direction turns "someone is near" into "someone is there", which is what a victim needs to move the right way and what police need to act.

### Phase 3: multiple receivers, triangulation

Two or three receivers — phone, watch, a companion's phone, fixed receivers at a station or building entrance — hear the same device from different positions. Their distance bands intersect into a position on the map. The follower stops being a signal and becomes a point moving behind the victim in real time.

### Phase 4: precise distance with UWB

Ultra-wideband radios measure distance in centimeters instead of bands. Where UWB is available, the alert can say "2 meters behind you" instead of "very close", and a hidden tracker can be located inside a bag or under a car without guessing.

### Phase 5: protected places and community alerts

Fixed receivers at stations, schools, hospitals, and building entrances watch for the same fingerprints. When a victim's Sentinel raises a following alert inside a protected place, staff receive the incident with the timeline while the victim is still there. Trusted contacts receive the live summary on WhatsApp, not only the final log.

### What never changes

Every phase keeps the same core: detect, alert early, preserve evidence, and never expose the victim's own data. Direction and position are computed on the device; only aggregate alerts leave it. The goal of every phase is the same as the first: warn the victim in time to reach safety, and give police a timeline that holds.

## Direction use cases: the compass

With an antenna array, every alert gains a compass bearing. The victim sees one compass, with herself in the center and each relevant device placed by direction and distance band:

```text
                 N
            NW       NE
                 |
        W -------@------- E
                 |
            SW       SE
                 S

@ = you
```

### Case 7: follower behind you, to the south

```text
                 N
            NW       NE
                 |
        W -------@------- E
                 |
            SW   X   SE
                 S

X = following device, south, near (about 6 meters)
Alert: Follower behind you, south, near — move north toward the lit avenue
```

Victim action: walk toward the opposite direction of the signal, into light and people, and call for help. The compass keeps updating as both of you move.

### Case 8: tracker inside your own bag

```text
                 N
            NW       NE
                 |
        W -------@------- E
                 |
            SW       SE
                 S

X = tracker signal centered on you, very close, no direction
Alert: Tracker signal is on you — check your bag and clothes
```

Victim action: a signal with no direction and very close range is carried by you. Stop in a safe public place and search your belongings.

### Case 9: two devices, two directions

```text
                 N
            NW       NE
                 |
        W ---A---@---B--- E
                 |
            SW       SE
                 S

A = suspect device, west, far (across the platform)
B = suspect device, east, near (same platform, approaching)
Alert: East device approaching — west device monitoring
```

Victim action: move away from the near direction first. The compass separates a distant watcher from the one closing in.

### Case 10: triangulated position on the map

With two or more receivers, the compass becomes a map point. The follower is no longer a direction but a position moving behind the victim, shared live with a trusted contact and, inside a protected place, with staff.

```text
22:03 square: follower position 8 meters south of you
22:04 square: follower position 6 meters south, closing
22:04 Alert sent: live position shared with trusted contact
```

## Every device that transmits

The Sentinel hears anything that transmits Bluetooth Low Energy or Wi-Fi advertisements. That covers far more than phones:

- **People's devices**: phones, watches, earbuds, fitness bands — the crowd baseline.
- **Trackers**: AirTag and Find My devices, SmartTag, Tile, and other BLE tags, hidden in bags, clothes, or under cars.
- **Spam sources**: Flipper Zero and other BLE spam senders, fingerprinted by their advertisement patterns.
- **Drones**: drones broadcasting Remote ID over BLE or Wi-Fi announce their identity and position; the Sentinel logs them like any other device and alerts when one follows the victim across places. A drone with Remote ID off and a silent radio link is not heard.
- **Cameras and recorders**: Wi-Fi cameras, smart doorbells, and BLE-connected recorders advertise while active; a hidden camera that streams over Wi-Fi is a device on the air. A wired camera, or one recording silently to a memory card with radios off, transmits nothing and cannot be heard by radio scanning — finding those needs a lens and RF sweep, which is a different instrument.
- **Vehicles and infrastructure**: tire-pressure sensors, BLE beacons, smart locks, and transit beacons join the baseline, so a route through a station is measured against what is normally there.
- **Medical and safety devices**: hearing aids, glucose monitors, and fall detectors are classified as protected devices and never raise follower alerts.

### Case 11: a drone following the route

```text
22:10 square: drone Remote ID detected (signal -78, far, altitude reported)
22:13 street: same drone present after two turns (signal -72, near)
22:16 station exit: drone still present, crowd gone (signal -70)
Alert: Drone following across 3 places — log saved
```

Victim action: enter a covered public place, do not go home, call the police, and hand over the log with the drone's Remote ID and timeline.

### Case 12: a hidden Wi-Fi camera in a rented room

```text
23:02 room: unknown Wi-Fi camera advertising (signal -58, very close)
23:03 room: signal strongest at the smoke-detector corner (signal -49)
Alert: Active Wi-Fi camera in this room — log saved
```

Victim action: leave the room, do not touch the device, call the police, and hand over the log. A camera that transmits nothing will not appear here; the Sentinel says so instead of promising what radio cannot hear.

### Case 13: followed by car or motorcycle

You are driving. Traffic changes around you, cars turn off, motorcycles pass — but one vehicle stays behind you through every turn. Its phone, tracker, or tire-pressure sensors stay near while every other vehicle changes.

```text
22:20 avenue: one vehicle behind you (signal -74, near)
22:24 two turns later: same vehicle still behind (signal -72)
22:28 you change route on purpose: same vehicle follows the change (signal -70)
22:31 empty street: still behind you, no other traffic (signal -69)
Alert: A vehicle is following your route — log saved
```

Victim action: do not drive home. Go to a police station, a fire station, or a lit public place with people, call the police while driving, and hand over the route timeline. On a motorcycle, the same rule holds: public place first, home never.

Cars already watch themselves with cameras and location tracking — a Tesla, for example, records with Sentry Mode and shows the car's own position in its app. What Tesla does not have, and no production car has, is follower detection: nothing warns the driver that the same vehicle survived every turn behind them. Cameras record the pursuit after it happens; the Sentinel warns during it, on the driver's phone, in any car or on any motorcycle.

### Case 14: escaping with the compass, in action

The compass is not only a warning. It is an escape instrument: it tells the victim which way is away from the follower, and whether the escape is working. The Sentinel finds the route to safety, the compass shows the follower, and the AI turns both into calm, spoken guidance — where to move, and where to go.

Here is the whole escape in action, exactly as the victim lives it:

```text
22:38 street: you leave the station. 14 devices around you, all common.
22:39 street: one device stays near you (signal -71, near). The crowd thins. It does not.
22:40 street: the same device survives two turns (signal -68, near).
```

The alert fires, the compass opens, and the AI speaks:

```text
                 N
            NW       NE
                 |
        W -------@------- E
                 |
            SW   X   SE
                 S

X = following device, south, near (about 6 meters)
AI: "Follower behind you, south, about 6 meters. Turn north toward the lit avenue."
```

The Sentinel finds the route — station entrance, 120 meters north — and opens it in Google Maps. The escape runs:

```text
22:41 you turn north: follower turns too, still south, near (about 6 meters)
22:41 AI: "He turned with you. Keep going north. The avenue is 80 meters ahead."
22:42 you cross the avenue: follower now southwest, far (about 20 meters)
22:42 AI: "Distance growing. He is falling behind. Continue to the station entrance."
22:43 WhatsApp to trusted contact: "Following alert active. Route: station entrance. Follower southwest, far."
22:44 you enter the station: follower stops outside, south, far (about 25 meters)
22:44 AI: "You are inside. Stay near staff. He stopped outside."
22:46 follower leaves: signal gone
22:46 Alert closed: escape confirmed. Full timeline sent to trusted contact and saved as evidence.
```

Victim action: follow the guidance, move opposite the signal toward light and people, and never run home or confront the follower. The compass shows where the danger is, the route shows where safety is, and the AI connects the two — so the victim never has to guess which way to run.

## Safe points on the map

The Sentinel marks safe points on the map and treats them as the pattern every escape route is built from:

- **Police stations and posts** — the first choice, marked and alerted the moment an escape route passes near one.
- **Fire stations and hospitals** — staffed around the clock, marked as safe points.
- **Stations, terminals, and lit public places with staff** — marked while they are open.
- **The victim's own safe points** — home is never a safe point during a following alert; a trusted contact's address, a workplace, or any place the victim defines in advance is.

The map shows the victim, the follower on the compass, and the safe points around them. Escape routes prefer safe points in the direction away from the follower, and the AI names them as it guides: "Police post 200 meters north. Turn left at the avenue." When the victim enters a safe point, the alert closes there and the timeline is sent.

### Case 15: the police post on the route

```text
22:40 street: follower south, near (about 6 meters)
22:40 map: police post marked 200 meters north, station entrance 120 meters northeast
22:41 AI: "Police post north, 200 meters. Route open in Google Maps. Turn north now."
22:43 avenue: follower southwest, far (about 20 meters)
22:45 police post: you arrive, follower stops outside
22:45 Alert closed at a safe point: timeline handed to the police
```

Safe points are customized to each person's need, never fixed by the app:

- The victim chooses which point types count: police only, police and hospitals, or any staffed public place.
- The victim adds personal safe points: a trusted contact's address, a workplace, a relative's home, a guard post on the usual route.
- The victim sets the alert sensitivity: how many segments a device must survive before the alert fires, and which distance band counts as near.
- The victim chooses who receives the WhatsApp timeline, and in which language the AI guides the escape.
- A parent configures it for a child, a family configures it for an elderly relative, a worker configures it for a night route: the same Sentinel, tuned to the life it protects.

## The red-team reality: both sides have it

Everyone knows thieves have the same tools. A detector that protects a victim also tells an attacker when he is being watched, and the police use the same class of device to protect victims and collect evidence. This project states that openly instead of pretending otherwise:

- **The attacker with a Sentinel** learns that a protected place is watching, sees police receivers on his own compass, and knows his tracker was detected. That is why the Sentinel never relies on secrecy: alerts fire early, evidence leaves the victim's phone immediately, and safe points close the escape before the attacker can react.
- **The police with a Sentinel** receive the victim's timeline while the pursuit is happening, watch the same fingerprints at protected places, and arrive with evidence already preserved — places, times, signals, and direction.
- **In war**, both sides already detect drones and radios this way: radar, radio detection, and Remote ID receivers on every side. The Sentinel is the civilian form of the same reality, pointed at protecting people instead of targeting them.

### Case 16: both sides equipped

```text
22:40 street: victim's Sentinel alerts — follower south, near
22:41 attacker's Sentinel shows the station's protected receiver ahead
22:42 victim turns north to the police post: follower turns too, still south
22:44 police post receiver logs the follower fingerprint as the victim arrives
22:45 victim inside the post: follower stops outside, fingerprint already recorded
22:47 follower leaves: police hold the full timeline from both the victim and the post
```

The attacker knowing he was detected does not undo the protection: the victim reached safety, the evidence left her phone before he could react, and the fingerprint that identifies his device is already with the police. A tool both sides can hold still protects the side that acts first — and the Sentinel is built so the victim acts first.

### Case 17: car pursuit, both sides equipped

```text
22:20 avenue: victim's Sentinel alerts — one vehicle behind through two turns (signal -72, near)
22:21 attacker's Sentinel shows the victim's phone ahead, and the police post receiver two blocks north
22:22 victim changes route on purpose: the vehicle follows the change (signal -70)
22:22 AI: "Confirmed following. Police post 600 meters north. Route open. Do not drive home."
22:23 WhatsApp to trusted contact: live route and follower timeline, updating every turn
22:25 victim reaches the police post: the post receiver logs the follower fingerprint
22:26 follower stops half a block away, then leaves: fingerprint and timeline already with the police
22:27 Alert closed at a safe point: full route evidence handed over
```

Both sides held the same instrument. The attacker knew the post was watching and still could not undo the pursuit: the victim was warned at the second turn, the route evidence left her phone at every turn, and the post recorded his fingerprint before he left. The side that acts first wins, and the Sentinel makes the victim act first.

## What it costs the population

Version 1 is Bluetooth on the phone. The population does not need to buy the full evolution to be protected, and antennas are not part of version 1: they are a later investment phase. The expensive parts are shared by places, not charged to each victim:

- **Version 1, Bluetooth phone:** the first version uses the phone already in the pocket as the sensor, so protection can reach the population first and cheaply.
- **Antenna phase:** requires investment in antenna hardware or an accessory for people at higher risk, police, and protected places. It improves direction, but basic following alerts do not depend on it.
- **Phase 3, multiple receivers:** the cost moves from the person to the place. One receiver installation at a station, school, hospital, or police post protects everyone who passes there.
- **Phase 4, precise distance:** uses UWB where the phone already supports it. It is an enhancement for phones that have it, not an entry ticket for everyone else.
- **Phase 5, protected places:** public and private infrastructure investment. The cost is shared across the place and its users, the same way lighting, cameras, and guards are shared today.

The full evolution would cost real money if built everywhere at once. Built in the right order, it does not: phones first, safe points on the map next, receivers where risk is highest, antennas for the people and posts that need direction most, and precise distance only where the hardware already exists. That order keeps the population protected from the first phase while the stronger phases are added where they save the most lives.

## When the watcher is corrupt

Protection systems can be abused by insiders. Everyone knows corrupt officers exist who open police systems to investigate wives, partners, vehicles, and routines for personal reasons, and camera-network cases show the same risk at larger scale: broad access plus weak audit turns a safety tool into a spying tool. The Sentinel is designed against that abuse, not only against the follower on the street:

- **The victim owns the case.** A timeline exists because a victim's Sentinel raised an alert or the victim chose to share it. There is no general browsing of people, spouses, or vehicles.
- **Access is purpose-bound.** Police and protected places receive the active alert, the route, and the evidence for that case — not a searchable history of everyone nearby.
- **Every access is logged.** Who opened a case, when, and what they saw is recorded, and the victim can see that record. Silent lookups are treated as abuse, not as a feature.
- **No case, no access.** A request about a spouse, a partner, or a vehicle without an active victim case is refused and logged as an attempted misuse.
- **Minimal data leaves the phone.** Aggregates and the alert timeline travel; the full raw device list stays on the victim's device unless the victim hands it over as evidence.
- **Retention is limited.** Case data is kept for the investigation the victim opened, not forever, and deletion is recorded the same way access is.

### Case 18: the corrupt insider

```text
23:10 system: an officer tries to open a vehicle history with no active victim case
23:10 Sentinel: access refused — no case, no purpose
23:10 audit: attempt recorded with officer identity, time, and target
23:11 supervisor alert: attempted misuse logged for review
Result: the system protected the person from the watcher, not only from the follower
```

A tool that can follow a victim's route can also be turned against the victim by whoever holds the keys. The Sentinel therefore protects in both directions: against the attacker on the street, and against the corrupt insider behind the screen.

### Audit-log proof pattern

![Audit-log example](docs/flock-audit-log-example.png)

This audit table is shown for the pattern, not as a verdict on any individual search: repeated searches recorded with reason `N/A` and no case number. That is exactly the pattern the Sentinel refuses. Access without a victim case and a stated purpose is blocked, logged, and treated as attempted misuse.
