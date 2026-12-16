---
layout: default
title: "RCU_info (0x33F) — RCU ECU, Tesla Model 3 / Model Y (union) 2026.26.6.5 CH CAN"
description: "RCU ECU message: info. Tesla Model 3 / Model Y (union) CAN bus message RCU_info (0x33F) of RCU ECU, firmware 2026.26.6.5, 6 signals (RCU_infoIndex, RCU_infoBuildType, RCU_infoPcbaID, RCU_infoAssemblyID and 2 more). Bit layout, scaling, units and value tables."
---

# RCU_info (0x33F) — RCU ECU, Tesla Model 3 / Model Y (union) 2026.26.6.5 CH CAN

RCU ECU message: info; frame length from the layout, not yet observed on a vehicle bus. This page documents the 6 signals of RCU_info as defined for Tesla Model 3 / Model Y (union) firmware 2026.26.6.5 on the CH bus.

## Message details

| Property | Value |
|---|---|
| Message name | `RCU_info` |
| CAN id | 0x33F (831) |
| ECU | [RCU ECU](../../rcu.md) |
| Vehicle | Tesla Model 3 / Model Y (union) |
| API name / codename | `AllModels` |
| Coverage scope | Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant. |
| Firmware | 2026.26.6.5 |
| Bus | CH (chassis CAN) |
| Transmitter | RCU |
| Frame length | 8 bytes |
| Cycle time | 10000 ms |
| Signals | 6 |

## Signals of RCU_info

Tesla Model 3 / Model Y (union) CAN bus signals in `RCU_info`: start bit and length, byte order, scaling, unit, range, value table and confidence.

| Signal | Mux | Meaning | Start\|length | Byte order | Signed | Scale | Offset | Unit | Min to max | Values | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `RCU_infoIndex` | selector | RCU ECU: info index | 0\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 | 0 = `DEPRECATED_0`<br>1 = `DEPRECATED_1`<br>2 = `DEPRECATED_2`<br>3 = `DEPRECATED_3`<br>4 = `DEPRECATED_4`<br>5 = `DEPRECATED_5`<br>6 = `DEPRECATED_6`<br>7 = `DEPRECATED_7`<br>8 = `DEPRECATED_8`<br>9 = `DEPRECATED_9`<br>10 = `BUILD_HWID_COMPONENTID`<br>11 = `PCBAID_ASSYID_USAGEID`<br>13 = `APP_CRC`<br>14 = `BOOTLOADER_SVN`<br>15 = `BOOTLOADER_CRC`<br>16 = `SUBCOMPONENT`<br>17 = `APP_GITHASH`<br>18 = `BOOTLOADER_GITHASH`<br>19 = `VERSION_DEPRECATED`<br>20 = `UDS_PROTOCOL_BOOTCRC`<br>22 = `VARIANTCRC`<br>23 = `SUBCOMPONENT2`<br>25 = `PACKAGE_PN_1_7`<br>26 = `PACKAGE_PN_8_14`<br>27 = `PACKAGE_PN_15_20`<br>29 = `PACKAGE_SN_1_7`<br>30 = `PACKAGE_SN_8_14`<br>31 = `SUBCOMPONENT_GITHASH`<br>255 = `END` | plausible |
| `RCU_infoBuildType` |  | RCU ECU: info build type | 8\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 |  | layout-only |
| `RCU_infoPcbaID` | page 11 | RCU ECU: info pcba ID | 16\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 |  | layout-only |
| `RCU_infoAssemblyID` | page 11 | RCU ECU: info assembly ID | 24\|8 | little-endian | unsigned | 1 | 0 |  | 0 to 255 |  | layout-only |
| `RCU_infoUsageID` | page 11 | RCU ECU: info usage ID | 32\|16 | little-endian | unsigned | 1 | 0 |  | 0 to 65535 |  | layout-only |
| `RCU_infoSubUsageID` | page 11 | RCU ECU: info sub usage ID | 48\|16 | little-endian | unsigned | 1 | 0 |  | 0 to 65535 |  | layout-only |

## Multiplexing

`RCU_infoIndex` is the multiplexer selector of this message. Its value picks which group of signals is valid in a frame: page 11 (4 signals). Signals without a page are present in every frame.

## Download the DBC file

- [Tesla Model 3 / Model Y (union) 2026.26.6.5 CH DBC file](../../../../../dbc/AllModels/2026.26.6.5/CH.dbc) (Vector DBC)
- [Same data as JSON](../../../../../dbc/AllModels/2026.26.6.5/CH.json)

## See also

- [All RCU ECU messages (RCU)](../../rcu.md)
- [Signal index A-Z](../../../../signals/index.md)
- [All messages](../../../../messages.md)
- [Documentation home](../../../../index.md)
