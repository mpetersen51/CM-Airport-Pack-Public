# Airport Pack walkable areas

The survey starts at each building’s walking camera position on the indicated floor. It follows connected floor triangles in four directions on a 0.75 m grid. Walls and overhead clearance are tested every 0.125 m. The spans measure the reachable sample bounds. Some areas include exterior pavement. Narrow passages may be missed. A connected sample does not establish access to every room or story.

See the [main terminal atlas](FloorAtlas.svg) for the separate 34 passenger halls.

| Model | Asset | Entry height (m) | Span (m) | Points | Sample |
| --- | --- | ---: | ---: | ---: | --- |
| Regional terminal | `t1` | 0.00 | 37.50 × 5.25 | 380 | Connected |
| Metropolitan terminal | `t2` | 5.01 | 40.50 × 10.50 | 674 | Connected |
| International terminal | `t3` | 5.01 | 43.50 × 17.25 | 1220 | Connected |
| Executive flight center | `fbo` | 0.11 | 22.50 × 14.25 | 551 | Connected |
| Gate concourse | `pier` | 0.11 | 66.00 × 13.50 | 1439 | Connected |
| Satellite concourse | `pier2` | 0.11 | 100.50 × 21.00 | 3655 | Connected |
| Panorama lounge | `lounge` | 0.11 | 27.00 × 17.25 | 768 | Connected |
| Baggage claim hall | `bags` | 0.11 | 43.50 × 26.25 | 1837 | Connected |
| TSA checkpoint hall | `tsa` | 0.11 | 24.00 × 16.50 | 683 | Connected |
| TSA screening center | `tsa2` | 0.11 | 42.00 × 24.00 | 1683 | Connected |
| Customs pavilion | `cbp` | 0.11 | 30.00 × 18.00 | 904 | Connected |
| International arrivals | `cbp2` | 0.11 | 54.00 × 32.25 | 2992 | Connected |
| Connections and recheck | `recheck` | 0.11 | 27.00 × 17.25 | 686 | Connected |
| Passport control | `passport` | 0.11 | 36.00 × 15.00 | 900 | Connected |
| Airport hotel | `hotel` | 0.11 | 51.00 × 19.50 | 1484 | Connected |
| Rail interchange | `train` | 0.13 | 73.50 × 9.75 | 1157 | Connected |
| Coach station | `bus` | 0.11 | 33.00 × 11.25 | 610 | Connected |
| Operations center | `ops` | 0.11 | 30.00 × 23.25 | 1190 | Connected |
| Air medical center | `med` | 0.11 | 21.00 × 20.25 | 743 | Connected |
| Flight school | `academy` | 0.11 | 25.50 × 12.00 | 490 | Connected |
| Airport police | `police` | 0.11 | 21.00 × 15.00 | 547 | Connected |
| Rental car center | `rental` | 0.11 | 36.00 × 19.50 | 1179 | Connected |
| Flying club hangar | `hangar` | 0.00 | 20.25 × 18.00 | 652 | Connected |
| Regional maintenance | `shed` | 0.13 | 43.50 × 39.00 | 2808 | Connected |
| Widebody hangar | `heavy` | 0.13 | 100.50 × 96.00 | 16741 | Connected |
| Twin hangars | `twins` | 0.08 | 63.00 × 28.50 | 2741 | Connected |
| Fire station | `fire` | 0.10 | 31.50 × 24.00 | 1169 | Connected |
| Crash response base | `fire2` | 0.10 | 57.00 × 31.50 | 2946 | Connected |
| Air freight depot | `cargo` | 0.08 | 58.50 × 39.00 | 3550 | Connected |
| Cargo logistics hub | `cargo2` | 0.08 | 105.00 × 58.50 | 10230 | Connected |
| Bonded customs warehouse | `bonded` | 0.08 | 46.50 × 33.00 | 2329 | Connected |
| Air mail center | `mail` | 0.08 | 36.00 × 22.50 | 1048 | Connected |
| Flight kitchen | `cater` | 0.08 | 25.50 × 25.50 | 941 | Connected |
| Snow removal depot | `snow` | 0.08 | 43.50 × 25.50 | 1646 | Connected |
| Vehicle workshop | `garage` | 0.08 | 24.00 × 18.00 | 541 | Connected |
| Refrigerated storage | `cold` | 0.08 | 39.00 × 36.00 | 2198 | Connected |
| Harbour spiral tower | `atc0` | 22.65 | 6.00 × 6.00 | 45 | Connected |
| Cable mast tower | `atc1` | 42.65 | 9.00 × 4.50 | 57 | Connected |
| Diamond tower | `atc2` | 50.65 | 11.25 × 11.25 | 126 | Connected |
| Tulip control tower | `atc3` | 85.65 | 12.00 × 13.50 | 185 | Connected |
| Commuter jet bridge | `gate0` | 3.15 | 15.00 × 2.25 | 69 | Connected |
| Glass jet bridge | `gate1` | 4.15 | 24.00 × 2.25 | 109 | Connected |
| Dual deck jet bridge | `gate2` | 4.75 | 33.00 × 2.25 | 149 | Connected |
| Elevated pedestrian link | `walk` | 5.26 | 34.50 × 3.00 | 235 | Connected |
| Terminal garage | `park` | 0.24 | 59.25 × 32.25 | 3125 | Connected |
| Express garage | `park1` | 0.24 | 35.25 × 22.50 | 1236 | Connected |
| Solar garage | `park2` | 0.24 | 63.00 × 28.50 | 2991 | Connected |
| Garden garage | `park3` | 0.24 | 49.50 × 26.25 | 2080 | Connected |
| Interchange garage | `park4` | 0.24 | 73.50 × 34.50 | 4198 | Connected |
| Terminal exchange underground garage | `subpark0` | -7.76 | 60.00 × 32.25 | 2838 | Connected |
| Express pickup underground garage | `subpark1` | -7.76 | 34.50 × 21.75 | 1055 | Connected |
| EV charging underground garage | `subpark2` | -7.76 | 63.00 × 27.75 | 2576 | Connected |
| Garden court underground garage | `subpark3` | -7.76 | 49.50 × 26.25 | 1845 | Connected |
| Rail interchange underground garage | `subpark4` | -7.76 | 73.50 × 33.75 | 3510 | Connected |
| Self check-in kiosks | `kiosk` | 0.00 | 6.00 × 1.50 | 22 | Connected |
| Summit tent terminal | `peaks` | 0.11 | 118.50 × 46.50 | 9752 | Connected |
| Tensile plaza canopy | `canopy` | 0.00 | 19.50 × 4.50 | 189 | Connected |
| Skylight civic hall | `civic` | 0.11 | 82.50 × 46.50 | 6725 | Connected |
| Pier connector 32 m | `link` | 4.43 | 3.00 × 10.50 | 75 | Connected |
| Twin-sided gate pier | `sat` | 4.43 | 3.00 × 10.50 | 75 | Connected |
| Four-way gate junction | `court` | 4.43 | 3.00 × 10.50 | 75 | Connected |
| ATC • Ribbon control campus | `center` | 76.65 | 15.00 × 12.75 | 220 | Connected |
| 747-8 passenger gate | `dock748` | 4.89 | 49.50 × 4.50 | 395 | Connected |
| A380 upper deck gate | `docka380` | 4.89 | 49.50 × 4.50 | 395 | Connected |
| 777 long haul gate | `dock777` | 4.89 | 49.50 × 4.50 | 395 | Connected |
| International gate gallery | `gallery` | 4.54 | 94.50 × 21.00 | 3388 | Connected |
| Terminal D  •  Widebody gates | `t4` | 4.54 | 94.50 × 21.00 | 3388 | Connected |
| Regional airfield | `hub0` | 0.00 | 37.50 × 5.25 | 380 | Connected |
| City gateway | `hub1` | 5.01 | 40.50 × 10.50 | 674 | Connected |
| International hub | `hub2` | 5.01 | 43.50 × 17.25 | 1220 | Connected |
| Glazed entry bay | `lobby` | 0.03 | 15.00 × 6.75 | 210 | Connected |
| Concourse bay 16 m | `mod16` | 4.82 | 15.00 × 14.25 | 406 | Connected |
| Concourse bay 32 m | `mod32` | 4.82 | 30.00 × 14.25 | 806 | Connected |
| Pier corner | `corner` | 4.82 | 15.00 × 14.25 | 406 | Connected |
| Pier T junction | `fork` | 4.82 | 15.00 × 14.25 | 406 | Connected |
| Secure transfer link | `securitywing` | 5.26 | 34.50 × 3.00 | 235 | Connected |
| Arrivals bridge | `arrlink` | 5.26 | 34.50 × 3.00 | 235 | Connected |
| Station skywalk | `railwalk` | 5.26 | 34.50 × 3.00 | 235 | Connected |
| Baggage reclaim wing | `pavilion` | 0.11 | 30.00 × 19.50 | 1001 | Connected |
| Airport hotel annex | `suites` | 0.11 | 28.50 × 19.50 | 786 | Connected |
| Rescue vehicle bay | `rescuebay` | 0.08 | 15.00 × 18.00 | 387 | Connected |
| Ground equipment bay | `gse` | 0.08 | 25.50 × 24.00 | 788 | Connected |
| Airport shuttle line 160 m | `apm` | 0.03 | 46.50 × 12.00 | 506 | Connected |
| Grand departures hall | `vault` | 5.01 | 54.00 × 22.50 | 2055 | Connected |
| International arrivals hall | `welcome` | 5.01 | 54.00 × 22.50 | 2055 | Connected |
| Security atrium | `screening` | 5.01 | 54.00 × 22.50 | 2055 | Connected |
| Skybridge concourse | `spine` | 4.86 | 18.75 × 54.00 | 1739 | Connected |
| A320 boarding pier | `a320bay` | 3.07 | 34.50 × 6.75 | 408 | Connected |
| Elevated tram station | `tramstop` | 0.03 | 33.00 × 18.00 | 1032 | Connected |
| Underground tram station | `metrostop` | 0.03 | 19.50 × 7.50 | 207 | Connected |
| Pedestrian tunnel entrance | `pedstop` | 0.03 | 19.50 × 7.50 | 207 | Connected |
| Military apron operations | `baseops` | 0.11 | 28.50 × 21.00 | 899 | Connected |
| Express parcel hub | `parcelhub` | 0.11 | 31.50 × 25.50 | 1262 | Connected |
| Presidential reception lounge | `viparrival` | 0.11 | 28.50 × 19.50 | 890 | Connected |
| Flight school and rental desk | `flightlab` | 0.11 | 22.50 × 18.00 | 636 | Connected |
| Island ferry and flight terminal | `harbor` | 0.11 | 25.50 × 18.00 | 706 | Connected |
| Air rescue receiving station | `airmed` | 0.11 | 25.50 × 24.00 | 1008 | Connected |
| Regional commuter hall | `commuter` | 0.11 | 31.50 × 18.00 | 900 | Connected |
| Aircraft delivery inspection hall | `delivery` | 0.11 | 36.00 × 24.00 | 1430 | Connected |
| Hardened shelter and military apron | `hardened` | 0.12 | 31.50 × 38.25 | 2010 | Connected |
| Presidential hangar and escort court | `vipbay` | 0.13 | 49.50 × 59.25 | 5028 | Connected |
| Aircraft final assembly line | `assembly` | 0.12 | 55.50 × 57.75 | 5365 | Connected |
| Downdraft paint hangar | `paintshop` | 0.12 | 48.00 × 51.75 | 4033 | Connected |
