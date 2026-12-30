# Save compatibility after 0.6.63

The offline replay wrote the same 32-hall test airport with each of 34 historical releases, read it with the development code and saved it twice. All 34 reached layout v29. The two new saves matched byte for byte for every file listed below. Each run also rejected ten damaged layout or concession files.

### Following a DHL parcel through the upgrade

The seven releases from 0.6.57 through 0.6.63 saved a freight register. In each run, flight D0123 had already dispatched 83 parcels. The first load earned one $95 credit. After both reloads, its parcels stayed off the rollers and the credit remained $95. The next flight was still D0417. Eleven sorted loads and eight waiting loads accounted for 1,577 distinct pending parcel numbers. Both scans found every one. In all seven runs the original freight file and both converted copies had the same SHA-256 digest, `8F418511E158889489BCC40640DD367B8EF87A3D2B86F9AC04C0E087F2CAB577`.

![Scanner after the second reload of the 0.6.63 fixture](../Screenshots/M13-FreightReload.jpg)

The offline render shows **3.05-02-001** at the sensor, the first parcel of the second load accepted on day five of month three. RAMP marks a sorted load. Blender draws the labels from the saved replay. The test uses the mod’s binary read and write routines outside the game. A populated CM city and live text visibility still need validation.

### File sizes in bytes

Each cell gives the size written by the historical build followed by the size after conversion. A dash means this replay did not test a freight file for that build. The test covers 13 starting formats, including separate runs for both releases that wrote v23.

| Release | Layout | Airport | Concessions | Freight |
| --- | --- | ---: | ---: | ---: |
| 0.6.30 | v9 | 10158 to 12938 | 32 to 40 | — |
| 0.6.31 | v11 | 10921 to 12962 | 36 to 40 | — |
| 0.6.32 | v16 | 12077 to 12962 | 36 to 40 | — |
| 0.6.33 | v18 | 12237 to 12962 | 36 to 40 | — |
| 0.6.34 | v19 | 12273 to 12962 | 40 to 40 | — |
| 0.6.35 | v21 | 12533 to 12962 | 40 to 40 | — |
| 0.6.36 | v22 | 12693 to 12962 | 40 to 40 | — |
| 0.6.37 | v23 | 12693 to 12962 | 40 to 40 | — |
| 0.6.38 | v23 | 12693 to 12962 | 40 to 40 | — |
| 0.6.39 | v24 | 12853 to 12962 | 40 to 40 | — |
| 0.6.40 | v25 | 12972 to 13078 | 40 to 40 | — |
| 0.6.41 | v26 | 12977 to 13081 | 40 to 40 | — |
| 0.6.42 | v26 | 12977 to 13081 | 40 to 40 | — |
| 0.6.43 | v26 | 12977 to 13081 | 40 to 40 | — |
| 0.6.44 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.45 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.46 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.47 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.48 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.49 | v28 | 14741 to 14745 | 40 to 40 | — |
| 0.6.50 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.51 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.52 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.53 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.54 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.55 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.56 | v29 | 14745 to 14745 | 40 to 40 | — |
| 0.6.57 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.58 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.59 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.60 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.61 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.62 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
| 0.6.63 | v29 | 15038 to 15038 | 40 to 40 | 208 to 208 |
