---
layout: default
title: "APB_info (0x548) — APB ECU, Tesla Model 3 / Model Y (union) 2026.26.6.5 CH CAN"
description: "Vector__XXX ECU message: info. Tesla Model 3 / Model Y (union) CAN bus message APB_info (0x548) of APB ECU, firmware 2026.26.6.5, 2 signals (APB_infoIndex, APB_buildType). Bit layout, scaling, units and value tables."
---

# APB_info (0x548) — APB ECU, Tesla Model 3 / Model Y (union) 2026.26.6.5 CH CAN

Vector__XXX ECU message: info; frame length from the layout, not yet observed on a vehicle bus. This page documents the 2 signals of APB_info as defined for Tesla Model 3 / Model Y (union) firmware 2026.26.6.5 on the CH bus.

## Message details

| Property | Value |
|---|---|
| Message name | `APB_info` |
| CAN id | 0x548 (1352) |
| ECU | [APB ECU](../../apb.md) |
| Vehicle | Tesla Model 3 / Model Y (union) |
| API name / codename | `AllModels` |
| Coverage scope | Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant. |
| Firmware | 2026.26.6.5 |
| Bus | CH (chassis CAN) |
| Transmitter | other |
| Frame length | 8 bytes |
| Cycle time | not cyclic or not known |
| Signals | 2 |

## Signals of APB_info

Tesla Model 3 / Model Y (union) CAN bus signals in `APB_info`: start bit and length, byte order, scaling, unit, range, value table and confidence.

| Signal | Meaning | Start\|length | Byte order | Signed | Scale | Offset | Unit | Min to max | Values | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| `APB_infoIndex` | APB ECU: info index | 0\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 |  | layout-only |
| `APB_buildType` | APB ECU: build type | 8\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 |  | layout-only |

## Download the DBC file

- [Tesla Model 3 / Model Y (union) 2026.26.6.5 CH DBC file](../../../../../dbc/AllModels/2026.26.6.5/CH.dbc) (Vector DBC)
- [Same data as JSON](../../../../../dbc/AllModels/2026.26.6.5/CH.json)

## See also

- [All APB ECU messages (APB)](../../apb.md)
- [Signal index A-Z](../../../../signals/index.md)
- [All messages](../../../../messages.md)
- [Documentation home](../../../../index.md)
