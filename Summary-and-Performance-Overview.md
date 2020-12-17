## Summary
It seems that different strategies are good for different scenarios. Overall the HeatMap strategy provided the best balance.

## How to improve?
All strategies implemented are non-disruptable. Meaning, that once a plan for a path was created, it cannot get overridden if a better route appears. One should try and implement an `AggressiveRescheduleStrategy` and compare the results.

## Performance Chart
| Scenario | Heat  | Simple | MapDistance |
|----------|-------|--------|-------------|
| 0        | 178   | 178    | 178         |
| 1        | 741   | 741    | 630         |
| 2        | 315   | 315    | 305         |
| 3        | 1073  | 1073   | 982         |
| 4        | 298   | 298    | 328         |
| 5        | 902   | 902    | 839         |
| 6        | 85    | 85     | 85          |
| 7        | 469   | 469    | 469         |
| 8        | 130   | 130    | 130         |
| 9        | 593   | 592    | 629         |
| 10       | 98    | 98     | 202         |
| 11       | 2480  | 2460   | 2028        |
| 12       | 79    | 79     | 79          |
| 13       | 585   | 585    | 556         |
| 14       | 187   | 222    | 140         |
| 15       | 415   | 415    | 349         |
| 16       | 256   | 246    | 269         |
| 17       | 1806  | 1580   | 1409        |
| 18       | 52    | 52     | 52          |
| 19       | 429   | 429    | 381         |
| 20       | 214   | 214    | 219         |
| 21       | 477   | 477    | 369         |
| 22       | 298   | 292    | 292         |
| 23       | 1704  | 1351   | 1120        |
| TOTAL    | 13864 | 13283  | 12040       |