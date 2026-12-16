---
layout: default
title: "VCSEC_authenticationWithMac (0x4B7) — Vehicle security controller, Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH CAN"
description: "Vector__XXX ECU message: authentication with mac. Tesla Model 3 / Model Y (union) CAN bus message VCSEC_authenticationWithMac (0x4B7) of Vehicle security controller, firmware 2026.26.6.5, 1 signals (VCSEC_vehicleLockStatus2). Bit layout, scaling, units and value tables."
---

# VCSEC_authenticationWithMac (0x4B7) — Vehicle security controller, Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH CAN

Vector__XXX ECU message: authentication with mac; frame length from the layout, not yet observed on a vehicle bus. This page documents the 1 signals of VCSEC_authenticationWithMac as defined for Tesla Model 3 / Model Y (union) firmware 2026.26.6.5 on the VEH bus.

## Message details

| Property | Value |
|---|---|
| Message name | `VCSEC_authenticationWithMac` |
| CAN id | 0x4B7 (1207) |
| ECU | [Vehicle security controller](../../vcsec.md) |
| Vehicle | Tesla Model 3 / Model Y (union) |
| API name / codename | `AllModels` |
| Coverage scope | Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant. |
| Firmware | 2026.26.6.5 |
| Bus | VEH (vehicle CAN) |
| Transmitter | other |
| Frame length | 8 bytes |
| Cycle time | not cyclic or not known |
| Signals | 1 |

## Signals of VCSEC_authenticationWithMac

Tesla Model 3 / Model Y (union) CAN bus signals in `VCSEC_authenticationWithMac`: start bit and length, byte order, scaling, unit, range, value table and confidence.

| Signal | Meaning | Start\|length | Byte order | Signed | Scale | Offset | Unit | Min to max | Values | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| `VCSEC_vehicleLockStatus2` | Vehicle security controller: vehicle lock status2 | 0\|4 | little-endian | unsigned | 1 | 0 |  | 0 to 15 |  | layout-only |

## Download the DBC file

- [Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH DBC file](../../../../../dbc/AllModels/2026.26.6.5/VEH.dbc) (Vector DBC)
- [Same data as JSON](../../../../../dbc/AllModels/2026.26.6.5/VEH.json)

## See also

- [All Vehicle security controller messages (VCSEC)](../../vcsec.md)
- [Signal index A-Z](../../../../signals/index.md)
- [All messages](../../../../messages.md)
- [Documentation home](../../../../index.md)
