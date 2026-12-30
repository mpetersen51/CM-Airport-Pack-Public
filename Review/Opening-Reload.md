# M14 · The morning after opening

All 16 test airports passed. Each connected two main terminals to a two-level concourse. After two reloads, all 64 underground shops were reachable from each hall using either standard or step-free routes. The shop records and next-day fees matched the uninterrupted run byte for byte.

The simulation settled opening day once, then recorded ten more purchases. One came from the first hall, two from the second, three from the upper concourse and four from the lower concourse. With no new shoppers the following day, each till posted its outstanding sales once. Retrying settlement produced no extra payment. Across all layouts that accounts for 160 late purchases.

## Results by terminal pair

Opening-day visits count shoppers at each location. Fees are the airport’s share in game currency. Each row is a separate simulated opening.

| Halls | Arrivals | Exited | Upper visits | Lower visits | Hall visits | Day one fees | Day two fees |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| IND / SYD | 2837 | 2682 | 201 | 724 | 202 | 3871 | 173 |
| PER / MEL | 2804 | 2494 | 188 | 673 | 187 | 3613 | 173 |
| BNE / ATL | 2837 | 2682 | 199 | 715 | 213 | 3781 | 172 |
| BUF / DTW | 2837 | 2682 | 198 | 709 | 220 | 3793 | 174 |
| LAX / MCO | 2804 | 2494 | 188 | 678 | 182 | 3601 | 172 |
| DEN / DFW | 2837 | 2682 | 204 | 734 | 189 | 3980 | 172 |
| JFK / LGA | 2837 | 2682 | 204 | 734 | 189 | 3973 | 172 |
| PDX / IAD | 2837 | 2682 | 204 | 734 | 189 | 3981 | 172 |
| AMS / LHR | 2804 | 2494 | 191 | 687 | 170 | 3685 | 173 |
| CDG / MAD | 2804 | 2494 | 194 | 697 | 157 | 3789 | 172 |
| MUC / IST | 2804 | 2494 | 188 | 676 | 184 | 3606 | 174 |
| DXB / DOH | 2804 | 2494 | 188 | 677 | 183 | 3575 | 173 |
| SIN / PKX | 2804 | 2494 | 188 | 678 | 182 | 3552 | 173 |
| HKG / KIX | 2804 | 2494 | 188 | 675 | 185 | 3606 | 173 |
| ICN / BOM | 2804 | 2494 | 188 | 675 | 185 | 3601 | 173 |
| BKK / AUH | 2804 | 2494 | 188 | 675 | 185 | 3608 | 173 |

## What remains

This offline test uses the mod’s district, room, concourse, layout extension and concession serializers in memory. It does not load a CM city, follow real citizens or verify the city budget. M14 still needs a populated city saved after construction and reloaded twice in CM.

[View Indianapolis and Sydney](../Screenshots/Checkpoints.md) · [Milestone tracker](../Milestones.md)
