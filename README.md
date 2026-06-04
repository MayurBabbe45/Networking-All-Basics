# Networking — Quick Reference

This README summarizes the key networking concepts collected in the companion notes. For the full, detailed notes see [Networking notes](Networking All Basics/Networking notes.md#L1).

**What this repo contains**
- **Notes**: Detailed study notes and examples. See [Networking notes](Networking All Basics/Networking notes.md#L1).

**How to use these notes**
- **Read top-to-bottom**: start with basic concepts (units, ports, topologies), then study models (OSI, TCP/IP), and finally device behaviors and metrics.
- **Use examples**: the notes include a concrete OSI → web-transaction example to connect theory with practice.

**Key Topics (at-a-glance)**
- **Ports**: 16-bit space (0–65535). Well-known ports 0–1023. Example: HTTP=80, MongoDB=27017.
- **Speed units**: kbps, Mbps, Gbps (decimal prefixes used in notes).
- **Connection types**: physical (fiber, coax) and wireless (Wi‑Fi, cellular, Bluetooth).
- **Network scales**: LAN, MAN, WAN (SONET/Frame Relay mentioned).
- **Topologies**: Bus, Star, Ring, Tree, Mesh.

**Models**
- **OSI (7 layers)**: Application, Presentation, Session, Transport, Network, Data Link, Physical — each layer summarized in the notes with plain-English descriptions and interview talking points.
- **TCP/IP (5 layers)**: Application (combines OSI 7–5), Transport (TCP/UDP), Internet (IP), Data Link, Physical.

**Transport & TCP features**
- **Connection-oriented**: TCP establishes connections (three-way handshake).
- **Reliability**: retransmission, ordering, flow control, congestion control.
- **UDP**: low-latency, unreliable datagrams (useful for streaming/real-time).

**Important network devices**
- **Repeater / Hub** (Layer 1): regenerate or broadcast bits; hubs keep devices in the same collision domain.
- **Bridge / Switch** (Layer 2): forward frames using MAC addresses; switches separate collision domains.
- **Router** (Layer 3): route based on IP; used for WAN and inter-network routing.

**NAT & IP assignment**
- **NAT**: translates private source IPs to a global address at the router; backwards mapping required for responses.
- **DHCP**: assigns private IPs (leases) within a local network; router often acts as DHCP server.

**Network metrics and troubleshooting**
- **Ping/RTT**: round-trip time for packets.
- **Packet loss / Jitter / Throughput / Latency**: metrics to evaluate performance.

**Quick command**
- Check your public IP: `curl ifconfig.me -s` (from the notes).

**Next steps**
- Review the full notes at [Networking notes](Networking All Basics/Networking notes.md#L1) for diagrams and examples.
- Tell me if you want a version of this README tailored for interviews, lab exercises, or flashcards — I can generate that next.

---
_Generated from the notes in this folder._
