# L5 — Switchport Security Suite

**APEX Lab Ladder · Tier 0 · YoungTech** — attack my own switch, capture the attacks working, enable defenses, then capture the same attacks failing.

**Status:** In progress. Attack 1 (rogue DHCP) is done, with before and after captures. Attack 2 (ARP spoofing) and attack 3 (MAC flooding) are not done yet.

## Topology

```mermaid
graph TD
  gw["gw — 10.0.10.1<br/>gateway + real DHCP server"]
  sw1["sw1 — access switch"]
  pc1["pc1 — 10.0.10.11"]
  pc2["pc2 — 10.0.10.12"]
  atk["atk — 10.0.10.66<br/>attacker"]
  gw ---|sw1-gw · TRUSTED| sw1
  sw1 ---|sw1-pc1| pc1
  sw1 ---|sw1-pc2| pc2
  sw1 ---|sw1-atk| atk
```

## Attacks and defenses

| Attack | Defense | How it's built here | Cisco equivalent |
|---|---|---|---|
| Rogue DHCP server | DHCP snooping | `tc flower` drops UDP source port 67 on untrusted ports | `ip dhcp snooping` + `ip dhcp snooping trust` |
| ARP spoofing (MITM) | Dynamic ARP Inspection | `tc flower` passes only the port's bound IP/MAC in ARP, drops all other ARP | `ip arp inspection vlan 10` |
| MAC flooding / spoofing | Port security | Bridge port `locked on`, learning off, static FDB entry per port | `switchport port-security` |

**Why not Cisco features directly:** the free Linux nodes have no DHCP snooping, DAI or port security. The same logic is built from Linux bridge and `tc` primitives. Real switches implement these features as hardware ACLs that match packet fields, which is the same model.

## Prerequisites

```bash
sudo apt install -y dsniff dnsmasq-base iputils-arping nftables tcpdump
```

## Build

```bash
sudo ./deploy.sh
sudo ./nx pc1 ping -c 2 10.0.10.1
```

## Evidence

### Attack 1 — Rogue DHCP vs DHCP snooping (2026-11-29)

| | Before defense | After defense |
|---|---|---|
| pc1 lease from | 10.0.10.66 (attacker) | 10.0.10.1 (real server) |
| Default gateway offered | 10.0.10.66 | 10.0.10.1 |
| Drops on sw1-atk | — | 1 packet (the rogue OFFER) |
| Capture | `captures/l5-dhcp-2-rogue-before.pcapng` | `captures/l5-dhcp-3-rogue-after.pcapng` |

Defense: `tc flower` on ingress of the untrusted ports (pc1, pc2, atk) drops UDP source port 67. `sw1-gw` is the trusted port and stays open.

## Failure log

### Session 1 — 2026-11-23/24 (preparing the platform)

| # | Problem | Cause | Fix / lesson |
|---|---|---|---|
| 1 | `apt` couldn't find `nftables`, and none of the 4 packages installed | Typo (`nfttables`); apt aborts the whole install if one name fails | Compare the name in the error with what you meant. Check the simple stuff first |
| 2 | `nft add table bridge` → `Operation not supported` | WSL2 kernel built without nftables bridge filtering | Checked before building. Switched to bridge `locked` ports + `tc flower` (all 4 features tested OK) |
| 3 | Pasted sudo block: `Authentication failed`, commands out of order | sudo's login had expired, and its password prompt swallowed the pasted lines | Run `sudo -v` before pasting multi-line sudo blocks |
| 4 | `"type" is invalid lladdr` | Test interface named `a`: iproute2 read it as the abbreviation for `address` | Never name interfaces after single letters or keywords |

### Session 2 — 2026-11-29 (Attack 1: rogue DHCP)

| # | Problem | Cause | Fix / lesson |
|---|---|---|---|
| 5 | Defense "worked" but the drop counter was 0 | The attack never succeeded; I tested the defense before proving the attack | Always prove the attack works before testing the defense |
| 6 | Rogue lost the race to a real server delayed 2 s | dnsmasq pings an address before offering it (conflict detection, ~3 s); Cisco does the same with `ip dhcp ping packets` | Start the rogue with `--no-ping`, like a real attacker |
| 7 | Two rogue servers running | Step 2 was run twice | Check `pgrep -af l5-atk` before starting anything |
| 8 | `.pcap` files empty or 1 packet | tcpdump was killed before it wrote its buffer | Use `-U` and wait a few seconds before `pkill` |
| 9 | Drop counter read as 0 | Read before the rogue's late offer arrived | Wait a few seconds before reading `tc -s` counters |
| 10 | `rm` on captures: Permission denied | Files created under `sudo` belong to root | `sudo chown -R $USER:$USER captures` |
| 11 | `apt install` failed with 404s | Out-of-date package list | `sudo apt update` first; `--no-install-recommends` skips the GUI |
| 12 | `git push` rejected (non-fast-forward) | Laptop was behind GitHub; started the session without `git pull` | Backed up new work, synced, restored. `git pull` at the start of every session |
| 13 | `git reset --hard` stopped halfway: Permission denied | Root-owned files from `sudo` runs across the repo | `sudo chown -R $USER:$USER ~/netlab-core` at the end of every session |
