# netlab-core

My network engineering lab portfolio: the **APEX Lab Ladder**, built from Tier 0 foundations toward advanced routing, security and automation. Every lab runs on free tools, is rebuilt from code, and is documented with evidence: configs, scripts, packet captures, test results, and a log of what broke and how I fixed it.

## Environment

| Layer | Component |
|---|---|
| Host | Windows 11 laptop (~8 GB RAM) |
| Linux | WSL2, Ubuntu |
| Containers | Docker |
| Lab platform | [Containerlab](https://containerlab.dev) with lightweight Linux / FRRouting nodes |
| Tooling | Python, Jinja2, Bash, Wireshark captures, Git |

Full build and rebuild steps: [docs/lab-build.md](docs/lab-build.md).

## Tier 0 labs

| Lab | Topic | What it proves | Evidence |
|---|---|---|---|
| [L01](docs/lab-build.md) | Home lab build | A reproducible lab platform: WSL2 + Docker + Containerlab, with a two-node smoke test | Topology file, node inspection, ping test |
| [L02](labs/L02-addressing-plan/) | Enterprise addressing plan (IPv4 + IPv6) | Hierarchical, summarizable addressing for a four-site company, with per-VLAN sizing and headroom | Addressing workbook, summarization math |
| [L03](labs/L03-baseline-template/) | Baseline hardening template | Generating a secure "golden config" for Cisco devices with Python and Jinja2 | Template, render script, generated config |
| [L04](labs/L04-vlans-trunking-routing/) | VLANs, 802.1Q trunking, inter-VLAN routing | Six VLANs across three switches, native VLAN moved off VLAN 1, routing done two ways (router-on-a-stick, then SVIs) | Deploy scripts, reachability matrices, packet captures, failure log |
| [L05](labs/L05-switchport-security/) | Switchport security suite (**in progress, attack 1 of 3 done**) | Attacking my own switch with a rogue DHCP server, then proving the defense stops it. ARP spoofing and MAC flooding are next. | Before/after packet captures, failure log |

L05 is still in progress. Labs L06–L12 complete Tier 0 and are added here as I work through them.

## CCNA 200-301 v2.0 labs

A separate series that follows the new CCNA v2.0 exam objectives in order, each lab paired with a video walkthrough. Full index: [ccna-v2/](ccna-v2/).

| Lab | Objective | Topic | Evidence |
|---|---|---|---|
| [Lab 01](ccna-v2/lab01-ethernet-collisions/) | 1.1 | Ethernet collisions: hub vs switch, shared half-duplex collision domain, CSMA/CD, and why switched full-duplex links don't use it | Packet Tracer files, `show interfaces` results, video walkthrough |
| [Lab 02](ccna-v2/lab02-interface-errors/) | 1.1 | Interface errors: reading speed, duplex, packet statistics and error counters on both ends of a switch-to-switch link, and what zero errors does not prove | Packet Tracer file, `show interfaces` output from both switches, video walkthrough |
| [Lab 03](ccna-v2/lab03-duplex-mismatch/) | 1.1 | Duplex mismatch: a controlled full/half test on both ends of one link, restore and verify, and an honest record of what Packet Tracer did and did not reproduce | Packet Tracer file, `show interfaces` output from both switches at every stage, video walkthrough |

## How the labs are documented

- **Topology** as a diagram in the README
- **Rebuild from zero**: the commands to recreate the lab from scratch
- **Verification**: tests and captures showing it works
- **Failure log**: what went wrong, what I tried, and the fix
- **Interview summary**: how I'd explain the lab and its design choices

## How this repo is maintained

I do the lab work myself. Documentation is drafted with AI assistance (Claude) from the commands, outputs and notes recorded during each session. Commits made with AI assistance either show Claude as the author or carry a `Co-Authored-By` line.

## Earlier work

My earlier, now-archived lab repos: [phase1-network-foundations](https://github.com/Ronique-TheYoungTech/phase1-network-foundations) (16 Packet Tracer labs), [phase1.5-bridge-skills](https://github.com/Ronique-TheYoungTech/phase1.5-bridge-skills), [lab00-physical-infrastructure-foundations](https://github.com/Ronique-TheYoungTech/lab00-physical-infrastructure-foundations), and [it-support-network-baseline-labs](https://github.com/Ronique-TheYoungTech/it-support-network-baseline-labs).

## Author

**Ronique Young** · B.S. Information Technology (Network Management)
