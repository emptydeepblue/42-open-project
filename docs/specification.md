# Open Project Specification — Emergency Mesh Network

> Draft — 20 November 2026 · updated 18 December 2026 (roles, closed membership, license, radio sub-band and legal limits)

## Overview and goals

We are building an emergency messaging network that works without internet or a cellular network. Small ESP32 devices with LoRa radios form a mesh network: every node relays the other nodes' messages, so a message reaches its destination by hopping from device to device.

**The problem.** During a blackout, a flood or an earthquake, the cellular network and the internet can go down exactly when they are needed most. People in the area are left with no way to ask for help or coordinate.

**Measurable goals**

- Text messages delivered between two nodes without any infrastructure
- Delivery across at least 3 hops through intermediate nodes
- Messages stored and delivered when an unreachable node comes back online
- End-to-end encrypted messages: an intermediate node relays but cannot read
- A closed network: only physically enrolled nodes can send or read messages, and a lost node can be revoked
- An SOS message with position that takes priority over all other traffic
- A reproducible live demo during evaluation, with no internet, Wi-Fi infrastructure or cellular network

**Out of scope:** voice, images, file attachments and any use in real emergencies. This is an educational prototype, not a certified device.

## Context and existing solutions

The idea already exists in several forms: our contribution is to design and implement the protocol from scratch, document it, and make it verifiable with a simulator.

| Solution | Type | What it does | How we differ |
| --- | --- | --- | --- |
| Meshtastic | Open-source firmware | LoRa mesh on ESP32 and nRF52, messages and positions | Similar hardware, but we write the protocol ourselves |
| Briar | Android app | Peer-to-peer messaging over Bluetooth, Wi-Fi and Tor | No smartphones as nodes: the network is made of dedicated devices |
| goTenna | Commercial product | Radio devices for off-grid communication | Open, documented protocol instead of a proprietary one |
| FidoNet | Historic network (1980s) | Store-and-forward between BBSs over modems | Same queue-and-relay idea, applied to a dynamic radio network |

Writing the protocol from scratch forces us to solve the real problems: routing in a changing network, minimal radio bandwidth, loops and duplicates.

## Architecture and technologies

Each node is a stack of layers: the mesh protocol sits in the middle and does not know which radio is underneath, so the same code runs on ESP-NOW, on LoRa and in the simulator.

```mermaid
flowchart TB
    PHONE["Phone or PC<br/><small>web browser</small>"]

    subgraph NODE["ESP32 node"]
        UI["Interface<br/><small>minimal web page served by the ESP32</small>"]
        APP["Application<br/><small>text messages, SOS with position, screen and buttons</small>"]
        SEC["Security<br/><small>end-to-end encryption, authentication, anti-replay, enrollment</small>"]
        MESH["Mesh protocol<br/><small>routing, multi-hop relay, queue, deduplication</small>"]
        RADIO["Radio abstraction<br/><small>a single interface to send and receive packets</small>"]
        ESPNOW["ESP-NOW<br/><small>early prototype</small>"]
        LORA["LoRa 868 MHz<br/><small>final devices</small>"]

        UI --> APP --> SEC --> MESH --> RADIO
        RADIO --> ESPNOW
        RADIO --> LORA
    end

    SIM["PC simulator<br/><small>virtual network of 10+ nodes</small>"]
    OTHERS["Other nodes<br/><small>same stack, over radio</small>"]

    PHONE <-->|Wi-Fi access point of the node| UI
    SIM -.-|same code| MESH
    LORA <-->|radio| OTHERS

    style MESH stroke-width:3px
```

- **Language:** C/C++ for firmware and protocol; the simulator compiles the same protocol code on a PC
- **Framework:** PlatformIO with ESP-IDF or the Arduino core for ESP32, chosen in the first month
- **Radio:** ESP-NOW for the prototype using the ESP32 boards already available, LoRa at 868 MHz (SX1262 or SX1276 modules) for the final devices
- **Encryption:** a well-established library, e.g. libsodium or mbedTLS, chosen in the first month
- **Interface:** a minimal web page served by the ESP32 over its own Wi-Fi access point; no mobile app

## Features

Features are split into a mandatory core, on which we ask to be evaluated, and optional extensions that do not block the project if they are not completed.

**Mandatory core**

| ID | Feature | Module |
| --- | --- | --- |
| N1 | Sending and receiving short text messages (up to 100 bytes) between two nodes, without infrastructure | Protocol |
| N2 | Multi-hop relay across at least 3 hops; the packet records its route, shown on the destination node | Protocol |
| N3 | Deduplication and loop prevention (message ID + maximum hop count) | Protocol |
| N4 | Store-and-forward: a node that cannot reach the destination keeps the message for at least 1 hour and delivers it when the destination comes back | Protocol |
| N5 | End-to-end delivery acknowledgement | Protocol |
| N6 | End-to-end encryption, message authentication and replay protection | Security |
| N7 | Minimal web page served by the ESP32 to write and read messages, over a protected access point: password per node set at enrollment, off by default, enabled by a button and switched off automatically after a few minutes | Firmware |
| N8 | Priority SOS message sent to all members, with the GPS position (nodes without GPS send it without position); it is delivered before any other queued traffic | Firmware + Protocol |
| N9 | Device firmware: screen, buttons, network status, terminal or relay mode | Firmware |
| N10 | Swappable radio layer: the same protocol runs on ESP-NOW and on LoRa; on LoRa the firmware enforces the legal power and duty-cycle limits | Protocol + Firmware |
| N11 | PC network simulator using the same protocol code | Testing |
| N12 | Closed membership: per-node keys loaded at physical enrollment (serial); a lost or compromised node is revoked by a broadcast signed by the enrollment station | Security |
| N13 | Test mode: each node ignores packets from nodes that are not its neighbours in a configured line topology, so multi-hop is visible when all nodes are in the same room | Protocol + Testing |

**Optional extensions**

| ID | Extension |
| --- | --- |
| E1 | Gateway to the internet when a node has connectivity |
| E2 | Real-time map of nodes and routes |
| E3 | Power consumption measurement and battery life estimate |
| E4 | 3D-printed case for the nodes |
| E5 | Fixed node with an environmental sensor that raises alerts on the network |

**Message length:** up to 100 bytes of text, about 100 characters (accented letters take two bytes). A radio packet carries at most 250 bytes (ESP-NOW limit; LoRa allows 255). Header and route take about 30 bytes and encryption at most about 105 (nonce, authentication tag and signature), so 100 bytes of text fit whichever library is chosen in #9.

### Closed membership design

- **Enrollment:** an enrollment station (a laptop connected over serial) gives each node its own key pair and the list of members with their public keys. The station has its own key, known to every node.
- **Messages:** encrypted for the recipient and signed by the sender. Relays cannot read them (C6); a node without keys can neither read nor send (C13).
- **SOS:** sent to every member, so every member can read it.
- **Revocation:** a revocation message signed by the enrollment station is broadcast on the mesh. Every node adds the revoked node to a deny list: its packets are dropped and nothing is encrypted for it anymore. Every node keeps the revocations it has received and sends them again to a member that comes back online, so a node that was switched off during the broadcast is updated too.
- **Out of scope:** key rotation and forward secrecy.

The library that implements this scheme, and how the SOS is encrypted for all members, are chosen in #9.

## Operational requirements

Five nodes are needed to demonstrate multi-hop. Each member pays for the parts of their own node and keeps it after the project; during the project all nodes stay at school.

**Five identical complete nodes.** Every node has the same hardware (screen, buttons, battery; GPS on 1–2 of them) and the same firmware. A configuration setting decides its role: **terminal**, used to write and read messages, or **relay**, which only forwards traffic; in relay mode the screen shows relay statistics and can go to sleep. Any node can replace any other during the demo.

| Component | Quantity | Notes |
| --- | --- | --- |
| ESP32 | 5 | Already available |
| LoRa module 868 MHz (SX1262 or SX1276) | 5 | Must cover 869.40–869.65 MHz; 433 MHz modules (legal in the EU but limited to 10 mW) and 915 MHz modules (US band) are not used |
| 868 MHz antenna | 5 | Never transmit without an antenna attached |
| OLED screen + buttons | 5 | One per node |
| LiPo battery + charging module | 5 | One per node |
| GPS module | 1–2 | For SOS with position |
| Perfboard, headers, connectors | 5 sets | Final nodes are soldered on perfboard |
| Breadboards, jumper wires, multimeter, soldering iron | — | Already available; breadboards for prototyping only |

**Budget:** about €25–35 per node (ESP32 excluded), plus about €10–15 for each GPS module: about €150–200 in total. Each member pays for the parts of their own node. Parts that are cheaper in bulk (buttons, perfboard, connectors, GPS modules) are ordered once by everonel and the cost is split. Wires and small components are already available.

**Assembly.** lemarino builds a reference node first and writes an assembly guide from it. Then, in a team session, every member assembles one node following the guide, and each node is labelled with its builder. A test firmware checks every node (screen, buttons, radio, battery, GPS where fitted) before it joins the network.

**Development tools:** C/C++ with PlatformIO, Git with peer code review, the PC simulator to test the protocol without hardware.

**Demo environment:** a classroom at 42 Firenze. The test mode (N13) forces messages through intermediate nodes, so multi-hop is visible even when all nodes can hear each other.

## Legal aspects and constraints

The project transmits over radio, encrypts messages and handles people's positions: each of these comes with a constraint, and the project complies with it by design.

| Area | Constraint | How we comply |
| --- | --- | --- |
| Radio frequencies | LoRa nodes use the sub-band **869.40–869.65 MHz** for non-specific short-range devices (band 54 of Decision 2006/771/EC as amended by Implementing Decision (EU) 2022/180): **max 500 mW e.r.p.** and **duty cycle ≤ 10%** (or equivalent spectrum-access techniques). In Italy the sub-band is in the "libero uso" regime, with no licence or authorisation, under note 110B of the national frequency allocation plan (PNRF 2022), art. 105(1)(o) of the Electronic Communications Code (D.Lgs. 259/2003). Our network is a private mesh of five nodes that carries no third-party traffic, so it falls under note 110B, not under note 110F, which requires a general authorisation for LPWAN systems | One channel at 869.525 MHz; power and duty cycle enforced in the LoRa driver (limits below). Sub-band 868.0–868.6 MHz is kept only as a build-time fallback |
| CE conformity | Radio Equipment Directive 2014/53/EU | We use commercial modules that are already compliant; the prototype is not placed on the market |
| Cryptography | Use is unrestricted in the EU | Only well-established libraries, no home-made algorithms |
| Privacy (GDPR) | Messages and positions are personal data | Tests only among team members, no plaintext logs, data deleted at the end of the project |
| Licences | Compliance with the licences of the libraries we use | Code released under the MIT licence, compatible with the libraries we plan to use (RadioLib: MIT; libsodium: ISC; mbedTLS: Apache 2.0) |
| Emergency use | A prototype cannot guarantee message delivery | Clear notice: the system does not replace emergency services (112) |

**Radio limits enforced by the firmware (verified in C12).** The LoRa driver enforces these values itself, so no higher layer can bypass them.

| Parameter | Legal limit | Firmware value | How it is enforced |
| --- | --- | --- | --- |
| Sub-band selection | Each sub-band has its own power and duty-cycle limits | **Sub-band P (869.40–869.65 MHz) only.** Sub-band M (868.0–868.6 MHz) is a build-time fallback, used only if P turns out to be busy or unusable. The two are never used at the same time: M would add only 36 s of airtime per hour to P's 360 s, while a single radio cannot listen on both channels at once | A compile-time radio profile (`P` default, `M` fallback); every node in the network must run the same profile. The active profile is shown on the screen and on the web page |
| Frequency | 869.40–869.65 MHz | Centre 869.525 MHz, bandwidth 125 kHz (occupies 869.4625–869.5875 MHz) | Compile-time constants; the driver rejects any other frequency or a bandwidth that would leave the sub-band |
| Transmit power | ≤ 500 mW e.r.p. (27 dBm e.r.p.) | e.r.p. = conducted power + antenna gain (dBi) − cable loss − 2.15 dB ≤ 27 dBm. With the module maximum (+22 dBm SX1262, +20 dBm SX1276), the limit holds for any antenna up to 7 dBi | Compile-time maximum conducted power; the driver clamps any request above it |
| Duty cycle | ≤ 10%, where duty cycle = Σ(Ton) / Tobs and Tobs is a continuous one-hour period: at most **360 s** of transmission per node in any 3600 s | Rolling 3600 s window per node, summing the on-air time of every packet sent (own messages, relayed messages, acknowledgements); part of the budget is reserved for SOS and acknowledgements | Before each transmission the driver checks used time + packet time-on-air ≤ budget; otherwise the packet stays in the queue. The counter is shown on the screen and on the web page |
| Spectrum access | Duty cycle or equivalent access techniques (e.g. listen-before-talk) | We use the duty-cycle option | — |

**Fallback profile M (868.0–868.6 MHz), only if built with profile `M`.** Band 48 of Decision 2006/771/EC as amended by (EU) 2022/180, also covered by PNRF note 110B. The same enforcement mechanisms apply, with these values:

| Parameter | Legal limit | Firmware value |
| --- | --- | --- |
| Frequency | 868.0–868.6 MHz | Centre 868.3 MHz, bandwidth 125 kHz (occupies 868.2375–868.3625 MHz) |
| Transmit power | ≤ 25 mW e.r.p. (14 dBm e.r.p.) | Conducted power + antenna gain (dBi) − cable loss − 2.15 dB ≤ 14 dBm (about +14 dBm conducted with a 2 dBi antenna) |
| Duty cycle | ≤ 1%: at most **36 s** of transmission per node in any 3600 s | Same rolling window and SOS/acknowledgement reserve as profile P |

Sources: Commission Implementing Decision (EU) 2022/180 amending Decision 2006/771/EC (Annex, bands 48 and 54, and definition of duty cycle); PNRF 2022, notes 110B and 110F (Ministero delle Imprese e del Made in Italy).

## Team organisation

Work is split into independent modules: the core depends on protocol and hardware, the other modules build on a defined interface and do not block the rest.

| Role | Person | Modules | Features |
| --- | --- | --- | --- |
| Lead and mesh protocol | everonel | Mesh protocol, radio abstraction interface, SOS priority queue | N1–N5, N8 (protocol), N10 (interface) |
| Firmware and hardware | lemarino | ESP-NOW and LoRa drivers, duty-cycle control, board bring-up, reference node and assembly guide | N10 (drivers and duty cycle) |
| Firmware and device | gpirozzi | Screen and buttons, route display, GPS and device side of SOS, minimal web page | N7, N8 (device), N9 |
| Security | lotrapan | Encryption, authentication, replay protection, node enrollment and revocation, security tests and a tool to replay or tamper with captured packets | N6, N12 |
| Testing and integration | marboccu | PC simulator, test mode, automated tests and CI, simulator scenarios, checklist runs | N11, N13, C1–C14 |

Shared features are split along the radio abstraction: the lead defines the interface that the protocol uses, and lemarino implements the ESP-NOW and LoRa drivers behind it. The simulator is a third implementation of the same interface, owned by testing and integration. lemarino and gpirozzi work as a pair on firmware and hardware, and review each other's pull requests. Optional extensions are picked up by whoever has finished their core work.

**How we work**

- A team Slack channel and a short weekly meeting
- A shared GitHub repository, with every change reviewed by another member through a pull request; the 42 repository (Vogsphere) receives the validated work for the evaluation
- Open decisions are discussed in repository issues, one per topic
- The packet format is frozen within the first month, so modules can be developed in parallel

Each member commits 2–3 days per week, and every member owns part of the mandatory core, so the workload is shared evenly.

## Planning

The project lasts 6 months from the validation of this specification, expected in mid-December 2026, so the final evaluation is planned for mid-June 2027. The second half of December falls in the holidays: month 1 starts with reduced availability.

```mermaid
flowchart TB
    F1["<b>Month 1 — Foundations</b><br/>Packet format frozen; ESP-NOW prototype with 2–3 ESP32 boards<br/>Basic PC simulator, choice of ESP32 framework and encryption library, hardware ordered"]
    G1{{"Milestone: packet format frozen,<br/>modules work in parallel"}}
    F2["<b>Months 2–3 — Network core</b><br/>Multi-hop, deduplication, queue and acknowledgements on simulator and ESP-NOW<br/>Screen and button firmware<br/>Reference node, assembly guide and team assembly session"]
    F3["<b>Month 4 — LoRa and security</b><br/>Move to LoRa modules with duty-cycle control<br/>Encryption and authentication integrated into the protocol, replay protection"]
    G2{{"Milestone: encrypted message over 3 hops on LoRa"}}
    F4["<b>Month 5 — Integration</b><br/>SOS with position, minimal web page, test mode for the demo<br/>Node enrollment and revocation<br/>Full internal run of checklist C1–C14"]
    F5["<b>Month 6 — Polish</b><br/>Bug fixing, documentation, demo rehearsals<br/>Extensions only if the core is complete"]
    G3{{"Final evaluation"}}

    F1 --> G1 --> F2 --> F3 --> G2 --> F4 --> F5 --> G3

    style G1 stroke-width:3px
```

The first milestone is the most important: until the packet format is frozen, security and firmware cannot move forward on their own.

## Risks and mitigations

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Very limited radio bandwidth | Few messages per minute | Short messages, no multimedia, priority queue |
| All nodes hear each other in a classroom | Multi-hop is not visible | Test mode that forces relaying through intermediate nodes (N13) |
| A member slows down or leaves the team | Modules fall behind | Independent modules; extensions can be dropped without touching the core |
| Hardware late or faulty | Development blocked | PC simulator and ESP-NOW prototype with the ESP32 boards already available |
| Encryption mistakes | Security only on paper | Well-established libraries and dedicated security tests |
| A node is lost or stolen | An outsider could read or send messages | Revocation removes the node from the network (N12) |
| Scope too large | Project not finished in 6 months | Checklist limited to the core; new ideas stay as extensions |
| LiPo battery damaged or charged incorrectly | Fire or injury | Charging modules with protection circuits, batteries never left charging unattended |

## Final evaluation checklist

The final evaluation checks these requirements one by one with a live test. Extensions are not part of the checklist.

| ID | Requirement | How it is verified |
| --- | --- | --- |
| C1 | Two nodes exchange a message without internet, Wi-Fi infrastructure or cellular network | No router or internet in use, a 100-byte message appears on the other screen |
| C2 | A message travels across at least 3 hops | Test mode on with a line of at least 4 nodes, the route is shown on the destination node |
| C3 | No duplicated or looping messages | Ring network, every message arrives exactly once |
| C4 | A message for a switched-off node arrives when it is switched back on | Turn off the destination, send, turn it back on within 1 hour: the message arrives without being sent again |
| C5 | The sender receives a delivery acknowledgement | The acknowledgement appears on the sending node |
| C6 | An intermediate node cannot read the content | Show the packet captured on the intermediate node (serial debug output): the content is encrypted |
| C7 | A tampered or replayed message is discarded | With the test tool, resend a captured packet and send a modified copy: the node rejects both |
| C8 | A message can be written and read from the interface | Live use of the web page served by the node; the access point is off until the button is pressed and requires the node's password |
| C9 | An SOS with position overtakes other messages | With the queue full of messages, an SOS sent from a node with GPS reaches every member first, with its position |
| C10 | The same protocol works on ESP-NOW and on LoRa | C1, C2 and C5 run on both radio types with the same protocol code |
| C11 | The simulator runs a network of at least 10 nodes | Run the simulator and its tests |
| C12 | Power and duty cycle stay within legal limits (869.40–869.65 MHz, ≤ 500 mW e.r.p., ≤ 10% duty cycle; 868.0–868.6 MHz, ≤ 25 mW e.r.p., ≤ 1% if the fallback profile is used) | Show the active radio profile; show in the code the frequency (869.525 MHz), the power cap and the duty-cycle budget (360 s per rolling hour); show the live duty-cycle counter and a transmission held back when the budget is used up |
| C13 | An unenrolled or revoked node can neither send nor read messages | Send from an unenrolled node and from a revoked node: every member drops their packets; messages are never encrypted for them |
| C14 | The device shows the network status and works in terminal or relay mode | The screen shows the neighbours; a node switched to relay mode forwards a message and its relay counter increases |
