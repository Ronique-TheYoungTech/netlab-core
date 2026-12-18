# CCNA v2.0 Lab 02 — Interface Errors

**Young Technologies · CCNA 200-301 v2.0 · Objective 1.1** — how to read interface statistics on a switch-to-switch Ethernet link: speed, duplex, packet statistics and error counters, and what a zero error count does and does not prove.

**Video walkthrough:** [CCNA Lab 02: Interface Errors Explained | Speed, Duplex & Error Counters](https://youtu.be/Mlb16nXg3l8)

## Files

| File | What it is |
|---|---|
| [interface-errors.pkt](interface-errors.pkt) | The lab topology: SW-A and SW-B on one Ethernet link. Opens in Cisco Packet Tracer (saved in 8.2.2) |
| [show-interfaces-fa0-24.txt](show-interfaces-fa0-24.txt) | `show interfaces fa0/24` output from both switches |

## Topology

```mermaid
graph LR
  a["SW-A<br/>Cisco 2960-24TT"]
  b["SW-B<br/>Cisco 2960-24TT"]
  a ---|"Fa0/24 — crossover cable — Fa0/24"| b
```

The topology is intentionally simple: two Cisco 2960 switches joined by one Ethernet link. The focus is the interface at each end of that connection.

## What I did

1. Connected SW-A Fa0/24 to SW-B Fa0/24 with a crossover cable.
2. Set the hostnames, SW-A and SW-B. Everything else is at its default, including speed and duplex.
3. Ran the same command on both switches and compared the two ends:

```
show interfaces fa0/24
```

## What the output showed

| Field | SW-A Fa0/24 | SW-B Fa0/24 |
|---|---|---|
| Status | up, line protocol up (connected) | up, line protocol up (connected) |
| Duplex and speed | Full-duplex, 100 Mb/s | Full-duplex, 100 Mb/s |
| Input errors | 0 | 0 |
| CRC / frame / overrun / ignored / abort | 0 / 0 / 0 / 0 / 0 | 0 / 0 / 0 / 0 / 0 |
| Output errors / collisions / late collisions | 0 / 0 / 0 | 0 / 0 / 0 |
| Total output drops | 0 | 0 |

Both ends are up/up, agree on speed and duplex, and report no errors. That is a healthy set of reported statistics at the time of inspection.

## Reading the output

| Counter | What it tells you |
|---|---|
| Packets and bytes, input and output | How much traffic the interface has processed in each direction |
| Input errors | The total for receive-side problems, including the counters below |
| CRC | Frames that failed the checksum, so the data was damaged in transit |
| Frame | Frames received with an invalid format |
| Overrun | Frames lost because they arrived faster than the receiver could handle them |
| Late collision | A collision detected after the first 64 bytes of a frame were sent; a common sign of a duplex mismatch |

## Limits of this lab

This lab teaches how to read the output. It does not reproduce a fault, and one part of the output should not be treated as measured data.

Both switches report the same traffic counters: 956 packets and 193,351 bytes in, 2,357 packets and 263,570 bytes out. On a real link with only two devices, what SW-A sends is what SW-B receives, so SW-A's output should line up with SW-B's input. Here it does not (2,357 against 956). The matching values look like they are filled in by the simulator, not counted from live traffic.

That is a reason to inspect both ends: one switch alone would have looked normal. On real hardware I would run `clear counters`, generate traffic, and check which counters increase.

## Key takeaways

1. **Inspect both ends.** Never assume both sides of an Ethernet connection have identical conditions.
2. **Understand speed and duplex.** These settings describe how an interface operates.
3. **Read packet statistics.** Input and output counters help establish how much traffic an interface has processed.
4. **Understand error counters.** CRC errors, frame errors, overruns and other counters provide clues during troubleshooting.
5. **Use evidence, not assumptions.** A zero counter is a valid observation, not proof that every possible fault has been eliminated.

Zero errors do not prove that a cable, an interface or the whole network is free from faults. Counters are evidence, considered alongside other troubleshooting information.

**Don't just look at the output. Understand what the output is telling you.**
