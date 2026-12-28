# 06 — Connectivity Testing

## Test plan

| Client | Connection type | Test |
|---|---|---|
| Office PC | Wired Ethernet | Browse to `skillsforall.srv` |
| Bedroom PC | Wired Ethernet | Browse to `skillsforall.srv` |
| Laptop | Wireless | Confirm WLAN association, then browse to `skillsforall.srv` |

## Record your observations

Complete this table after running the simulation.

| Check | Observed result | Evidence screenshot |
|---|---|---|
| Office PC DHCP lease | Pending verification | — |
| Bedroom PC DHCP lease | Pending verification | — |
| Laptop WLAN association | Pending verification | — |
| Laptop test-host access | Pending verification | — |
| Office PC test-host access | Pending verification | — |
| Bedroom PC test-host access | Pending verification | — |

## Interpreting the checks

A successful wireless association confirms that the laptop can join the WLAN. A valid DHCP lease confirms that the client obtained network settings. Successful access to the test host provides an additional end-to-end connectivity check. These are separate checks and should be recorded independently.
