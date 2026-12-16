---
layout: default
title: "APB ECU (APB) CAN messages and signals — Tesla Model Y 2025.20.8"
description: "Tesla Model Y APB CAN bus messages and signals of the APB ECU (APB) for firmware 2025.20.8: 2 messages, 24 signals with bit layout, scaling and value tables."
---

# APB ECU (APB) CAN messages and signals — Tesla Model Y 2025.20.8

All 2 messages of the APB ECU (APB) documented for Tesla Model Y firmware 2025.20.8, across the buses that carry them.

API name / codename: `ModelY`. ModelY gateway-map export; ETH includes messages without known CAN routes; enum names do not establish coverage of every vehicle generation or hardware variant.

| Message | Bus | Id | Length | Cycle | Signals |
|---|---|---|---:|---:|---:|
| [`APB_info`](ch/apb/apb_info.md) | CH | 0x548 | 8 |  | 2 |
| [`APB_status`](eth/apb/apb_status.md) | ETH | 0x258 | 8 | 100 ms | 22 |

[Documentation home](../../index.md) | [Signal index A-Z](../../signals/index.md)
