# CCNA v2.0 Lab 01 — Ethernet Collisions

**Young Technologies · CCNA 200-301 v2.0 · Objective 1.1** — explain what an Ethernet collision is, identify the shared half-duplex environment where collisions matter, introduce CSMA/CD, and contrast it with modern switched full-duplex Ethernet.

**Video walkthrough:** [CCNA Lab 01: Ethernet Collisions Explained | Hubs, Switches & CSMA/CD](https://youtu.be/FXWKDIW4OjI) (The Young Tech on YouTube)

**Full guide:** [lab-guide.pdf](lab-guide.pdf) — guided practice, topology diagrams and the complete recording script.

## Objectives

- Define an Ethernet collision: overlapping transmissions on a shared half-duplex Ethernet medium.
- Show the shared-medium environment where collisions are relevant (hub).
- Explain CSMA/CD: listen, transmit, detect, back off, retry.
- Contrast it with switched full-duplex Ethernet (switch), where CSMA/CD is not used.
- Interpret collision counters in context, and keep them separate from CRC/FCS and input errors.

## Topology

Two small networks built in Cisco Packet Tracer, using copper straight-through cables.

### Network A — shared Ethernet (hub)

```mermaid
graph TD
  hub["Hub-PT<br/>Layer 1 repeater"]
  pc0["PC0 — 192.168.1.10/24"]
  pc1["PC1 — 192.168.1.11/24"]
  pc0 ---|Fa0 to Port 0| hub
  pc1 ---|Fa0 to Port 1| hub
```

One shared collision domain. The hub repeats incoming signals out its other ports and does not examine destination MAC addresses.

### Network B — switched Ethernet

```mermaid
graph TD
  sw["2960 switch"]
  pc0["PC0 — 192.168.1.10/24"]
  pc1["PC1 — 192.168.1.11/24"]
  pc0 ---|Fa0 to Fa0/1| sw
  pc1 ---|Fa0 to Fa0/2| sw
```

A separate collision domain per switch port. The switch forwards frames using MAC address information; on normal full-duplex links each device transmits and receives at the same time, and CSMA/CD is not used.

## Equipment and software

| Item | Detail |
|---|---|
| Simulator | Cisco Packet Tracer |
| Devices | 2 PCs (PC0, PC1), 1 Hub-PT, 1 Cisco 2960 switch |
| Cabling | Copper straight-through |

## IP addressing

| Device | IPv4 address | Subnet mask |
|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 |
| PC1 | 192.168.1.11 | 255.255.255.0 |

No default gateway is needed for this same-subnet test.

## Procedure

### Practice run — hub topology

1. Place PC0, PC1 and Hub-PT.
2. Connect each PC's FastEthernet0 to a separate hub port with copper straight-through cables.
3. Configure the IP addresses and masks above.
4. On PC0, open **Desktop → Command Prompt** and run `ping 192.168.1.11`.
5. Confirm connectivity. A successful ping proves communication, not that a collision occurred.
6. Send traffic from both PCs and inspect Simulation mode and the event list if useful.

### Practice run — switched topology

1. Set the hub aside and place a 2960 switch.
2. Connect PC0 to Fa0/1 and PC1 to Fa0/2.
3. Keep the same IP addresses and verify connectivity again.
4. If the Packet Tracer switch CLI supports it, inspect the interfaces:

```
show interfaces status
show interfaces fa0/1
show interfaces fa0/2
```

Look for link status and duplex in the actual output. Exact output depends on the simulated device and the Packet Tracer version.

## Evidence rules

| Kind of evidence | What it proves |
|---|---|
| An explicit collision event or a genuine collision counter shown by the simulator or device | A collision occurred |
| Successful ping replies or packet exchanges | Communication only |
| The conceptual diagram in the guide | Illustration only, labeled as such |

**Platform boundary:** Packet Tracer may not expose authentic collision counters or reliably reproduce every legacy Ethernet behavior. No collision-counter changes are forced or fabricated in this lab, and no collision is claimed unless the simulator visibly shows it.

## What the lab demonstrates

| Characteristic | Hub / shared Ethernet | Switch / full-duplex Ethernet |
|---|---|---|
| Collision domain | One shared collision domain | Separate collision domain per switch port |
| Typical duplex | Half-duplex | Full-duplex |
| Transmit and receive | One direction at a time on the link | Simultaneous transmit and receive |
| CSMA/CD | Relevant to shared half-duplex Ethernet | Not used on normal full-duplex links |
| Device behavior | Repeats signals to other ports | Forwards frames using MAC address information |

### CSMA/CD — the historical collision-handling process

Carrier Sense Multiple Access with Collision Detection:

1. **Carrier sense:** a station listens to find out whether the medium is idle.
2. **Multiple access:** multiple stations share access to the same medium.
3. **Collision detection:** a transmitting station detects when another transmission interferes.
4. **Backoff:** after detecting a collision, stations send a jam signal, stop transmitting and wait a random interval.
5. **Retry:** stations try again after the backoff interval.

### Collision counters and errors

Collisions are associated with half-duplex Ethernet. A collision count is not the same thing as a CRC/FCS error or a general input error. Identify the link type and duplex mode before interpreting interface statistics.

## Verification

The demonstration of both topologies is recorded in the [video walkthrough](https://youtu.be/FXWKDIW4OjI). This folder does not yet hold captured Packet Tracer output (ping results, `show interfaces` output or screenshots).

Recording checklist from the guide:

- Both topologies demonstrated
- Hub and switch correctly identified
- Shared collision domain explained
- CSMA/CD explained
- Half-duplex and full-duplex distinguished
- Packet Tracer evidence kept separate from conceptual animation
- No fabricated collision counters or events presented

## Interview readiness

**Why can two computers connected to a hub experience collisions?**
Because they share a half-duplex Ethernet medium. Simultaneous transmissions can interfere with one another.

**Why don't normal full-duplex switched Ethernet links use CSMA/CD?**
Because each device has a dedicated point-to-point link that supports simultaneous transmission and reception. There is no shared-medium collision-handling requirement.

**Does every collision produce a CRC error?**
No. A collision and a CRC/FCS error are different conditions and are not interchangeable troubleshooting indicators.

## Key takeaway

Identify the medium. Understand the duplex mode. Interpret the evidence.
