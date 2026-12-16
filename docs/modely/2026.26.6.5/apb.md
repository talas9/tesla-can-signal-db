---
layout: default
title: "APB ECU (APB) CAN messages and signals — Tesla Model Y 2026.26.6.5"
description: "Tesla Model Y APB CAN bus messages and signals of the APB ECU (APB) for firmware 2026.26.6.5: 2 messages, 25 signals with bit layout, scaling and value tables."
---

# APB ECU (APB) CAN messages and signals — Tesla Model Y 2026.26.6.5

All 2 messages of the APB ECU (APB) documented for Tesla Model Y firmware 2026.26.6.5, across the buses that carry them.

API name / codename: `ModelY`. ModelY gateway-map export; ETH includes messages without known CAN routes; enum names do not establish coverage of every vehicle generation or hardware variant.

| Message | Bus | Id | Length | Cycle | Signals |
|---|---|---|---:|---:|---:|
| [`APB_info`](ch/apb/apb_info.md) | CH | 0x548 | 8 |  | 2 |
| [`APB_status`](ch/apb/apb_status.md) | CH | 0x258 | 8 | 100 ms | 23 |

[Documentation home](../../index.md) | [Signal index A-Z](../../signals/index.md)
