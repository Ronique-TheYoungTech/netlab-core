# CCNA v2.0 Lab 01 — Ethernet Collisions

**Young Technologies · CCNA 200-301 v2.0 · Objective 1.1** — what an Ethernet collision is, the shared half-duplex environment where collisions happen, how CSMA/CD handled them, and why switched full-duplex Ethernet works differently.

**Video walkthrough:** [CCNA Lab 01: Ethernet Collisions Explained | Hubs, Switches & CSMA/CD](https://youtu.be/FXWKDIW4OjI)

## Files

| File | What it is |
|---|---|
| [network-a-hub.pkt](network-a-hub.pkt) | Network A: PC0 and PC1 on a hub (shared Ethernet) |
| [network-b-switch.pkt](network-b-switch.pkt) | Network B: PC0 and PC1 on a Cisco 2960 switch (switched Ethernet) |

Both open in Cisco Packet Tracer.

## What is an Ethernet collision?

An Ethernet collision occurs when two or more stations try to transmit at the same time over a shared half-duplex Ethernet medium. This mattered most in traditional Ethernet networks built on hubs or other shared media. Today most Ethernet networks use switches and full-duplex communication, which changes how devices access the network.

A collision is not caused simply by having two computers on the same network. It is caused by simultaneous transmissions on a shared half-duplex medium.

## CSMA/CD

Traditional shared half-duplex Ethernet uses **CSMA/CD**, Carrier Sense Multiple Access with Collision Detection.

- **Carrier sense:** a device listens to the medium before transmitting.
- **Multiple access:** multiple stations share access to the same medium.
- **Collision detection:** a transmitting station monitors the medium to find out whether another transmission has interfered with its own.

The process:

1. A station listens to find out whether the medium is available.
2. If the medium is idle, it begins transmitting.
3. If another station transmits at the same time, a collision can occur.
4. The transmitting stations detect the collision, send a jam signal and stop transmitting.
5. They wait a randomly determined backoff interval, then try again.

## Network A — shared Ethernet with a hub

```mermaid
graph TD
  hub["Hub"]
  pc0["PC0"]
  pc1["PC1"]
  pc0 --- hub
  pc1 --- hub
```

The hub operates at the physical layer, Layer 1 of the OSI model. Unlike a switch, it does not examine destination MAC addresses to make forwarding decisions. It repeats incoming signals out its other ports, so both computers share **one collision domain**. If PC0 and PC1 transmit at the same time, a collision can occur.

### What I did

1. Configured PC0 and PC1 in the same IPv4 /24 subnet (Desktop → IP Configuration on each PC).
2. Pinged PC1 from PC0: replies received.
3. Pinged PC0 from PC1: replies received.

### What it shows

PC0 and PC1 can communicate across the shared segment. A successful ping does not, by itself, prove that a collision occurred. This topology shows the shared-medium environment in which collisions are relevant.

## Network B — switched Ethernet

```mermaid
graph TD
  sw["Cisco 2960 switch"]
  pc0["PC0"]
  pc1["PC1"]
  pc0 ---|Fa0/1| sw
  pc1 ---|Fa0/2| sw
```

The hub is replaced with a Cisco 2960 switch. A switch forwards Ethernet frames based on MAC address information; it does not repeat every incoming signal to every other port. **Each switch port is a separate collision domain**, so this topology has two collision domains where the hub had one.

In normal full-duplex operation each connected device can transmit and receive at the same time. These are separate point-to-point links operating in full duplex, so traditional CSMA/CD collision handling is not required.

### What I did

On the switch CLI:

```
show interfaces status
show interfaces fa0/1
show interfaces fa0/2
```

### What the output showed

| Command | Result |
|---|---|
| `show interfaces status` | Fa0/1 (to PC0) and Fa0/2 (to PC1) both **connected**, in **VLAN 1**, duplex **auto**, speed **auto** |
| `show interfaces fa0/1` | Physical layer **up**, line protocol **up**; MAC (burned-in) address shown; **full-duplex, 100 Mb/s** |
| `show interfaces fa0/2` | Physical layer **up**, line protocol **up**; **full-duplex, 100 Mb/s** |

Both PC links are up/up and running full duplex at 100 Mb/s, which matches the separate point-to-point links described above.

## Reading collision counters

When troubleshooting Ethernet interfaces, engineers may see collision-related counters. Read them in context:

- Collisions are associated with half-duplex Ethernet.
- A collision count on a legacy half-duplex shared segment is not the same as a CRC error, an input error or a general interface error.
- A collision counter is not automatically evidence that a normal full-duplex switched link is having collisions.

Understand the link type and duplex configuration first, then draw conclusions from interface statistics.

## Summary

| | Hub / shared Ethernet | Switch / switched Ethernet |
|---|---|---|
| Collision domain | One, shared by all ports | One per switch port |
| Duplex | Half duplex: one direction at a time on a link | Full duplex: transmit and receive at the same time |
| CSMA/CD | The historical collision-handling mechanism | Not required |
| Forwarding | Repeats signals out other ports (Layer 1) | Forwards frames using MAC addresses |

**Key takeaway:** Ethernet collisions belong to the shared half-duplex environment. Modern switched full-duplex Ethernet works differently because each device has its own point-to-point connection to the switch. Understand the underlying communication environment before interpreting interface statistics or diagnosing network problems.
