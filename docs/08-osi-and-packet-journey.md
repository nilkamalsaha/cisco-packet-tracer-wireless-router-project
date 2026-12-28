# 08 — OSI Model and Packet Journey

## How this lab maps to the OSI model

| OSI layer | Name | Role in this lab |
|---|---|---|
| 7 | Application | Web browser requests the lab test host; DHCP and DNS are application-layer protocols. |
| 6 | Presentation | Data representation and encoding are handled by application stacks; this lab does not configure this layer separately. |
| 5 | Session | Communication sessions are managed by the network/application stack; not configured separately here. |
| 4 | Transport | TCP can carry web traffic; UDP carries DHCP and commonly DNS queries. |
| 3 | Network | IPv4 addresses and default gateway support communication beyond the local subnet. |
| 2 | Data Link | Ethernet and Wi-Fi frames use MAC addresses for local delivery. Wireless security operates at the link layer. |
| 1 | Physical | Ethernet electrical signals and Wi-Fi radio signals carry bits. Coaxial cable carries the cable-service signal. |

## Example: wired PC opening the test host

1. The browser requests the hostname. The client needs DNS resolution before it can connect by IP address.
2. The client compares the destination IP with its own subnet. For an off-subnet destination, it forwards the packet to its default gateway.
3. The client uses ARP if it needs the gateway's MAC address on the local Ethernet network.
4. The PC encapsulates the IP packet in an Ethernet frame addressed to the gateway's MAC address.
5. The router receives the frame, removes its Layer 2 header, and forwards the IP packet toward the destination using its routing information. A typical home router may apply NAT for outbound Internet traffic, but this is not independently verified in this activity.
6. The destination's response follows the return path. The browser displays the result if name resolution and connectivity succeed.

## Example: wireless laptop

The laptop first associates with the WLAN using the configured SSID and security settings. After association it obtains an IP configuration through DHCP. The IP-layer routing logic is similar to the wired PC, but the local frames travel over Wi-Fi rather than Ethernet.

## DHCP message sequence

| Message | Purpose |
|---|---|
| Discover | Client searches for a DHCP server. |
| Offer | Server proposes network configuration. |
| Request | Client requests the offered lease. |
| Acknowledgment | Server confirms the lease. |

DHCP typically uses UDP ports 67 (server) and 68 (client). The client receives an IP address, subnet mask, default gateway and, when supplied, DNS server settings.

## What to verify in Packet Tracer

- Inspect the PC's IP address, subnet mask, default gateway and DNS server.
- Confirm the laptop's wireless association and DHCP lease separately.
- Use Simulation mode to inspect protocol events where supported.
- Record actual results in [connectivity testing](06-connectivity-testing.md). Do not assume the diagram proves the activity is complete.

## Important distinction

The topology diagram represents intended logical connectivity. It is not proof of actual packet delivery. A successful browser test is stronger evidence that multiple components (addressing, gateway, name resolution and end-to-end access) work together.
