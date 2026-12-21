# CCNA v2.0 Lab 03 — Duplex Mismatch

[![CCNA Lab 03: Duplex Mismatch](thumbnail.jpg)](https://youtu.be/snVVUKRG3to)

**Young Technologies · CCNA 200-301 v2.0 · Objective 1.1** — what half-duplex and full-duplex mean, why both ends of an Ethernet link must use compatible duplex settings, and how to test a mismatch without claiming more than the simulator shows.

**Video walkthrough:** [CCNA Lab 03: Duplex Mismatch Explained | Half vs Full Duplex in Packet Tracer](https://youtu.be/snVVUKRG3to)

## Files

| File | What it is |
|---|---|
| [duplex-mismatch.pkt](duplex-mismatch.pkt) | The lab topology: Switch A and Switch B (Cisco 2960-24TT) on one link, Fa0/1 to Fa0/1. Opens in Cisco Packet Tracer |
| [show-interfaces-fa0-1.txt](show-interfaces-fa0-1.txt) | Output from both switches at every stage: baseline, mismatch, after the change, restore, final check |

## Topology

```mermaid
graph LR
  a["Switch A<br/>Cisco 2960-24TT"]
  b["Switch B<br/>Cisco 2960-24TT"]
  a ---|"Fa0/1 — Ethernet — Fa0/1"| b
```

Two switches, one link. No PCs or extra devices; the point is the interface at each end.

## Half-duplex vs. full-duplex

| Mode | What it means |
|---|---|
| Half-duplex | A device transmits **or** receives at any moment, one direction at a time |
| Full-duplex | A device transmits **and** receives at the same time |

Both ends of a point-to-point Ethernet link need compatible duplex operation.

## What I did

1. **Baseline.** Ran `show interfaces FastEthernet0/1` on both switches before changing anything.
2. **Controlled mismatch.** Kept the speed the same and changed only duplex, so one variable is under test:
   ```
   ! Switch A
   configure terminal
   interface FastEthernet0/1
   duplex full
   end

   ! Switch B
   configure terminal
   interface FastEthernet0/1
   duplex half
   end
   ```
3. **Inspected both ends again** with the same command.
4. **Restored** `duplex auto` on both switches.
5. **Verified** both ends one more time.

## What the output showed

| Stage | Switch A Fa0/1 | Switch B Fa0/1 |
|---|---|---|
| Baseline | up / up (connected), Full-duplex, 100Mb/s | up / up (connected), Full-duplex, 100Mb/s |
| After `duplex full` on A | logged link and line protocol **down** | logged link and line protocol **down** |
| After `duplex half` on B | down / down **(disabled)**, Full-duplex, 100Mb/s | down / down **(disabled)**, Half-duplex, 100Mb/s |
| Error counters after the change | 0 input errors, 0 CRC, 0 frame, 0 collisions, 0 late collision | 0 input errors, 0 CRC, 0 frame, 0 collisions, 0 late collision |
| After `duplex auto` on A | logged up | logged up (while still set to half) |
| Final | up / up (connected), Full-duplex, 100Mb/s | up / up (connected), Full-duplex, 100Mb/s |

## Limits of this lab

Packet Tracer accepted both duplex commands, but it did **not** reproduce a degraded link. Instead it took the link down on both ends, and every error and collision counter stayed at 0. The packet and byte counters were identical on both switches at every stage, the same pattern seen in Lab 02, so they do not reflect live traffic.

So the symptoms below are what to expect **on real hardware**. They were explained in the video, not measured here.

## Expected symptoms on real hardware

- The link can stay **up** while performance is poor.
- Lower throughput and retransmissions.
- The **half-duplex** side may report collisions or late collisions.
- The **full-duplex** side may report frame errors.
- The exact symptoms depend on the devices and the traffic.

A link light, or an up/up status, does not prove the duplex settings match.

## Key takeaways

1. Half-duplex and full-duplex are different operating modes.
2. A mismatch can cause poor performance and errors even when the physical link is up.
3. Don't infer a duplex mismatch from one counter alone. Compare both ends and weigh all the evidence.
4. Auto-negotiation behavior and supported options depend on the interface, the hardware and the platform.
5. Troubleshooting sequence: **baseline → compare both ends → change one variable → verify → restore / standardize.**

**A duplex mismatch is diagnosed by comparing both ends of the same link.**
