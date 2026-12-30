# Sky tram transfer performance

The offline simulation moved 1,024 ticket holders across 16 lines. The last traveler boarded at 524.5 seconds and arrived at 577.8 seconds in every run. The median elapsed time fell by **14.6%** in the final comparison. The release used 250.8 ms and the development build used 214.1 ms. The initial comparison measured 245 and 205.9 ms respectively.

The comparison uses the same computer and scenario. Each version ran once to warm up, then nine more times in alternating order. The figures include simulation and test bookkeeping. They exclude drawing the scene, loading CM and interacting with other mods. Memory figures measure allocations on the simulation thread.

| Run | Build | Elapsed ms | CPU ms | Bytes allocated |
| ---: | --- | ---: | ---: | ---: |
| 1 | Development | 226.4 | 234.4 | 7288912 |
| 2 | 0.6.60 | 283.7 | 281.2 | 7288912 |
| 3 | 0.6.60 | 250.8 | 250.0 | 7288912 |
| 4 | Development | 214.1 | 218.8 | 7288912 |
| 5 | Development | 227.7 | 218.8 | 7288912 |
| 6 | 0.6.60 | 233.8 | 234.4 | 7288912 |
| 7 | 0.6.60 | 243.7 | 250.0 | 7288912 |
| 8 | Development | 222.8 | 218.8 | 7288912 |
| 9 | Development | 203.7 | 203.1 | 7288912 |
| 10 | 0.6.60 | 248.4 | 250.0 | 7288912 |
| 11 | 0.6.60 | 266.1 | 265.6 | 7288912 |
| 12 | Development | 221.2 | 218.8 | 7288912 |
| 13 | Development | 202.0 | 203.1 | 7288912 |
| 14 | 0.6.60 | 260.4 | 250.0 | 7288912 |
| 15 | 0.6.60 | 247.9 | 250.0 | 7288912 |
| 16 | Development | 209.7 | 187.5 | 7288912 |
| 17 | Development | 203.1 | 203.1 | 7288912 |
| 18 | 0.6.60 | 299.0 | 296.9 | 7288912 |

A separate comparison ran two trains at 15, 30, 60 and 144 frames per second, in both directions. One rebuilt every cabin position on every frame. The other kept the current positions between stops, refreshing them at the platform, on cancellation or after a clock or side change. All 16 slots matched in each of 34,186 frames. The moving car reused the cabin layout in 22,174 frames.

[View the matching cabin and exit images](../Screenshots/Checkpoints.md)
