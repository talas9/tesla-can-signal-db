---
layout: default
title: "APB ECU (APB) CAN messages and signals — Tesla Model 3 / Model Y (union) 2025.20.8"
description: "Tesla Model 3 / Model Y (union) APB CAN bus messages and signals of the APB ECU (APB) for firmware 2025.20.8: 2 messages, 24 signals with bit layout, scaling and value tables."
---

# APB ECU (APB) CAN messages and signals — Tesla Model 3 / Model Y (union) 2025.20.8

All 2 messages of the APB ECU (APB) documented for Tesla Model 3 / Model Y (union) firmware 2025.20.8, across the buses that carry them.

API name / codename: `AllModels`. Combined Model3/ModelY dataset; ETH includes messages without known CAN routes, not every Tesla model or variant.

| Message | Bus | Id | Length | Cycle | Signals |
|---|---|---|---:|---:|---:|
| [`APB_info`](ch/apb/apb_info.md) | CH | 0x548 | 8 |  | 2 |
| [`APB_status`](eth/apb/apb_status.md) | ETH | 0x258 | 8 | 100 ms | 22 |

[Documentation home](../../index.md) | [Signal index A-Z](../../signals/index.md)
