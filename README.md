# Cisco Packet Tracer: Configure a Wireless Router and Clients

<p align="center"><img src="assets/project-banner.svg" alt="Wireless Router Configuration — Cisco Packet Tracer project banner" width="100%"></p>

<p align="center">
  <img alt="Cisco Packet Tracer" src="https://img.shields.io/badge/Tool-Cisco%20Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white">
  <img alt="Networking" src="https://img.shields.io/badge/Domain-Computer%20Networking-2457A6?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-Lab%20Documentation-informational?style=for-the-badge">
</p>

## Project overview

This lab documents the setup of a small home network in Cisco Packet Tracer. It brings together cable-based Internet access, a wireless router, wired desktop computers, and a wireless laptop. The router is configured to provide dynamic IPv4 addressing and protected Wi-Fi access.

The work is organized into three phases: physical connectivity, router and WLAN configuration, and client addressing/connectivity checks.

> **Portfolio project:** Original study notes and a lab walkthrough accompanying the supplied Cisco Packet Tracer activity. This is an independent learning project, not an official Cisco publication. The activity file is available below; simulation test results remain to be verified.

## Download the Packet Tracer activity

[**Open or download wireless-router-client.pka**](wireless-router-client.pka)

Open this file in Cisco Packet Tracer. GitHub may show a binary preview message; use the **Download raw file** button if needed. The activity is at the repository root, matching the actual uploaded location.

## Learning objectives

- Identify and connect coaxial and Ethernet links in a home network.
- Connect a cable modem to a home wireless router's Internet/WAN interface.
- Access a router's web-based configuration interface from a wired client.
- Configure DHCP client capacity and administrative credentials.
- Configure a 2.4 GHz wireless network with an SSID and WPA2-Personal security.
- Connect a laptop to the WLAN and validate client connectivity.
- Distinguish wired Ethernet connectivity from wireless association and IP configuration.

## Lab topology

The logical layout is shown below. This original diagram is for documentation and is not a screenshot of the Packet Tracer workspace.

<p align="center"><img src="assets/network-topology.svg" alt="Home network topology showing cable modem, splitter, wireless router, wired PCs and Wi-Fi laptop" width="100%"></p>

## Devices and connections

| From | Interface | To | Interface | Medium |
|---|---|---|---|---|
| Cable splitter | Coaxial1 | Cable modem | Port 0 | Coaxial |
| Cable splitter | Coaxial2 | TV | Port 0 | Coaxial |
| Cable modem | Port 1 | Home wireless router | Internet | Copper straight-through |
| Office PC | FastEthernet0 | Home wireless router | GigabitEthernet 1 | Copper straight-through |
| Bedroom PC | FastEthernet0 | Home wireless router | GigabitEthernet 2 | Copper straight-through |
| Laptop | Wireless adapter | Home wireless router | 2.4 GHz WLAN | Wireless |

## Configuration summary

| Setting | Lab value |
|---|---|
| Wireless band | 2.4 GHz |
| SSID | `MyHome` |
| Wireless security | WPA2-Personal |
| DHCP | Enabled on the home router |
| Maximum DHCP clients | 10 |
| Client addressing | DHCP |
| Router management | Web GUI from Office PC |

**Credential hygiene:** The source exercise uses example passwords. Those values are deliberately not reproduced here. For a real router, use unique strong administrator and Wi-Fi passwords and do not commit credentials to GitHub.

## Implementation guide

1. **Connect the provider equipment.** Use coaxial links from the splitter to the cable modem and television.
2. **Connect the router.** Connect the modem's Ethernet port to the router's Internet port using a copper straight-through cable.
3. **Connect wired clients.** Connect the Office PC and Bedroom PC to separate LAN ports on the router.
4. **Obtain an address.** Set the Office PC to DHCP and note the router's default-gateway address.
5. **Open the router GUI.** Browse to the default gateway from the Office PC and sign in using the credentials configured in the simulation.
6. **Set DHCP capacity.** Set the maximum number of DHCP users to 10 and save the settings.
7. **Secure administration.** Replace the default router administrator password and save the configuration.
8. **Configure Wi-Fi.** Enable the 2.4 GHz radio and set the network name to `MyHome`.
9. **Enable WLAN security.** Select WPA2-Personal, enter a strong passphrase, and save.
10. **Connect the laptop.** Select `MyHome`, provide the passphrase, and verify association.
11. **Configure the Bedroom PC.** Set its IPv4 configuration to DHCP.
12. **Test access.** From each client, browse to the lab's test host (shown in the exercise as `skillsforall.srv`) and record the result.

Detailed notes are available in [docs/](docs/).

## Validation checklist

Mark each item only after confirming it in your own Packet Tracer simulation.

- [ ] TV receives the cable connection and displays a program.
- [ ] Cable modem is connected to the router's Internet port.
- [ ] Office PC receives an IPv4 configuration through DHCP.
- [ ] Router GUI is reachable from the Office PC.
- [ ] DHCP client limit is set to 10.
- [ ] Router administration password has been changed in the simulation.
- [ ] 2.4 GHz WLAN is enabled with SSID `MyHome`.
- [ ] WPA2-Personal is enabled for the WLAN.
- [ ] Laptop associates successfully and receives an IPv4 address.
- [ ] Bedroom PC receives an IPv4 configuration through DHCP.
- [ ] Internet/test-host access is verified from all three clients.

> These are validation steps, not a claim that every test has already been independently executed or passed.

## Repository structure

```text
.
├── README.md
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-device-connections.md
│   ├── 03-router-configuration.md
│   ├── 04-wireless-security.md
│   ├── 05-dhcp-ip-addressing.md
│   ├── 06-connectivity-testing.md
│   ├── 07-troubleshooting.md
│   ├── 08-osi-and-packet-journey.md
│   └── source-attribution.md
├── assets/
│   ├── project-banner.svg
│   ├── network-topology.svg
│   └── screenshots/
├── packet-tracer/
│   └── README.md
└── wireless-router-client.pka
```

## Tools and concepts

**Tool:** Cisco Packet Tracer  
**Concepts:** Ethernet, coaxial cabling, home router, WAN/LAN interfaces, DHCP, IPv4, default gateway, WLAN, SSID, WPA2-Personal, client connectivity.

## Further learning

- Explore the [OSI model and packet journey](docs/08-osi-and-packet-journey.md).
- Review [device connections](docs/02-device-connections.md) and identify each interface in the simulated topology.
- Compare DHCP addressing on the wired clients and the wireless laptop.
- Explain the role of the default gateway and how clients reach networks beyond their local subnet.
- Test and document what changes when the WLAN is disabled or its security settings are incorrect.

## Author

**Nil Kamal Saha**  
GitHub: [@nilkamalsaha](https://github.com/nilkamalsaha)

---

*This is an independent learning portfolio project. Cisco and Packet Tracer are trademarks of Cisco and/or its affiliates. This repository is not sponsored, endorsed, or maintained by Cisco.*
