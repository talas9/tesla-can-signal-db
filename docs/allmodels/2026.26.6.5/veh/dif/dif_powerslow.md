---
layout: default
title: "DIF_powerSlow (0x2E9) — Front drive inverter, Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH CAN"
description: "Vector__XXX ECU message: power slow. Tesla Model 3 / Model Y (union) CAN bus message DIF_powerSlow (0x2E9) of Front drive inverter, firmware 2026.26.6.5, 6 signals (DIF_elecPowerSlow, DIF_heatPowerOptimalSlow, DIF_heatPowerMaxSlow, DIF_heatPowerActualSlow and 2 more). Bit layout, scaling, units and value tables."
---

# DIF_powerSlow (0x2E9) — Front drive inverter, Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH CAN

Vector__XXX ECU message: power slow; frame length from the layout, not yet observed on a vehicle bus. This page documents the 6 signals of DIF_powerSlow as defined for Tesla Model 3 / Model Y (union) firmware 2026.26.6.5 on the VEH bus.

## Message details

| Property | Value |
|---|---|
| Message name | `DIF_powerSlow` |
| CAN id | 0x2E9 (745) |
| ECU | [Front drive inverter](../../dif.md) |
| Vehicle | Tesla Model 3 / Model Y (union) |
| API name / codename | `AllModels` |
| Coverage scope | Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant. |
| Firmware | 2026.26.6.5 |
| Bus | VEH (vehicle CAN) |
| Transmitter | other |
| Frame length | 8 bytes |
| Cycle time | not cyclic or not known |
| Signals | 6 |

## Signals of DIF_powerSlow

Tesla Model 3 / Model Y (union) CAN bus signals in `DIF_powerSlow`: start bit and length, byte order, scaling, unit, range, value table and confidence.

| Signal | Meaning | Start\|length | Byte order | Signed | Scale | Offset | Unit | Min to max | Values | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| `DIF_elecPowerSlow` | Front drive inverter: elec power slow | 0\|11 | little-endian | unsigned | 0.5 | 0 |  | 0 to 1023.5 |  | layout-only |
| `DIF_heatPowerOptimalSlow` | Front drive inverter: heat power optimal slow | 16\|8 | little-endian | unsigned | 0.08 | 0 |  | 0 to 20.4 |  | layout-only |
| `DIF_heatPowerMaxSlow` | Front drive inverter: heat power max slow | 24\|8 | little-endian | unsigned | 0.08 | 0 |  | 0 to 20.4 |  | layout-only |
| `DIF_heatPowerActualSlow` | Front drive inverter: heat power actual slow | 32\|8 | little-endian | unsigned | 0.08 | 0 |  | 0 to 20.4 |  | layout-only |
| `DIF_excessHeatCommandSlow` | Front drive inverter: excess heat command slow | 40\|8 | little-endian | unsigned | 0.08 | 0 |  | 0 to 20.4 |  | layout-only |
| `DIF_drivePowerMaxSlow` | Front drive inverter: drive power max slow | 48\|9 | little-endian | unsigned | 1 | 0 |  | 0 to 511 |  | layout-only |

## Download the DBC file

- [Tesla Model 3 / Model Y (union) 2026.26.6.5 VEH DBC file](../../../../../dbc/AllModels/2026.26.6.5/VEH.dbc) (Vector DBC)
- [Same data as JSON](../../../../../dbc/AllModels/2026.26.6.5/VEH.json)

## See also

- [All Front drive inverter messages (DIF)](../../dif.md)
- [Signal index A-Z](../../../../signals/index.md)
- [All messages](../../../../messages.md)
- [Documentation home](../../../../index.md)
