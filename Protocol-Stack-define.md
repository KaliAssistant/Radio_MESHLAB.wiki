# ORBIT Protocol Stack

**ORBIT** = **Opportunistic Routing Based Interconnected Topology**

A lightweight, flexible communication model designed for radio mesh networks.  
Inspired by OSI, but customized for dynamic, resource-constrained, and opportunistic wireless environments.

---

## Layer Definitions

| Layer | Name | Description |
|:------|:-----|:------------|
| L1 | **Physical (PHY)** | RF modules, antennas, and modulation methods (LoRa, FSK, OOK, Sub-GHz, AFM...) |
| L2 | **RadioLib Interface** | Sending/Receiving raw packets using physical radio interfaces (includes module-native CRC if available) |
| L2.5 | **OEMR (Opportunistic Encrypted Mesh Routing)** | Combines MAC addressing, lightweight routing (OEMR), packet source encryption, neighbor management |
| L4 | **RadioTCP** | Minimal reliable transport layer, with SAPUFR flags, basic ports (optional if needed) |
| L5+ | **Application Layer** | User applications, sessions, data interpretation, encryption at session level |

![img](./ORBIT_define.png)

---

## Why ORBIT?

- **Opportunistic**: Nodes forward packets based on current best options, no heavy routing tables needed.
- **Lightweight**: Fits tiny embedded systems (MCUs, FPGAs, SoCs).
- **Secure**: Source encryption included early at the L2.5 stage.
- **Hierarchical**: Each layer is simple but connects cleanly into the next.
- **Scalable**: Handles 10s to 1000s of nodes without massive overhead.

---

> ORBIT enables real-world radio mesh networks to behave like dynamic, self-healing constellations — fast, lightweight, and always adapting.

---
## Repository
- [Radio_ORBIT](https://github.com/KaliAssistant/Radio_ORBIT) - A lightweight, flexible communication model designed for Radio Mesh AREA Network. 
