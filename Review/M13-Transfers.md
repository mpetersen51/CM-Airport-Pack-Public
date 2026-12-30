# M13 · Offline performance checks

This comparison uses the 0.6.56 baseline and the development build through M18 parcel tracking. Each process runs on the same machine. The harness excludes city rendering, CM agents and GPU work. Times describe the measured loops, in milliseconds. Allocations cover the test thread.

![Platform during the 32-hall test](../Screenshots/M13-Platform.jpg)

## Median of nine runs

One warmup per workload and build. Run order alternates. The transfer workload was added after 0.6.56.

| Workload | Version | Elapsed ms | CPU ms | Allocated bytes |
| --- | --- | ---: | ---: | ---: |
| 240 days across 32 halls | 0.6.56 | 16 | 31.2 | 37672 |
| 240 days across 32 halls | Development | 15.6 | 15.6 | 37672 |
| 96 days with 128 tills | 0.6.56 | 122.8 | 125 | 840992 |
| 96 days with 128 tills | Development | 126.6 | 140.6 | 840992 |
| 1,024 ticket holders | Development | 217.1 | 203.1 | 7126936 |

## Outcomes

Both versions drained the two shared workloads with matching counts. The 240-day run handled 16,128,000 visits. The district run handled 1,536,000 visits with 1,536 clearances and $1,917,134 in shop fees. Maximum district wait was three simulated days.

The transfer run starts with 64 ticket holders at each of 16 origin halls. Eight Sky tram lines and eight subway lines serve 16 destinations. Routes refresh every 11 simulated seconds. The checks enforce platform queue order, a boarding event per ticket, correct destination, identity retention and empty queues at the end. Its elapsed time covers simulated passenger and train updates at 30 ticks per second.

## Measurements

~~~text
240 days across 32 halls / 0.6.56
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 19.2 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.3 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 16.0 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 17.1 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.9 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.7 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.3 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 16.2 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 16.4 ms, CPU 31.2 ms, allocated 37672 bytes

240 days across 32 halls / development
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 18.5 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.8 ms, CPU 31.2 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.3 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.6 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.7 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 16.0 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.2 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.2 ms, CPU 15.6 ms, allocated 37672 bytes
32 halls, 240 days, 16128000 visits, peak queue per hall 2520, oldest sampled queue head 1 days, final backlog 0, elapsed 15.3 ms, CPU 15.6 ms, allocated 37672 bytes

96 days with 128 tills / 0.6.56
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 121.7 ms, CPU 109.4 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 130.0 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 122.8 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 118.0 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 117.9 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 139.1 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 144.5 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 120.0 ms, CPU 109.4 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 125.5 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes

96 days with 128 tills / development
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 124.1 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 117.6 ms, CPU 109.4 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 125.5 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 123.3 ms, CPU 125.0 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 131.3 ms, CPU 140.6 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 163.5 ms, CPU 156.2 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 160.0 ms, CPU 171.9 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 126.6 ms, CPU 140.6 ms, allocated 840992 bytes, heap delta 848032 bytes
District: 1536000 visits, 1536 clearances, 128 tills, fees 1917134, peak queue 690, maximum wait 3 days, final backlog 0, elapsed 134.5 ms, CPU 140.6 ms, allocated 840992 bytes, heap delta 848032 bytes

1,024 ticket holders / development
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 202.8 ms, CPU 203.1 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 251.0 ms, CPU 250.0 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 214.0 ms, CPU 203.1 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 237.6 ms, CPU 234.4 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 201.1 ms, CPU 171.9 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 219.8 ms, CPU 234.4 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 242.2 ms, CPU 234.4 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 217.1 ms, CPU 203.1 ms, allocated 7126936 bytes
M13 transfers: 1024 arrivals, 16 lines, peak queued 1024, last boarding 524.5 s, final arrival 568.3 s, elapsed 208.0 ms, CPU 203.1 ms, allocated 7126936 bytes

~~~
