---
sidebar_position: 4
---

# Batch Schedule

A table of the scheduled batch jobs that run regularly in OMS (order collection/receipt, claims, etc.). Times are in KST.

:::note
For the D2C (own-brand) mall, both orders and claims are integrated in real time.
:::

## GM KR
| Job | Run Time (KST) | Frequency | Description |
| --- | --- | --- | --- |
| Kakao paid-order collection | :20 | Hourly | Collects paid orders from the Kakao channel. (Orders that already have a shipping address are received during the ShopLinker paid-order collection.) |
| Kakao pre-address cancellation check | :00, :20, :40 | Hourly | Checks for cancellations before order confirmation on the Kakao channel. |
| ShopLinker paid-order collection (SIV, SSG, SSF) | :15 | Hourly | Collects paid orders from the SIV, SSG, SSF channels. |
| ShopLinker order confirmation (SIV, SSG, SSF) | :00, :20, :40 | Hourly | Confirms orders (Preparing for Shipment) for orders placed more than 1 hour ago. |
| ShopLinker claim collection (SIV, SSG, SSF) | :25 | Hourly | Collects cancellation/return claims received on the SIV, SSG, SSF channels. |
| Farfetch paid-order collection | :30 | Hourly | Collects paid orders from the Farfetch channel. |
| Farfetch order confirmation / tracking-number creation | :00, :20, :40 | Hourly | Confirms Farfetch orders placed more than 1 hour ago and updates the tracking number. |
| Farfetch shipment request | :40 | Hourly | Processes shipment requests for confirmed Farfetch orders. |
| Farfetch claim collection | :35 | Hourly | Collects cancellation/return claims received on the Farfetch channel. |

## TAM KR
| Job | Run Time (KST) | Frequency | Description |
| --- | --- | --- | --- |
| Kakao order collection (before shipping address input) | :25 | Hourly | Collects paid Kakao orders that do not yet have a shipping address. |
| Kakao order collection (after shipping address input) | :35 | Hourly | Collects Kakao orders that have a shipping address. |
| Kakao order confirmation | :10, :30, :50 | Hourly | Confirms Kakao orders (Preparing for Shipment). |
| Kakao claim collection | :45 | Hourly | Collects cancellation/return claims received on the Kakao channel. |
| Kakao pre-address cancellation check | :50 | Hourly | Checks for cancellations made before the shipping address is entered on the Kakao channel. |
| Kakao exchange/return tracking-number collection | :55 | Hourly | Collects whether return tracking numbers have been entered for Kakao exchanges/returns. |
| Kakao tracking-number transmission | Every 5 min | 5 min | Tracking numbers are saved to a queue at the Packed stage, and every 5 minutes the queued tracking numbers are sent to the Kakao channel. (sent in batches of 100 every 3 seconds) |
| SSG order collection | :35 | Hourly | Collects paid orders from the SSG channel. |
| SSG order confirmation | :10, :30, :50 | Hourly | Confirms SSG orders (Preparing for Shipment). |
| SSG claim collection | :45 | Hourly | Collects cancellation/return claims received on the SSG channel. |
| Naver order collection | Every 15 min | 15 min | Collects paid orders from the Naver channel. |
| Naver order confirmation | :20 | Hourly | Confirms Naver orders (Preparing for Shipment). |
| Naver claim collection | Every 15 min | 15 min | Collects claims received on the Naver channel. Claims are not yet shown in the OMS UI at this step. |
| Naver claim creation (return tracking number created) | :25 | Hourly | Creates OMS claims for Naver claims that have a return tracking number. (Shown in the UI from this point.) |
| Lotte (ShopLinker) | - | - | Same as the GM KR ShopLinker schedule. (Paid-order collection :15 / Order confirmation :00, :20, :40 / Claim collection :25) |
