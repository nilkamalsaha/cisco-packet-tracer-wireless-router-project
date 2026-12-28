# 02 — Device Connections

## Cable and port plan

| Source | Source interface | Destination | Destination interface | Cable |
|---|---|---|---|---|
| Cable splitter | Coaxial1 | Cable modem | Port 0 | Coaxial |
| Cable splitter | Coaxial2 | TV | Port 0 | Coaxial |
| Cable modem | Port 1 | Home wireless router | Internet | Copper straight-through |
| Office PC | FastEthernet0 | Home wireless router | GigabitEthernet 1 | Copper straight-through |
| Bedroom PC | FastEthernet0 | Home wireless router | GigabitEthernet 2 | Copper straight-through |
| Laptop | Wireless adapter | Home wireless router | 2.4 GHz WLAN | Wireless |

## Connection procedure

1. Choose the coaxial cable from the Connections palette.
2. Connect the splitter's Coaxial1 port to Port 0 on the cable modem.
3. Connect the splitter's Coaxial2 port to Port 0 on the TV.
4. Turn on the TV and check that the simulation shows a program image.
5. Choose a copper straight-through cable.
6. Connect cable modem Port 1 to the router's Internet port.
7. Connect Office PC FastEthernet0 to router GigabitEthernet 1.
8. Connect Bedroom PC FastEthernet0 to router GigabitEthernet 2.

## Why the links matter

The coaxial links represent the cable provider's services. The Ethernet link between the modem and router provides the router's upstream connection. The PC-to-router links connect wired hosts to the home LAN. The laptop joins through the wireless LAN rather than a physical Ethernet cable.
