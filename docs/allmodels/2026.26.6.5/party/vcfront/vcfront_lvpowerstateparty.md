---
layout: default
title: "VCFRONT_LVPowerStateParty (0x3E1) — Front body controller, Tesla Model 3 / Model Y (union) 2026.26.6.5 PARTY CAN"
description: "Vector__XXX ECU message: LV power state party. Tesla Model 3 / Model Y (union) CAN bus message VCFRONT_LVPowerStateParty (0x3E1) of Front body controller, firmware 2026.26.6.5, 1 signals (VCFRONT_vehiclePowerStatePTY). Bit layout, scaling, units and value tables."
---

# VCFRONT_LVPowerStateParty (0x3E1) — Front body controller, Tesla Model 3 / Model Y (union) 2026.26.6.5 PARTY CAN

Vector__XXX ECU message: LV power state party; frame length from the layout, not yet observed on a vehicle bus. This page documents the 1 signals of VCFRONT_LVPowerStateParty as defined for Tesla Model 3 / Model Y (union) firmware 2026.26.6.5 on the bus1 bus.

## Message details

| Property | Value |
|---|---|
| Message name | `VCFRONT_LVPowerStateParty` |
| CAN id | 0x3E1 (993) |
| ECU | [Front body controller](../../vcfront.md) |
| Vehicle | Tesla Model 3 / Model Y (union) |
| API name / codename | `AllModels` |
| Coverage scope | Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant. |
| Firmware | 2026.26.6.5 |
| Bus | bus1 (inferred PARTY) |
| Transmitter | other |
| Frame length | 8 bytes |
| Cycle time | not cyclic or not known |
| Signals | 1 |

## Signals of VCFRONT_LVPowerStateParty

Tesla Model 3 / Model Y (union) CAN bus signals in `VCFRONT_LVPowerStateParty`: start bit and length, byte order, scaling, unit, range, value table and confidence.

| Signal | Meaning | Start\|length | Byte order | Signed | Scale | Offset | Unit | Min to max | Values | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| `VCFRONT_vehiclePowerStatePTY` | Front body controller: vehicle power state PTY | 0\|2 | little-endian | unsigned | 1 | 0 |  | 0 to 3 |  | layout-only |

## Download the DBC file

- [Tesla Model 3 / Model Y (union) 2026.26.6.5 PARTY DBC file](../../../../../dbc/AllModels/2026.26.6.5/PARTY.dbc) (Vector DBC)
- [Same data as JSON](../../../../../dbc/AllModels/2026.26.6.5/PARTY.json)

## See also

- [All Front body controller messages (VCFRONT)](../../vcfront.md)
- [Signal index A-Z](../../../../signals/index.md)
- [All messages](../../../../messages.md)
- [Documentation home](../../../../index.md)
