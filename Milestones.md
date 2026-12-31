# Airport Pack completion plan

Starting point **0.6.28**. M numbers track player outcomes across releases. A build can contain several milestones. Run the simulation suite offline. Keep gameplay changes reversible and separate observed CM residents from simulated visitors.

## Status and sequence

The [0.6.87 checkpoint log](Progress.md) and [offline report](Review/Offline-0.6.87.txt) cover the private test package. See the [latest images](Screenshots/Checkpoints.md) and [test results](#0687-offline-checkpoints). M14 still needs a live session.

| ID | Player outcome | Depends on | Status |
| --- | --- | --- | --- |
| M01 | Reliable boarding during holds, refreshes and gate changes | 0.6.28 | Passed offline in 0.6.29 |
| M02 | Passenger recovery and useful reasons for waiting | M01 | Passed offline in 0.6.29 |
| M03 | Continuous passenger paths between buildings and gates | M02 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M04 | Two-level concourses and accessible transfers | M03 | Shared station lifts and shop approaches passed offline in 0.6.87. Live checks under M14 |
| M05 | Individual departures, airlines and player overrides | M01 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M06 | Multiple aircraft, safe taxi routes and independent bays | M05 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M07 | Baggage, ramp teams and turnaround dependencies | M02, M06 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M08 | Arrivals, customs, missed connections and onward travel | M04, M05, M07 | Reclaim across delayed service and interrupted deliveries passed offline in 0.6.87. Native return trips tracked under M09 |
| M09 | City access and staff journeys | M02, M08 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M10 | Shop visits, revenue and airport accounts | M04, M08 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M11 | Construction, interiors and environmental polish | M03, M04 | Offline scenarios passed in 0.6.87. See scope below and M14 |
| M12 | Operational disruptions and emergency response | M06, M07, M09 | Offline scenarios passed in 0.6.87. Live checks under M14 |
| M13 | Performance, compatibility and release checks | M01–M12 | Offline suite passed in 0.6.87. Live dependencies remain under M14 |
| M14 | Live validation and release decision | M13, approval to run CM | Live IND and SYD test observed. Populated-city and regular package checks pending |
| M15 | Terminal architecture and passenger amenities | M04, M11 | Offline scenarios passed in 0.6.87. See scope below and M14 |
| M16 | Weather, aircraft systems and airfield construction | M06, M07 | Offline scenarios passed in 0.6.87. See scope below and M14 |
| M17 | Ground access, parking and transit networks | M09, M10 | Subway platform walks, boarding turns and ticket tracking passed offline in 0.6.87. Live confirmation pending under M14 |
| M18 | Eight specialist airport types | M05, M07, M10 | Offline scenarios passed in 0.6.87. See scope below and M14 |
| M19 | Sound, staff, retail activity and flight information | M05, M11 | Train and door cues, flight calls, board highlights and rolling luggage passed offline in 0.6.87. Live listening pending under M14 |

M13 and M14 apply across the pack, including M15–M19. Dependencies describe the checks needed for completion. Implementation can proceed across the workstreams together.

## Beta readiness for 0.6.87

**Closed testing continues. Public beta is pending M14.** The earlier 0.6.55 temporary city loaded 333 selections, 84 placements, seven street sections, both transport links and 64 shops with recorded sales. The Sky tram reached Sydney and opened its doors. A player entered a custom message and reported a good overall test, with no passengers visibly entering the tram. The autosave completed before the first airport street was built.

### Outstanding work

| Milestones | Next evidence or implementation |
| --- | --- |
| M01–M05 | Follow one real passenger from check-in through security, shopping, lifts and a gate change to a named aircraft. Check a hold and release. |
| M06–M09 | Observe adjacent aircraft, luggage and ramp vehicles. Verify native passenger and staff identities, curb access, return trips and missed connections in a populated city. CM controls native destinations. |
| M10–M12 | Reconcile store and city accounts. Check rotated construction, undo, bulldozing and obstructions. Cause a closure, dispatch responders and verify recovery. |
| M13–M14 | Repeat the scenario on the regular package, save after construction, reload twice and measure busy-day frame time and memory with and without other mods. |
| M15–M16 | Compare the two retail displays beside security with the hall directory. Replace a tenant, close the hall and reopen it. Watch a document check and a tray crossing the scanner, then close a lane and check all three monitors. Check the scope view at both eyepieces, identify a flight and verify the walk camera returns on exit. Follow a traveler into an amenity. Check the case and shoes on entry and exit, then verify the return to the aisle on the same side of TSA. Walk the different terminal floors. Inspect equipment, cargo loaders, control surfaces, wheel contact, winter operations and pavement joins. The designs use shared modules at game scale. |
| M17 | Save during boarding and again between stations. Reload twice and check the same ticket, car, door, destination and crossing counts. Block one station approach, follow a ticket through an open door and verify the arrival side is reachable. Repeat with an isolated patch of water between the hall and station. Walk both elevated platforms and all three Rail interchange entrances. Confirm the two hall codes, follow a rider from street to train and back, and check a fifth passenger gets the next available door. Follow a subway passenger through the street doors. Check that a second passenger waits while the lift is away and that the suitcase clears the sill. At the lift select Follow again to switch to the platform. Check for street noise while underground and return to the street manually. From the surface list, open a subway ticker and use Watch doors. Check the selected passenger and stop on both sides of a closure. Let a passenger still on the stairs miss a departure. Confirm that a ready passenger at a different door boards and the first passenger keeps the same door for the next train. Test Follow CM rider from the line and resident inspector through a complete transfer. Ride both station lifts, then walk down each stairwell. Use Find rider in mixed and CM only modes to confirm camera framing, all three flights up the stairs, boarding at the reserved door and the underground icon in CM. Link a hall without departures to an adjacent hall with a flight. Repeat with an intermediate stop and a queue in both directions. Then connect the Sky tram to a subway at a shared main hall. Close the second line while the first train is moving and check the alternate route. Match the CM passenger ticket before and after the ride and confirm the correct model crosses both doors. Other riders sample service loads. Test a full car and a closure. Save with both pickup levels occupied, a rental shuttle en route and a multi-day stay next to a checkout. Verify the same lane, shuttle load, lot and bay after each of two reloads. Check vehicles against parking and pickups. Select a parked stay on each of two floors and verify native cars clear the walking path at checkout. Compare daily estimates with settlement, then check stay assignments after two reloads. Verify that the CM panel keeps the ticket after a flight change and the entrance after a transfer and reload. Recheck underground and elevated routes after editing stops. |
| M18 | Compare the Contracts estimate with the daily payment. Stop paint work until assembly fills, reopen it and watch the cranes resume. Check the delivery hall during a reserved test and again after return. Verify all eight specialist programs alongside public flights. Remove and restore a required facility and check single payment. For cargo, match an intake label to the departure board after settlement. Save before daily close and verify the register after reload. Match a printed parcel number to its two-sided scanner and register entry. Check that sent parcels clear the belts. |
| M19 | Select Watch doors at each of the four station types. Check the view of the sill and listen for the nearest door. Move along the platform and return using Backspace. Walk platforms A and B. Listen for rolling trains and door cues, check silence during the lift ride and confirm street ambience returns after leaving underground mode. Check gate calls, languages, staff, sound isolation and changing displays during live operations and at night. |

Use a new city or a copy of a populated city. Keep the original untouched. Releases before 0.6.70 cannot read layout v31. Record the build, active mods, layout, steps and game log with each failure.

| Check before public beta | Required live result |
| --- | --- |
| Regular installation and persistence · M08, M13, M14 | Start the regular package, build a connected airport, save after placement, exit and reload. Check the layout, shop totals, queues and ticket assignments. Repeat after an edit. |
| Real passengers and staff · M01–M05, M09, M17 | In a populated city, follow a CM resident from sidewalk or curb through check-in, screening and gate to takeoff. Check employee access, transit and a missed connection. Record native counts separately from simulated traffic. |
| Flights and bags · M06–M07, M12, M16, M18 | Observe two aircraft sharing a runway through arrival, unloading, boarding and departure. Match bags to the right aircraft. Block the return cart on a service road and check that its bags wait until delivery. Verify the stand and status on both sides of the assigned belt. Dispatch a specialist service alongside public flights. |
| Retail and budget · M10 | Trace one purchase on each concourse level and one in a terminal. Open **District office → Daily statement**. Compare each floor’s fees with the monthly retail increase, then compare all districts combined with the net airport entry in the city budget. Check both accounting modes. Reload to rule out duplicate credits. |
| Walkthrough and performance · M04, M11, M13, M15, M19 | Ride both ways, check the sky tunnel, lighting, sound isolation, rotating previews and vegetation. Compare frame times and memory at the same busy gates with the pack alone and with other mods. |

Keep the public showcase limited to images, guides and reports. This checklist records a recommendation, without distributing a beta build.

## Work after 0.6.57

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M09 | Show only tracked transit riders and matching ticker messages in CM only mode | Three lines, both directions and live demand switches in the offline replay. 75,118 frames across four services, full suite and 18 references passed. [Sky tram](Screenshots/M09-Boarding-CM.jpg) and [subway](Screenshots/M17-Arrival-CM.jpg). | Native rigs require M14. Shuttle and Rail interchange have only sample riders and run empty in CM only. |
| M08 | Retain passengers on moving trams and subways when a station closes | 96 offline closure replays across both directions and four frame rates. Boarded passengers retained the ticket, receipt and cabin position on the way to [an alternate arrival](Screenshots/M08-Diversion.jpg). All 1,024 transfer tickets arrived in the stress test. Full suite and 18 references passed. | Requires another open main hall on the same service. A suspended line retries from the last confirmed hall. Live observations remain under M14. |
| M17 | Follow ticketed Sky tram passengers down the station stairs | 64 passengers crossed 48 steps each in both directions at four frame rates. The train deadline held, all 1,024 transfers completed, and the full suite and 18 reference checks passed. [Exit photo](Screenshots/M17-Descent.jpg). | The street walk to the hall uses an estimate. Confirm the native models in M14. |

## Work after 0.6.58

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M07 | Match the baggage cart racks to departure tags and arriving luggage | 239,200 frames over four rates, both trailer sizes, full suite and 18 references passed. [24 outgoing](Screenshots/M07-Outbound.jpg), [empty at the hold](Screenshots/M07-Hold.jpg), [8 returning](Screenshots/M07-Reclaim.jpg). | Up to ten cases per trailer represent the full tag count. Live handling and native traffic still need M14. |
| M08 | Follow arriving tags from the aircraft hold to the correct reclaim belt | 5,854 frames at four rates, two gates, a blocked service road, cancelled assignments and 20,000 idle checks. Full offline suite and 18 references passed. [Empty](Screenshots/M08-Waiting.jpg) · [First six](Screenshots/M08-FirstSix.jpg) · [Delivered](Screenshots/M08-Delivered.jpg) | Applies to outstanding customs and reclaim tickets. Completed trips use replay and daily settlement stays unchanged. M14 live confirmation pending. |
| M19 | Show stand and delivery status on both sides of each reclaim sign | Checked 132 sign faces in 34 terminals, two simultaneous stands and 50,000 steady board updates without allocation. Full offline suite and 18 references passed. [On the way](Screenshots/M19-Transit.jpg) · [Arriving](Screenshots/M19-Delivery.jpg) · [Upper belt](Screenshots/M19-Upper.jpg) | Displays sampled outstanding tags by stand. It does not infer an inbound flight number. Font and lighting checks in CM remain under M14. |
| M13 | Audit staged milestone photos and test both belts at full display capacity | 13 stands, 26 checked bags, reverse delivery and 728 board comparisons. The [Sydney peak view](Screenshots/M13-Peak.jpg) records the exposed sign obstruction. Verified staged tracking and pictures against the three preceding commits. | The hanging artwork needs clearance above upper reclaim signs under M15. Live crowd load and frame times remain open under M14. |
| M15 | Clear the hanging artwork above international reclaim signs and allow for ceiling fixtures | 729 folded birds across 27 halls. Minimum vertical gaps of 0.70 m above signs and 0.96 m below the modeled roof. Full offline suite and 18 references passed. [Sydney](Screenshots/M15-Peak.jpg) · [Washington Dulles](Screenshots/M15-Dulles.jpg) | Fixes the M13 sign obstruction. Measured wing vertices against the modeled roof and sign heights. Player camera and lighting remain under M14. |
| M13 | Package Airport Pack 0.6.59 with baggage delivery and reclaim displays | The private build and [offline results](Review/Offline-0.6.59.txt) cover 27 historical save writers, 36 timed runs and 13 previews. [Return cart close-up](Screenshots/M13-Return.jpg). | Live validation in a populated city remains open under M14. |

## Work after 0.6.59

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Find a Sky tram or Subway passenger at the doors | 75,118 sampled frames in both demand modes, three lines with the same fixture ticket in both directions, 96 closures and 1,024 transfer arrivals. Full offline suite and 18 assembly checks passed. [Boarding](Screenshots/M17-FindTram.jpg) · [Leaving](Screenshots/M17-FindSubway.jpg) | Development change after 0.6.59. Camera moves once. Native appearance and UI framing require M14. |
| M17 | Walk ticketed Sky tram riders up the station stairs to reserved doors | 96 tickets climbed all 48 steps in both directions at four frame rates. Missed calls and reduced capacity preserved the queue. All 1,024 transfers arrived by 577.8 simulated seconds. Four paired offline runs took a median 256.6 ms versus 235.3 ms for 0.6.58. Full suite, packed tram geometry and 18 references passed. [Stairs](Screenshots/M17-Climb.jpg) · [Waiting](Screenshots/M17-Queue.jpg) | Eight approach positions per station. Overflow waits off camera and the external walk is estimated. Camera framing, live frame time and CM models need M14. |
| M09 | Keep curb tickets with the right seats and space groups at the entrance | All six seat orders and a mid-walk reload passed. Across 32 group walks at four frame rates the minimum measured separation before the fork was 0.765 m. Full suite and 18 references passed. [Seats](Screenshots/M09-Curb.jpg) · [Turn](Screenshots/M09-Turn.jpg) | CM controls native arrivals. Verify seat changes in a populated city under M14. Older saves partway along the first curb segment may shift by one seat width. |
| M13 | Package Airport Pack 0.6.60 with curb and transit improvements | The private build and [offline results](Review/Offline-0.6.60.txt) cover 28 historical writers, 12 layout formats, 36 workload runs, 18 transfer runs and 20 verified previews. An active transfer now frees its check-in position immediately. [Boarding call](Screenshots/M13-Call.jpg). | M14 still requires CM, a populated save and live performance measurements. |

## Work after 0.6.60

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M13 | Reuse cabin positions between station calls | The full simulation suite and 18 assembly checks passed. All 16 slots matched across 34,186 frames. [Nine paired runs](Review/M13-Cabin.md) took a median 214.1 ms versus 250.8 ms in 0.6.60. All 1,024 transfers arrived on time. [Cabin](Screenshots/M13-Cruise.jpg) · [Alighting](Screenshots/M13-Alight.jpg) | Development change after 0.6.60. M14 still needs live frame times and a populated save. |
| M04 | Ride both elevated tram station lifts and walk the stairs | 640 trips across 967,424 frames at four rotations and four frame rates. Tested both platforms, door clearance, edge guards, paused clocks and cancellation. Full suite and 18 references passed. [Lift](Screenshots/M04-Lift.jpg) · [Platform](Screenshots/M04-Platform.jpg) | Development after 0.6.60. M14 still needs live camera, input and rider checks. |
| M17 | Follow a selected CM passenger through the visible transfer leg | 64 trips, 550,352 visible positions. Both directions, mixed and CM only modes, 15/30/60/144 Hz and a separate three-line interchange replay passed. Full suite and 18 references passed. [Door](Screenshots/M17-TicketDoor.jpg) · [Exit](Screenshots/M17-TicketStairs.jpg) | Development after 0.6.60. Follow ends between lines. Live camera smoothness, control placement and CM character appearance still need M14. |
| M13 | Verify Airport Pack 0.6.61 with passenger tracking and elevated station walks |  and [offline report](Review/Offline-0.6.61.txt) cover 29 previous writers, 12 layout formats and 27 photos. Median transfer time fell from 247 to 210.3 ms. Aggregate time went from 15.5 to 15.8 ms and district time from 119.9 to 120.9 ms. [Destination platform](Screenshots/M13-Transfer.jpg) | M14 requires approval to run CM for live checks. The measurements cover offline simulations only. |

## Work after 0.6.61

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M04 | Share both Sky tram station lifts with step-free ticket holders | 128 trips at four frame rates in both directions, cancellation and queue recovery, 640 player rides and 1,024 arrivals across 16 lines. [Upper landing](Screenshots/M04-Accessible.jpg) · [Street exit](Screenshots/M04-Arrival.jpg) | Development after 0.6.61. M14 still needs a live ride alongside CM residents. |
| M17 | Follow subway passengers between lift lobbies and reserved train doors | 128 journeys and 626,564 platform positions in both directions at four frame rates. Removed tunnel trim floating over the walking lane. Checked spacing, seat and lift clearance, camera coordinates, 96 disruption replays and both 1,024-transfer runs. [Platform entry](Screenshots/M17-SubwayIn.jpg) · [Train exit](Screenshots/M17-SubwayOut.jpg) | Development after 0.6.61. Subway walks stop at the lobby. M14 still needs live cutaway and camera checks. |
| M19 | Announce the flight and gate and highlight the active departure | 384 spoken combinations across 24 airlines and four language settings. Matched 42 embedded speech fragments and checked 32 board pages. Standard calls took at most 7.25 s. [Gate change](Screenshots/M19-Gate.jpg) · [Boarding](Screenshots/M19-Boarding.jpg) | Development after 0.6.61. Verify intelligibility, overlap and throughput during live multilingual operations under M14. |
| M13 | Package the station lifts, subway walks and flight announcements together | [Offline report](Review/Offline-0.6.62.txt) · [French boarding call](Screenshots/M13-Departure.jpg). Checked 30 previous save writers and 384 announcements using both source audio and embedded audio. | M14 remains open for live acceptance in a populated city. |

## Work after 0.6.62

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M14 | Rehearse opening day and two reloads across 16 pairs of main terminals | Both entrances still reached all 64 underground shops on regular and step-free paths. Across the 32 halls and their concourses, 160 late purchases posted once on day two. [Results](Review/Opening-Reload.md) · [Indianapolis](Screenshots/M14-Indianapolis.jpg) · [Sydney](Screenshots/M14-Sydney.jpg) | Offline component test only. A populated CM save, native payments and live performance remain unverified. |
| M17 | Open the subway lift doors for ticketed passengers | 128 trips, 256 threshold crossings and 638,932 platform positions across both directions at 15, 30, 60 and 144 Hz. Checked panel clearance, waiting marks and ticket continuity. [Entering the station](Screenshots/M17-LiftEntry.jpg) · [Leaving the platform](Screenshots/M17-LiftExit.jpg) | Development after 0.6.62. The platform view stops inside the cabin. Vertical subway travel is an estimate. M14 still needs a live cutaway check. |
| M09 | Keep the registered CM model for each ticketed rider | Eight test tickets including a late child model at 15, 30, 60 and 144 Hz. Verified 46,712 poses and 64 boarding or exit transitions, camera hide and restore, and cleanup. [Boarding](Screenshots/M09-YoungBoard.jpg) · [Exit](Screenshots/M09-YoungExit.jpg) | Development after 0.6.62. Scene and model doubles. M14 still needs live CM mesh and animation checks. |
| M13 | Check the subway lift doors and tracked riders together | [Offline results](Review/Offline-0.6.63.txt) · [Platform view](Screenshots/M13-BoardingLine.jpg). 31 historical save writers, 12 formats, 54 timed runs and 39 offline images. | M14 remains open. No populated city, installation or Workshop upload. |

## Work after 0.6.63

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M18 | Match belt labels and scanner displays to pending parcels | FedEx, UPS, DHL and Amazon Air. 5,837 distinct pending IDs across the four carrier runs and 669,824 belt positions at 15, 30, 60 and 144 Hz. [Waiting for sort](Screenshots/M18-SortScan.jpg) · [Ready for ramp](Screenshots/M18-RampScan.jpg) | Development after 0.6.63. The belts cycle through the district queue. Daily settlement still controls dispatch. Verify label visibility in CM. |
| M13 | Replay every save writer from 0.6.30 through 0.6.63 | [34 release results](Review/Freight-Reload.md) across 13 layouts. Two reloads per release, ten damaged file checks each and 1,577 queued parcels in each of seven freight runs. [DHL after reload](Screenshots/M13-FreightReload.jpg) | Offline save fixtures only. M14 still needs a populated city. |
| M15 | Protect terminal routes during individual edits | 64 staffed stations across 32 terminals, both sides of security, a rotated tenant, legacy repairs and undo. [Clear](Screenshots/M15-DeskClear.jpg) · [Blocked](Screenshots/M15-Protected.jpg) | Development after 0.6.63. M14 live checks pending. |
| M11 | Keep tenant entrances open during lease changes and undo | Tested 1,760 bay pairs across all 32 hubs, blocked openings, swaps, protected ledgers, nearby security and undo. [Coffee](Screenshots/M11-OpenCoffee.jpg) · [Retail](Screenshots/M11-OpenRetail.jpg) | Development after 0.6.63. M14 live checks pending. |
| M03 | Finish passenger approaches without backtracking | 2,420 final steps across 32 hubs. Removed 1,032 reversals and 96 duplicate endpoints. Checked exact kiosk clearance and facing at a rotated shop. [Approach](Screenshots/M03-ShopApproach.jpg) · [Turn](Screenshots/M03-ShopTurn.jpg) | Offline replay with a stand-in actor. M14 live checks pending. |
| M10 | Walk from the terminal shop entrance to the checkout | 320 visits at 64 vendors, 4,672 storefront probes, counter-only payment and one receipt per visit. Gallery stair, lift and dining returns in the offline suite. [Starbucks](Screenshots/M10-CoffeeCounter.jpg) · [Coach](Screenshots/M10-RetailCounter.jpg) | Development after 0.6.63. M14 live checks pending. |
| M13 | Verify Airport Pack 0.6.64 with checkout and freight saves | [Offline results](Review/Offline-0.6.64.txt) · [After the second checkout reload](Screenshots/M13-CounterReload.jpg). 34 writers, 13 layouts, 640 checkout reloads, 72 timed runs and 51 distinct previews. | The transfer benchmark ran slower in both batches. M14 still needs live timing, city and installation checks. |

## Work after 0.6.64

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Tram and subway passenger models keep their car-local position and heading until either changes. | [Cabin](Screenshots/M17-Onboard.jpg). The replay at 15, 30, 60 and 144 Hz verified 46,712 poses and 64 doorway transitions. Transform writes fell from 93,456 to 21,998. Tests include delayed models, hiding and reusing slots for new tickets. | Development after 0.6.64. M14 still needs live boarding and frame times. |
| M17 | Passengers turn toward the doors after stepping inside. Each lane has a slightly different turn time. | [Turn inside the car](Screenshots/M17-Turn.jpg). Verified 392 entries and 320 exits in 75,118 frames across four services. The new turn costs 2,663 extra rotation writes in the separate rider replay, retaining a 74% reduction overall. | Development after 0.6.64. Confirm animation with live CM models under M14. |
| M13 | Limit the regular and capture builds to required CM references. Replay the 0.6.64 writer alongside earlier releases. | [Restored parcel](Screenshots/M13-Writer64.jpg). Zero warnings and errors in both builds, all 18 regular references matched CM. Two reloads per writer across 35 releases and 13 formats. All eight freight writers kept 1,577 pending parcel IDs. | Development after 0.6.64. Live save, mod compatibility and performance checks remain under M14. |
| M07 | Follow the ticketed suitcase from the main hall to the scale or a staffed belt. Hold the next bag when the scale is occupied. | [Approach](Screenshots/M07-Wheels.jpg) and [weighing](Screenshots/M07-Scale.jpg). Checked 544 drops, 203,456 conveyor samples in 34 halls and 256 staffed service walks with mid-service restores. Replayed the 0.6.64 save twice. | Development after 0.6.64. Weights are illustrative. Check grip, turns and clearance on CM models under M14. |
| M19 | Carry checked luggage into underground shops and tie wheel noise to the nearest moving case in the active room. | [Lower concourse](Screenshots/M19-UndergroundCase.jpg). Eight journeys, 3,776 moving deck samples, 1,428 vertical and 864 stationary counter samples. Verified floor, hall and district isolation. | Development after 0.6.64. M14 still needs live listening and model clearance. |
| M03 | Walk up to underground counters, lower the wheels onto the shop floor and turn away smoothly after ordering. | [Coffee shop](Screenshots/M03-CounterTurn.jpg). All 67 storefronts on two decks in four orientations, 536 single orders and 104,520 paired clearance samples. M19 now covers 3,912 moving samples on the longer approach. | Development after 0.6.64. M14 still needs CM model clearance and foot placement. |
| M04 | Separate background visitors at the counter, keep the center aisle clear for ticket holders and vary walking pace by visitor. | [Three positions](Screenshots/M04-CounterAisles.jpg). Checked 129,712 side aisle samples across 536 shop layouts and 16 landing routes on both floors. Replayed 0.6.64 saves twice. | Development after 0.6.64. Background visitors generate no sales. M14 still needs live crowd checks in shared corridors. |
| M13 | Verify Airport Pack 0.6.65 with the packed storefronts, rolling luggage, checkout lanes and transit updates. | [Counter spacing](Screenshots/M13-Counter65.jpg) and [offline results](Review/Offline-0.6.65.txt). All five files verified. The packed DLL matched 1,685,684 triangles and the suitcase sound. Replayed 35 save writers, 13 formats and 72 timing runs. Checked 60 preview hashes. | Private test package. Live performance, animation, in-game audio and save validation remain under M14. |

## Work after 0.6.65

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M08 | Show where boarding closed on the passenger ticket and keep the traveler and bag together for the next service. | [Security](Screenshots/M08-Checkpoint.jpg). Tested 544 journeys in 34 halls through two reloads, boarding and seat recovery. Checked parallel flights and full cabins. All 36 past writers passed offline replay. | Development after 0.6.65. Live CM boarding and passenger panel checks remain under M14. |
| M03 | Locate a traveler in a sky tunnel, on a jet bridge or at an underground shop. Use the connected landing during terminal lift or escalator rides. | [Lower concourse](Screenshots/M03-FindShop.jpg). Checked 341 passage and lift positions, 536 store approaches over both floors, and terminal escalator transfers on 16 paired layouts. | Development after 0.6.65. Confirm camera framing and live passenger visibility in CM under M14. |
| M17 | Show doorway counts by stop on the tram and subway line controls and ticker panel. Separate tracked CM tickets from sample passengers. | [Boarding](Screenshots/M17-BoardCounts.jpg) and [exiting](Screenshots/M17-DoorCounts.jpg). Eight travelers crossed in both directions at four refresh rates. A canceled rider reduced the expected exits to seven. Paused frames and hidden samples added no counts. | Development after 0.6.65. Counts describe door animations, independent of network demand. M14 still needs observation of live CM riders. |
| M14 | Add an optional 30-second performance test to Overview. Report whole-game frame times and separate memory readings in the panel and local log. | [Sydney reclaim](Screenshots/M14-FrameTrial.jpg). Synthetic checks at five rates covered frame percentiles, long frames, interrupted samples and bounded storage. No game measurements taken. | Development after 0.6.65. Live M14 verification remains open, including paired runs with and without other mods. |
| M13 | Package 0.6.66 with the boarding notice, floor-aware locator, tram counts and local performance panel. | [Tram boarding](Screenshots/M13-Doors66.jpg) and [offline results](Review/Offline-0.6.66.txt). Verified five archive files, 1,685,684 triangles, 1,800 synthetic frames, 36 historical writers, 72 timing runs and 66 preview hashes. | Private and unlinked. M14 still needs populated-city and regular installation tests. |

## Work after 0.6.66

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M19 | Nearby kitchens and cleaning machines play on the listener's floor. Changing levels cuts off the previous floor's work sounds. | [Kitchen and cleaning sounds](Screenshots/M19-Kitchen.jpg). 24 combinations of source and listener heights on 5.44 m and 6 m floor spacings, with distance and nearest-source checks. | Development after 0.6.66. Live verification pending under M14. |
| M08 | Closed flight lists show only CM residents with seats on that aircraft. People who missed it remain in the district list with their tickets and bags. | [Boarding closes during check-in](Screenshots/M08-Desk.jpg). 544 journeys across 34 hall layouts and four simulation rates, with cutoffs at the entrance, check-in and security. Includes a full cabin, repeated reloads and a second missed call after a curb delay. | Development after 0.6.66. Live verification pending under M14. |
| M13 | Save tests now cover the 0.6.66 writer. Each version exports its own cargo scene for review. | [Reloading a 0.6.66 airport](Screenshots/M13-Writer66.jpg). 37 writers and 13 layouts passed. Ticket 8 retained its security wait, missed flight and checked bag across two reloads while ticket 7 kept its seat. The cargo register retained 1,577 pending parcel IDs. | Development after 0.6.66. Live verification pending under M14. |
| M17 | Ready passengers board in queue order at their assigned doors. A longer walk to another door no longer holds the whole platform. A late passenger keeps the reserved spot for the next train. | [Independent tram and subway doors](Screenshots/M17-Ready.jpg). 16 split departures in both directions at 15, 30, 60 and 144 Hz. Two 1,024-passenger runs covered 16 lines with and without station lifts. | Development after 0.6.66. Live verification pending under M14. |
| M13 | Package Airport Pack 0.6.67 for offline testing. | [Kitchen close-up](Screenshots/M13-Kitchen67.jpg) · [Offline results](Review/Offline-0.6.67.txt). Five archive files, 1,685,684 matching triangles, floor isolation and 1,800 synthetic frames. | Private, unlinked test package. Regular installation, live passenger behavior, audio and frame times remain under M14. |

## Work after 0.6.67

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M16 | All 54 Aircraft designs get an individual registration. Select a parked plane to cycle seven finishes and set an unused number from 0001 to 9999. Special flights retain their original markings. | [Placed aircraft liveries](Screenshots/M16-Paint.jpg). Checked all 54 models, duplicate placement, number conflicts, allocation during a simulated circuit and a save round trip. | Development after 0.6.67. Live verification pending under M14. |
| M17 | The Rail interchange and Airport shuttle line 160 m run independently of runway jobs. Open Tram ticker and riders for automatic platform calls, presets, custom text and Find rider. Standalone riders are samples and stay hidden in CM-only mode. | [Standalone shuttle signs and riders](Screenshots/M17-Shuttle.jpg). Checked signs at both ends at four frame rates. The four transit models passed 75,118 sampled frames, 392 entries and 320 exits. | Development after 0.6.67. Live verification pending under M14. |
| M13 | The archive check now matches registration anchors to aircraft and checks sliding door ranges, cab font cells and sign messages directly in the DLL. | [Fleet resource verification](Screenshots/M13-FleetAssets.jpg). Verified the private 0.6.67 archive and the development assembly. Each passed 54 registrations, 16 sliding panels, 94 printable characters and two compiled messages. Motion runs in separate offline simulations. | Development after 0.6.67. Live verification pending under M14. |
| M08 | Passengers on cart-served flights wait for bag delivery before leaving reclaim or rechecking. Save format v30 preserves unfinished loads. Use a test city or copy because earlier builds cannot open v30 cities. | [Reclaim after a service interruption](Screenshots/M08-Retry.jpg). Blocked service road across midnight, independent stands, cancellation, transfers, partial loads and reload. All 38 earlier writers across 13 layouts upgraded and saved twice. | Development after 0.6.67. Live verification pending under M14. |
| M13 | Airport Pack 0.6.68 private archive. Use a copy of your city for layout format 30. | [IND Express at the platform](Screenshots/M13-Shuttle68.jpg). Package, 38 save writers, 13 layouts, 32 terminal simulations, fleet resources and 76 photo hashes. | Live verification and release decision remain under M14. |

## Work after 0.6.68

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M19 | Two flights can share a belt even when one baggage cart is held. The sign and ticket inspector follow the active stand when a cart is canceled or reassigned. | [Shared carousels at Indianapolis](Screenshots/M19-Shared.jpg). [Upper carousel](Screenshots/M19-Upstairs.jpg). A380 and A320 with 705 arrivals, 16 simultaneous stands, three halls, both floors and 50,000 idle refreshes with no roster allocations. | Included in 0.6.69. Live verification pending under M14. |
| M17 | Select Airport shuttle line 160 m or Rail interchange, then Tram ticker and riders > Watch doors. The camera targets the current or next boarding point. Platform A and B report sample entries and exits separately from CM journeys. | [Watch shuttle doors](Screenshots/M17-Alight.jpg). [Boarding](Screenshots/M17-Enter.jpg). The replay checked 32 complete calls, 32 camera targets, four frame rates, paused frames, service closure and CM-only mode. | Included in 0.6.69. Live verification pending under M14. |
| M08 | A passenger waiting at the door now keeps the reservation if a detour works. If the last onward connection closes, the passenger waits at the original hall and retries with the same ticket when service returns. | [Board after service returns](Screenshots/M08-Rebook.jpg). The offline replay closed both connecting routes at the door, restored service after the train left, then changed the itinerary again during the ride. Both directions reached the flight with one ticket and one purchase. | Included in 0.6.69. Live verification pending under M14. |
| M17 | Open Tram ticker and choose Watch doors to frame a linked Sky tram or subway doorway. The camera favors a tracked passenger and shows their ticket. Selecting a subway from the surface list switches to the rail view. | [Watch doors on linked lines](Screenshots/M17-Watch.jpg). Across 96 offline closure replays the door target followed the scheduled stop, skipped closed platforms and distinguished through riders from people stepping off. Camera framing still needs a live check. | Included in 0.6.69. Live verification pending under M14. |
| M13 | Private test package 0.6.69 with shared reclaim displays, transfer recovery and door cameras. | [Boarding the shuttle](Screenshots/M13-Platform69.jpg). Checked five archive files and 39 historical writers across 14 layouts. | Layout format 30 is unchanged. Live acceptance remains under M14. |

## Work after 0.6.69

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M09 | CM passengers keep their original entrance after transfers and reloads. A ticket stays selected when it moves off a flight list. An expired ticket prompts a new selection. | [Perth check-in after two reloads](Screenshots/M09-Origin.jpg). Nine tickets entered from two halls in both Sky tram and subway replays. Checked rebooking, removed and replaced terminals, invalid origins and reused CM agent slots. | Use a separate save. Layout 31 requires 0.6.70 or later. Earlier saves cannot recover missing entry history. Live checks remain under M14. |

## Work after 0.6.70

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M05 | When a ticket expires, the passenger panel keeps its number and clears the flight, bag and purchase details. Choose a queue, Previous or Next to inspect another ticket. Arrivals show inbound service and the transfer itinerary includes reclaim. | [Keep the selected receipt at day change](Screenshots/M05-Receipt.jpg). Tracked P000020 from belt 01 to exit, expiry, an empty day and service restart. Verified 5,000 idle frames and explicit reselection. | Included in 0.6.71. Live verification pending under M14. |
| M14 | The frame test flags camera and setup changes during a recording. The local log includes the starting view and build. | [Compare the same scene](Screenshots/M14-View.jpg). Synthetic 15, 30, 60, 144 and 240 Hz streams passed. Checks cover drift, angle wrap, temporary changes, missing cameras, projection changes, focus loss and restarts. | Included in 0.6.71. Live verification pending under M14. |
| M17 | Airport shuttle and Rail interchange can now carry tracked passengers between nearby main halls. Find rider follows the ticket, and the panel counts CM and sample crossings separately. | [Board the local airport shuttle](Screenshots/M17-HallRide.jpg). Replayed 80 tickets on two services, both directions and four frame rates. A separate passenger kept one ticket through a shuttle trip, a subway closure and a successful transfer after reopening. | Included in 0.6.71. Live verification pending under M14. |
| M08 | When a hall closes during a local shuttle or Rail interchange trip, an onboard passenger can finish at the open destination, use a replacement hall or return to the origin. | [Return to an open shuttle platform](Screenshots/M08-LocalReturn.jpg). Reproduced the moving passenger reset, then passed 64 closure replays in both directions at four frame rates. Verified the cabin slot, receipt, exit and assigned service. | Included in 0.6.71. Live verification pending under M14. |
| M13 | The 0.6.71 private package includes local ticket transfers, closure recovery, receipt rollover and frame context. Use a copy of your city. Layout format 31 is unchanged from 0.6.70. | [Indianapolis shuttle in 0.6.71](Screenshots/M13-Shuttle71.jpg). Verified 41 prior writers, 15 historical layouts, the five archive files, 1,685,684 triangles and 384 embedded announcement calls. | Included in 0.6.71. Live verification pending under M14. |

## Work after 0.6.71

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M11 | Enter the Rail interchange through three sliding entrances. Walk up either ramp or take the short stairs behind the benches. Rail beds stay off limits in walking mode. | [Rail interchange from the lobby](Screenshots/M11-Rail.jpg). 48 doorway and 1,616 aisle probes on the exported mesh. Walking tests covered both directions on four ramps and four stair flights, the curb, closed doors and track edges. | Included in 0.6.72. Live verification pending under M14. |
| M17 | Find rider follows a ticket through the Rail interchange entrance, along the ramp, into the car and back to the curb at the receiving end. Both the signs and the shuttle panel use platform numbers. | [Follow a rail passenger](Screenshots/M17-RailWalk.jpg). [Boarding](Screenshots/M17-RailBoard.jpg) and [leaving](Screenshots/M17-RailExit.jpg). Tested 40 rail tickets in resident-only mode and 40 more in mixed mode, both directions at 15, 30, 60 and 144 FPS. Probed 16 routes against the exported floor. Travel between a separate hall and the curb still uses a time estimate. | Included in 0.6.72. Live verification pending under M14. |
| M11 | Select Walk platform A or Walk platform B on the 160 m airport shuttle. A ground crossing joins the two covered stairways at each end. Handrails and glass flank each flight. | [Walk both ends of the airport shuttle](Screenshots/M11-ShuttleStairs.jpg). 1,668 probes across 192 steps, landings and platform aisles. Minimum measured overhead clearance was 2.96 m. Tested both directions at four rotations. The station footprint remains 160 × 13 m. | Included in 0.6.72. Live verification pending under M14. |
| M17 | Ticketed riders take the covered stairs to their reserved doors. Find rider follows the passenger on both decks and through the train doors. Departing riders use a separate lane to get back to the street. | [Follow a passenger up the shuttle stairs](Screenshots/M17-ShuttleUp.jpg). [Down to street level](Screenshots/M17-ShuttleDown.jpg). Probed 32 paths on the exported mesh. Replayed 80 elevated shuttle tickets across two demand modes, four frame rates and both directions. The walk between separate buildings is timed. | Included in 0.6.72. Live verification pending under M14. |
| M13 | The 0.6.72 test package adds walking access and tracked boarding at the Rail interchange and elevated Airport shuttle. | [Rail interchange in 0.6.72](Screenshots/M13-Interchange72.jpg). Replayed 42 historical writers across 15 layouts. Compared the packaged files, ticket positions and platform geometry. The public showcase contains images and documentation only. | Included in 0.6.72. Live verification pending under M14. |

## Work after 0.6.72

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M03 | Rail interchange and Airport shuttle travel times now include the walk from the terminal entrance to the station curb. The train reservation accounts for the correct staircase and exit. The platform walk counts once. | [From the terminal door to the station](Screenshots/M03-RailEntrance.jpg). Measured 24 door routes in both directions, a full waiting row and a missed departure. The outdoor gap still uses a straight-line time estimate. | Included in 0.6.73. Live verification pending under M14. |
| M09 | Arriving riders now walk the last stretch from the terminal curb through the doors. They yield to people already turning in from the benches and keep their original ticket. The inspector explains a blocked curb. | [Joining the terminal entrance queue](Screenshots/M09-TransferCurb.jpg). All 34 halls passed 1,088 transfers with 544 local walkers in both processing orders at four frame rates. The smallest sampled gap outside the doors was 0.849 m. The full suite and release build passed. | Included in 0.6.73. Live verification pending under M14. |
| M13 | The private package pairs the revised station walking times with curb arrivals at all 34 halls. | [Rail entrance in 0.6.73](Screenshots/M13-Entrance73.jpg). Verified five archive entries, 43 historical save writers, 15 layout formats and 100 preview hashes. The offline district workload median rose from 134.3 to 138.6 ms. Live frame times remain unmeasured. | Included in 0.6.73. Live verification pending under M14. |

## Work after 0.6.73

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M07 | Passengers keep the same suitcase on platform walks, during boarding, on board and on exit. They lift it on stairs and leave it at bag drop. | [Luggage through the train doors](Screenshots/M07-TrainCase.jpg). 35,033 suitcase poses at 15, 30, 60 and 144 Hz. The test checked 2,726,322 mesh vertices at the moving doors, stair clearance, rail entrances and slot reuse. | Included in 0.6.74. Live verification pending under M14. |
| M19 | Hear the nearest rolling suitcase at rail, shuttle, elevated tram and subway stations. Wheel sounds stop while passengers wait, carry luggage on stairs or leave the platform. | [Wheel sounds on the platform](Screenshots/M19-PlatformCase.jpg). 32 station walks at four refresh rates. Audio logic accepted 5,856 moving samples and suppressed 2,930 stair samples. Listening in CM is still pending. | Included in 0.6.74. Live verification pending under M14. |
| M13 | Package Airport Pack 0.6.74 with station luggage and platform wheel audio. | [Leaving the train](Screenshots/M13-Exit74.jpg). Compared 1,685,684 triangles, 44 save writers, 15 layouts and 103 distinct preview hashes. | Private build. Live validation pending under M14. |

## Work after 0.6.74

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M14 | Compare two saved frame tests locally. Reject drifting or mismatched views before comparing frame times and memory growth. | [Belt 02 reference](Screenshots/M14-Compare.jpg). Matched synthetic records including mixed numeric formats and unavailable memory. Rejected 14 changed or incomplete pairs. | Offline tooling only. Populated-city captures, reloads and live acceptance remain open. |
| M03 | Walk from a terminal to the Airport shuttle or Rail interchange and from the destination station to the receiving curb. The ticket, suitcase, wheel sound and camera follow the measured route. | [Rail forecourt](Screenshots/M03-Forecourt.jpg). 136 rotated hall approaches, 16 door-to-curb journeys, group spacing and 96 mesh probes at the bollards. | For routes without a clear path across airport property, travel time remains estimated. CM terrain, traffic and native buildings need live checks under M14. |
| M17 | Follow a passenger from a terminal door to either stair or lift at the elevated tram, then from the destination station to the next curb. Blocked approaches retain an estimated transfer time. | [Sky tram street access](Screenshots/M17-SkyStreet.jpg). 32 ticketed journeys at 15, 30, 60 and 144 Hz in both directions, with pauses, route refreshes, obstructions and 642 mesh probes. | Included in 0.6.75. Live verification pending under M14. |
| M09 | Passengers stop short of a busy terminal curb and leave room for people walking from the pickup seats. Rolling luggage falls silent while the queue waits. The same person remains visible on the handoff frame. | [Joining the terminal queue](Screenshots/M09-CurbLine.jpg). 1,088 queued transfers across 34 halls at four frame rates, with the register processed in both orders. All resumed after a six-second hold. | Included in 0.6.75. Live verification pending under M14. |
| M13 | The private 0.6.75 archive includes street walks, curb queues and luggage audio. Use a copy of your city for testing. | [After the lift](Screenshots/M13-Lift75.jpg). Release archive, offline simulations and migration from 45 earlier writers across 15 save layouts. | Included in 0.6.75. Live verification pending under M14. |

## Work after 0.6.75

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M11 | The Underground tram station has clear sliding entrances, recessed lift bays, illuminated directions, seating and tactile thresholds. The four lift doors line up with the platforms below. The footprint remains 34 × 18 metres. | [Subway entrance hall](Screenshots/M11-SubwayHall.jpg). 120 closed and open door checks, 948 floor and headroom probes, and six independent door sensors. Checked the new menu and gallery model. | Included in 0.6.76. Live verification pending under M14. |
| M04 | Passengers reserve a train door before leaving the terminal, walk to the subway, ride a lift on each end and reach the next terminal on the same ticket. | [Subway lift transfer](Screenshots/M04-SubwayLift.jpg). 96 transfers in both directions at 15, 30, 60 and 144 Hz. Checked spacing, pauses, cancellations, lift capacity, sliding doors and luggage audio by layer. | Included in 0.6.76. Live verification pending under M14. |
| M13 | Check the 0.6.76 subway station and transfer in the private archive | [Back at street level](Screenshots/M13-Subway76.jpg). Matched five packaged files, replayed all 46 earlier writers across 15 formats and verified 111 preview hashes. | Live acceptance and in-game frame times remain under M14. |

## Work after 0.6.76

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | In Underground view, choose Manage links and select a subway stop. Choose Walk street lobby, Walk platform A or Walk platform B. Use WASD and drag to look. Press E near a down arrow to descend or at STREET to go up. Backspace or right-click returns to the link controls. | [Watch boarding from the subway platform](Screenshots/M17-PlatformWalk.jpg). 32 player lift trips at 15, 30, 60 and 144 Hz. Checked 90,432 platform positions, occupied lift calls, cancellation, both sides of each door and 96 ticketed transfers sharing the lift with a player. | Included in 0.6.77. Live verification pending under M14. |
| M19 | Rolling sound follows the train during platform walks. Door cues play at the stop, with silence on pause or inside the lift. | [Hear the train approach](Screenshots/M19-TrainArrival.jpg). 24 arrivals and 24 departures on 48, 300 and 1,200 m routes in both directions at four update rates. Camera movement and route resets produced no false arrival cues. | Included in 0.6.77. Live verification pending under M14. |
| M13 | Check the 0.6.77 station walkthrough in the private archive | [Platform view](Screenshots/M13-Platform77.jpg). Matched five packaged files, 47 earlier releases across 15 layouts and 114 preview hashes. | Live checks pending under M14. |

## Work after 0.6.77

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M15 | Tracked passengers can stop at a chapel, nursing pod, pet relief area, play corner or first-class suite. Their ticket shows the visit, and they return to the same side of security. | [Inside the quiet chapel](Screenshots/M15-Chapel.jpg). [First-class suite](Screenshots/M15-Suite.jpg). 40 round trips across five rooms, four orientations and both sides of TSA. Checked 99,744 positions, competing tickets, room removal and reload at the aisle. No sale is recorded. | Included in 0.6.78. Live verification pending under M14. |
| M13 | Package the 0.6.78 amenity visits and keep visitors and rolling cases level with raised mats | [Play corner](Screenshots/M13-Play78.jpg). Checked the three floor heights during 40 trips and matched five packaged files, 48 earlier releases across 15 layouts and 117 preview hashes. | Live checks pending under M14. |

## Work after 0.6.78

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M15 | Place an observation deck facing the airfield in Arrange floor. Choose Walk inside, climb the steps and press E by either scope. Drag or use the arrows to aim. W and S change zoom from 2× to 10×. Click a scheduled aircraft for its registration, route and status. E returns to your standing position. | [Observation deck scopes](Screenshots/M15-Scopes.jpg). [4× view](Screenshots/M15-Spotting.jpg). Tested both lenses on each side of security in four rotations, 16 deck walks, 160 tread heights, glass stops and zoom limits at four update rates. Live flight selection and exterior visibility still need CM. | Included in 0.6.79. Live verification pending under M14. |
| M19 | Travelers can climb to either scope for ten seconds and return to their route on the same side of security. They carry checked luggage up and down the steps. | [Plane spotting](Screenshots/M19-DeckVisit.jpg). 64 round trips at four frame rates with 510,572 poses. Both lenses, all ten treads each way, bag sounds, reservation, reload and return without purchase passed. | Included in 0.6.79. Live verification pending under M14. |
| M08 | During a partial delivery, the carousel sign counts visible bags for that stand and tells travelers more are coming. Both faces keep the trim clear of the text. | [Reclaim delivery](Screenshots/M08-Handoff.jpg). Both floors and 13 stands passed 50,000 rotating updates and 50,000 steady updates with zero measured allocations after warmup. The count clears after delivery. | Included in 0.6.79. Live verification pending under M14. |
| M13 | Verify private package 0.6.79 and its five new images. | [Deck view](Screenshots/M13-Deck79.jpg). Compare the archived models with the offline fixture and replay releases 0.6.30 through 0.6.78. See the [report](Review/Offline-0.6.79.txt). | Live checks pending under M14. |

## Work after 0.6.79

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Cars in surface lots and underground garages now follow modeled parking stays, staff use and timed pickups. A continuing ticket keeps its bay when other guests check out. | [Parking turnover](Screenshots/M17-FullLot.jpg). [After four days](Screenshots/M17-DeparturesLot.jpg). All 665 vehicle positions across 16 designs, seven checkout cycles, a full roster reload, zone changes, closures, 1,269 pickups and 50,000 unchanged updates passed. Daily staff and curb assignments refresh at settlement. | Included in 0.6.80. Live verification pending under M14. |
| M10 | In District office → Parking & curb, use Lots to locate a facility and compare paid occupancy, staff spaces, active pickup lanes and daily estimates. Stays lists the lot and bay for each parked ticket. Garage use and connection controls now sit side by side. | [Garage accounts](Screenshots/M10-GardenGarage.jpg). The two-district test matched 31 bookings, a $372 settlement, a $434 rate preview and a $252 preview after closure. Staff spaces and pickup zones incurred no parking fees. | Included in 0.6.80. Live verification pending under M14. |
| M11 | In District office → Parking & curb → Stays, select a parked ticket to start on foot facing its car. Cars block occupied spaces and release them on checkout. | [Walk to a parked car](Screenshots/M11-Below.jpg). [Garden walk](Screenshots/M11-GardenWalk.jpg). All 665 modeled spaces on 42 floors passed the approach and collision checks. A separate occupancy change let the player step out. | Included in 0.6.80. Live verification pending under M14. |
| M13 | Package 0.6.80 and compare the garage model and parking assignments with the development replay. | [Garage view](Screenshots/M13-Parking80.jpg). Matched the embedded parking table, all 1,685,684 triangles and the 22-car Garden garage replay. | Live checks pending under M14. |

## Work after 0.6.80

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Watch doors now opens a walking view aimed at the selected sill on the Sky tram, subway, airport shuttle and Rail interchange. Walk with WASD and return with Backspace or right-click. | [Watch doors from the platform](Screenshots/M17-DoorEntry.jpg). [Passengers leaving](Screenshots/M17-DoorExit.jpg). Checked 40 door positions, 120 sight lines to the sill and 4,682 stationary targets. Replayed 96 linked closure scenarios and checked the local shuttle ticket view. | Included in 0.6.81. Live verification pending under M14. |
| M19 | The Sky tram, airport shuttle and Rail interchange now have positional train and door sounds on foot. On all four services the door sound comes from the nearest sill on your side of the train. | [Hear the train from the platform](Screenshots/M19-RailOpening.jpg). [Closing cue](Screenshots/M19-RailClosing.jpg). The 5,452 surface sound samples covered 24 arrivals and departures. Another 24 subway arrival and departure pairs passed. Live listening remains under M14. | Included in 0.6.81. Live verification pending under M14. |
| M13 | Verify platform walks and surface train sound in the private 0.6.81 package. | [Rail platform](Screenshots/M13-Rail81.jpg). The archive check compares the geometry and replays the door camera and sound controls. | Live checks pending under M14. |

## Work after 0.6.81

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M18 | Watch the assembly and paint cranes pause when work backs up. Check both faces of the floor signs for current stock and the count expected at daily close. | [Factory floor](Screenshots/M18-Assembly.jpg). [Paint resumes](Screenshots/M18-Finish.jpg). Verified 24,000 shifts, 12,450 crane samples, two-sided sign clearance and one payment after a 787 test flight. | Included in 0.6.82. Live verification pending under M14. |
| M10 | Open Accounts → Contracts to see expected daily income, eligible jobs and capacity warnings for all eight specialist programs. | [Contract income](Screenshots/M10-Handoff.jpg). Matched 1,716 forecasts to settlement, including four freight carriers and repeated facilities. Checked the delivery hall amount against the district forecast. | Included in 0.6.82. Live verification pending under M14. |
| M13 | Verify the 0.6.82 archive and daily contract estimates | [Test flight](Screenshots/M13-Flight82.jpg). 16 specialist districts across two reloads, $1,096 once and zero on repeat. Archive checks, 52 historical writers, 15 save formats and 137 preview hashes. | Live checks pending under M14. |

## Work after 0.6.82

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Passengers now reserve the train side that connects both walking routes. They can switch between a lift and stairs when one approach is blocked. | [Open platform access](Screenshots/M17-ClearLift.jpg). [Stairs at arrival](Screenshots/M17-ClearStairs.jpg) and [Subway lift](Screenshots/M17-OpenLobby.jpg). Tracked 32 Sky tram and 96 subway transfers with partial closures, plus four mixed queues. Passengers wait for a usable door. A missing outdoor section still uses estimated time when no side connects both walks. | Included in 0.6.83. Live verification pending under M14. |
| M03 | Follow the same ticket around short breaks in the ground between the terminal and station. A continuous barrier still closes the walk. | [Walking around a blocked patch](Screenshots/M03-Detour.jpg). 12 routes around pairs of obstacles, eight complete rail transfers at 15–144 Hz and rejection of closed approaches. Route building allows up to 512 additional terrain samples per walk. | Included in 0.6.83. Live verification pending under M14. |
| M13 | Verify the 0.6.83 archive, alternate entrances and street approaches | [Subway exit](Screenshots/M13-Exit83.jpg). Replayed 128 station transfers during partial closures and eight rail detours. Checked 53 historical writers, 15 save formats and 142 preview hashes. | Live checks pending under M14. |

## Work after 0.6.83

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M15 | Look for rotating shop and product displays on the glass divider next to security. Each side points to reachable tenants on that side of the checkpoint. | [Concourse advertising](Screenshots/M15-Coffee.jpg). [Gate side](Screenshots/M15-Watch.jpg). Checked 192 reachable leases across all 32 hubs, 64 brands, tenant replacements, blocked access and 50,000 cached page selections with no allocation. | Included in 0.6.84. Live verification pending under M14. |
| M11 | Watch the document reader, scanner and tray monitor change as passengers pass through each security lane. Closing a lane clears its displays. | [Checkpoint screens](Screenshots/M11-Scan.jpg). [Closed lane](Screenshots/M11-Closed.jpg). Checked all 408 monitors in 34 halls, 544 crossings at 15–144 Hz, six scanning stages and 33 shared pages. | Included in 0.6.84. Live verification pending under M14. |
| M13 | Verify the 0.6.84 archive and terminal display pages | [Document reader](Screenshots/M13-Reader84.jpg). Compared all pixels on 33 checkpoint pages and 64 tenant pages using a shared diagnostic font pattern. Checked 54 historical writers, 15 save formats and 147 preview hashes. | Live checks pending under M14. |

## Work after 0.6.84

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Keep pickup times, both curb levels, rental shuttle loads and staff parking across same-day reloads. New depots wait for an assignment. | [Arrivals after reload](Screenshots/M17-CurbReturn.jpg). Compared 155,844 site samples over two reloads in two districts. Checked closures, changed uses, a removed curb and a new depot. Missing or rejected dispatch files leave settlement alone. | Included in 0.6.85. Live verification pending under M14. |
| M10 | Restore each tracked car to its saved lot and bay after other drivers check out. Keep the parking estimate and bill unchanged. | [Same ticket, same parking bay](Screenshots/M10-Stay.jpg). Verified 4,012 ticket assignments on 16 designs across eight reloads. Tested two districts, a closure, a new use, removal, reordering, invalid bays and duplicate tickets. | Included in 0.6.85. Live verification pending under M14. |
| M13 | Verify the 0.6.85 archive against pickup and shuttle schedules, including exact entry and exit times. | [Upper roadway](Screenshots/M13-CurbExit.jpg). Loaded the compiled timetable reader and writer and sampled both lanes of four pickup uses and two rental depots every half minute. | Live vehicle appearance and city traffic remain under M14. |

## Work after 0.6.85

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M17 | Ticketed passengers keep their car and door through a reload on Sky tram, subway, local people mover and rail interchange services. | [Resume boarding after a save](Screenshots/M17-Resume.jpg). 160 reloads at five moments, both directions, 10 and 30 Hz. Verified ticket, pose, entrance, receiving flight field, crossing counts and fallback with a closed destination or missing or truncated records. | Included in 0.6.86. Live verification pending under M14. |
| M13 | Check the 0.6.86 archive and its shuttle timing after reload. | [Subway exit after reload](Screenshots/M13-ResumeExit.jpg) and [offline results](Review/Offline-0.6.86.txt). Both packed local clocks matched 2,402 samples. Five files, 1,688,880 triangles, 56 earlier save writers, 15 layouts, 72 timing runs and 152 preview hashes. | Private package. Live verification remains under M14. |

## Work after 0.6.86

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M09 | A trip back on foot no longer inherits a car approach after leaving the curb area. Rebuilt entrances require a new crossing. | [Returning on foot at Indianapolis](Screenshots/M09-OnFoot.jpg). 11,424 visits across 34 halls at 24 headings, 14 travel histories and 3,264 bookings reconciled to parking fees. A steady carousel allocation check reported 6,152 bytes once, then passed three isolated repeats and a full rerun unchanged. | Included in 0.6.87. Live verification pending under M14. |
| M19 | Belt signs count all checked bags assigned to their hall and floor. The display keeps cycling through stands even when more than 13 share a belt. | [Sydney widebody baggage delivery](Screenshots/M19-Widebody.jpg). Checked 350 bags across 2,412 sign updates, out-of-order customs clearance, a day change during unloading and 50,000 steady frames with 16 stands and an unassigned load. | Included in 0.6.87. Live verification pending under M14. |
| M13 | Verify the private 0.6.87 package, including the sign counts on both floors. | [Sydney upper carousel](Screenshots/M13-Upper87.jpg) and [offline results](Review/Offline-0.6.87.txt). Checked 34 packed display pages, five archive files, 1,688,880 triangles, 57 earlier save writers, 15 layouts, 72 timing runs and 155 preview hashes. | Private test package. Populated-city acceptance and live performance checks remain under M14. |

## 0.6.87 offline checkpoints

[Results](Review/Offline-0.6.87.txt) · [Sydney upper carousel](Screenshots/M13-Upper87.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 12 double obstacles, eight rail detours, 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 11,424 visits and 3,264 car bookings with 14 approach histories. 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 4,012 saved bay matches after turnover. 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 408 checkpoint monitors and 544 crossings at four rates, 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Both packed carousel signs checked across 34 pages. Rebased shuttle clocks checked across 2,402 frames. Packaged pickup and rental timetables. 97 matching screen rasters. Five archive entries, 1,688,880 matching triangles, 57 historical writers, 15 historical layouts, 640 checkout reloads and 155 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 192 reachable leases, 64 shop advertisements, 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 160 ride reloads on four services. 155,844 site samples after reloading curb schedules. 32 Sky tram and 96 subway journeys during partial closures, four mixed queues, 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and 30 historical freight writers |
| M19 | 2,412 delivery checks on a 350-bag load and 50,000 frames with 17 pages per belt. 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.86. Builds before 0.6.70 cannot open new saves. Keep airport-rides.bin with the city to resume reserved train doors on unchanged routes. Before a reservation or after leaving the arrival platform, a reload retries the trip from the last confirmed hall. Keep airport-curbs.bin with the city to resume the dispatch timetable and exact parking bays. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.86 offline checkpoints

[Results](Review/Offline-0.6.86.txt) · [Subway exit after reload](Screenshots/M13-ResumeExit.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 12 double obstacles, eight rail detours, 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 4,012 saved bay matches after turnover. 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 408 checkpoint monitors and 544 crossings at four rates, 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Rebased shuttle clocks checked across 2,402 frames. Packaged pickup and rental timetables. 97 matching screen rasters. Five archive entries, 1,688,880 matching triangles, 56 historical writers, 15 historical layouts, 640 checkout reloads and 152 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 192 reachable leases, 64 shop advertisements, 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 160 ride reloads on four services. 155,844 site samples after reloading curb schedules. 32 Sky tram and 96 subway journeys during partial closures, four mixed queues, 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and twenty-nine historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.85. Builds before 0.6.70 cannot open new saves. Keep airport-rides.bin with the city to resume reserved train doors on unchanged routes. Before a reservation or after leaving the arrival platform, a reload retries the trip from the last confirmed hall. Keep airport-curbs.bin with the city to resume the dispatch timetable and exact parking bays. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.85 offline checkpoints

[Results](Review/Offline-0.6.85.txt) · [Upper roadway](Screenshots/M13-CurbExit.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 12 double obstacles, eight rail detours, 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 4,012 saved bay matches after turnover. 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 408 checkpoint monitors and 544 crossings at four rates, 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Packaged pickup and rental timetables. 97 matching screen rasters. Five archive entries, 1,688,880 matching triangles, 55 historical writers, 15 historical layouts, 640 checkout reloads and 150 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 192 reachable leases, 64 shop advertisements, 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 155,844 site samples after reloading curb schedules. 32 Sky tram and 96 subway journeys during partial closures, four mixed queues, 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and twenty-eight historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.84. Builds before 0.6.70 cannot open new saves. Keep airport-curbs.bin with the city to resume the dispatch timetable and exact parking bays. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.84 offline checkpoints

[Results](Review/Offline-0.6.84.txt) · [Document reader](Screenshots/M13-Reader84.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 12 double obstacles, eight rail detours, 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 408 checkpoint monitors and 544 crossings at four rates, 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | 97 matching screen rasters. Five archive entries, 1,688,880 matching triangles, 54 historical writers, 15 historical layouts, 640 checkout reloads and 147 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 192 reachable leases, 64 shop advertisements, 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 Sky tram and 96 subway journeys during partial closures, four mixed queues, 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and twenty-seven historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.83. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.83 offline checkpoints

[Results](Review/Offline-0.6.83.txt) · [Subway exit](Screenshots/M13-Exit83.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 12 double obstacles, eight rail detours, 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,688,880 matching triangles, 53 historical writers, 15 historical layouts, 640 checkout reloads and 142 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 Sky tram and 96 subway journeys during partial closures, four mixed queues, 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and twenty-six historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.82. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.82 offline checkpoints

[Results](Review/Offline-0.6.82.txt) · [Test flight](Screenshots/M13-Flight82.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 1,716 contract forecasts across eight programs. 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,688,880 matching triangles, 52 historical writers, 15 historical layouts, 640 checkout reloads and 137 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | 24,000 factory shifts, 12,450 crane samples and the 787 handoff. Four carriers, 5,837 pending parcel IDs and twenty-five historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.81. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.81 offline checkpoints

[Results](Review/Offline-0.6.81.txt) · [Rail platform](Screenshots/M13-Rail81.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 51 historical writers, 15 historical layouts, 640 checkout reloads and 133 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 40 platform views, 120 sight lines, 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twenty-four historical freight writers |
| M19 | 5,452 surface train audio samples, 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.80. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.80 offline checkpoints

[Results](Review/Offline-0.6.80.txt) · [Garage view](Screenshots/M13-Parking80.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 31 paid stays, rate changes after settlement, 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 665 ticket camera approaches, two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 50 historical writers, 15 historical layouts, 640 checkout reloads and 128 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 665 parking positions, 1,269 timed pickups, 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twenty-three historical freight writers |
| M19 | 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.79. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.79 offline checkpoints

[Results](Review/Offline-0.6.79.txt) · [Deck view](Screenshots/M13-Deck79.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 50,000 steady and 50,000 rotating sign updates across 13 stands and two floors. 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 49 historical writers, 15 historical layouts, 640 checkout reloads and 122 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 16 scope walks, 64 spotting trips over 510,572 poses, 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twenty-two historical freight writers |
| M19 | 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.78. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.78 offline checkpoints

[Results](Review/Offline-0.6.78.txt) · [Play corner](Screenshots/M13-Play78.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 48 historical writers, 15 historical layouts, 640 checkout reloads and 117 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 40 amenity visits, 99,744 passenger positions, 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twenty-one historical freight writers |
| M19 | 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.77. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.77 offline checkpoints

[Results](Review/Offline-0.6.77.txt) · [Platform view](Screenshots/M13-Platform77.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 47 historical writers, 15 historical layouts, 640 checkout reloads and 114 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 player lift rides, 90,432 platform positions, 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twenty historical freight writers |
| M19 | 24 arrivals and 24 departures with platform sound, 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.76. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.76 offline checkpoints

[Results](Review/Offline-0.6.76.txt) · [Back at street level](Screenshots/M13-Subway76.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | 96 subway transfers with reserved doors, four lift shafts and queue holds. Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Two subway entrances, six independent door sensors, 120 sliding-door checks and 948 clearance tests. Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 46 historical writers, 15 historical layouts, 640 checkout reloads and 111 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and nineteen historical freight writers |
| M19 | 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.75. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.75 offline checkpoints

[Results](Review/Offline-0.6.75.txt) · [After the lift](Screenshots/M13-Lift75.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 136 rotated approaches, 16 outdoor journeys, 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 outdoor arrivals under a queue hold, 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 45 historical writers, 15 historical layouts, 640 checkout reloads and 108 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 32 outdoor transfers at elevated stations, 642 ground probes, 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and eighteen historical freight writers |
| M19 | 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.74. Older builds cannot open new saves. Transfers without a clear outdoor path still use estimated travel time. M14 requires populated-city checks and live performance measurements.

## 0.6.74 offline checkpoints

[Results](Review/Offline-0.6.74.txt) · [Leaving the train](Screenshots/M13-Exit74.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 35,033 train luggage poses, 2,726,322 vertices at the doors, 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 44 historical writers, 15 historical layouts, 640 checkout reloads and 103 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and seventeen historical freight writers |
| M19 | 32 station walks, 5,856 moving and 2,930 carried suitcase samples. 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.73. Older builds cannot open new saves. Travel between a separate terminal and the station curb uses an estimated walk. M14 still needs a populated city and live performance tests.

## 0.6.73 offline checkpoints

[Results](Review/Offline-0.6.73.txt) · [Rail station entrance](Screenshots/M13-Entrance73.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 24 local train door routes, 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 1,088 transfers and 544 local walkers sharing curb entrances across 34 halls, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 43 historical writers, 15 historical layouts, 640 checkout reloads and 100 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and sixteen historical freight writers |
| M19 | 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 through 0.6.72. Older builds cannot open new saves. Travel between a separate terminal and the station curb uses an estimated walk. M14 still needs a populated city and live performance tests.

## 0.6.72 offline checkpoints

[Results](Review/Offline-0.6.72.txt) · [Rail interchange](Screenshots/M13-Interchange72.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | Two entrances, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | Three rail entrances, four covered shuttle stairs, 103 walkable models, 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 42 historical writers, 15 historical layouts, 640 checkout reloads and 97 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 160 local tickets covering the Rail interchange and elevated shuttle in both demand modes and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and fifteen historical freight writers |
| M19 | 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70 and 0.6.71. Older builds cannot open new saves. Travel between a separate terminal and the station curb uses an estimated walk. M14 still needs a populated city and live performance tests.

## 0.6.71 offline checkpoints

[Results](Review/Offline-0.6.71.txt) · [Shuttle at IND](Screenshots/M13-Shuttle71.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, overrides, receipt expiry, restart and 5,000 idle frames passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 64 local train closure journeys and 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | Two entrances, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 41 historical writers, 15 historical layouts, 640 checkout reloads and 89 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested view changes, interrupted runs and timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 80 local shuttle tickets and an interrupted connection to the subway. 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and fourteen historical freight writers |
| M19 | 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a city copy. Layout 31 is shared with 0.6.70. Older builds cannot open new saves. Local platform access uses an estimated walk. M14 still needs a populated city and live performance tests.

## 0.6.70 offline checkpoints

[Results](Review/Offline-0.6.70.txt) · [Perth check-in](Screenshots/M09-Origin.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | Two entrances, transfer to Perth, two reloads, a replaced hall and a reused agent slot. 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 40 historical writers, 14 historical layouts, 640 checkout reloads and 84 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and thirteen historical freight writers |
| M19 | 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a copy of your city. New saves use layout 31 to retain entry halls. Versions through 0.6.69 cannot open them. An older save lacks the original entrance if the transfer happened before upgrading.

## 0.6.69 offline checkpoints

[Results](Review/Offline-0.6.69.txt) · [Boarding the shuttle](Screenshots/M13-Platform69.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Connection loss before boarding and recovery in both directions. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 39 historical writers, 14 layouts, 640 checkout reloads and 83 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Verified both standalone platforms and linked door selection during 96 closure replays. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and twelve historical freight writers |
| M19 | 705 arrivals sharing reclaim across two floors. Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a copy of your city. Layout format 30 is unchanged from 0.6.68. Builds through 0.6.67 cannot read it.

## 0.6.68 offline checkpoints

[Results](Review/Offline-0.6.68.txt) · [Shuttle at the platform](Screenshots/M13-Shuttle68.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Overnight road blockage, independent carts, partial reload and onward travel passed |
| M09 | 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 38 historical writers, 13 layouts, 640 checkout reloads and 76 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 54 placement and registration checks, 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Two standalone shuttle signs and rider focus passed. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and eleven historical freight writers |
| M19 | Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Use a copy of your city. This version saves layout format 30 to keep unfinished baggage deliveries. Older builds cannot read the new layout. The 38 older writers cover formats through 29. The 0.6.68 tests also replay partial and completed deliveries from format 30.

## 0.6.67 offline checkpoints

[Results](Review/Offline-0.6.67.txt) · [Kitchen close-up](Screenshots/M13-Kitchen67.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 544 journeys through a boarding cutoff at the entrance, counter and security, reload and reassignment. Inbound reclaim and onward travel passed |
| M09 | 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 37 historical writers, 13 layouts, 640 checkout reloads and 71 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Checked 16 split departures and verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and ten historical freight writers |
| M19 | Floor isolation, 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

At 60 Hz, the 16 subway passengers spent 60,652 frames on the platform combined, down from 76,984 in 0.6.66. This averages about 17 fewer simulated seconds on the platform per traveler. Every passenger still crossed both landings and kept the same door assignment. The larger transfer scenarios delivered all 1,024 riders by 577.8 simulated seconds without lifts and 609.8 with lifts.

Measured on the offline test machine, the aggregate workload median went from 15.5 to 15.2 ms and the district median from 120.8 to 119.5 ms. The two transfer workloads took slightly longer, from 220.4 to 226.5 ms and from 219.8 to 221.8 ms. These runs include test assertions and desktop timing variation. Live CM frame rates remain unmeasured.

## 0.6.66 offline checkpoints

[Results](Review/Offline-0.6.66.txt) · [Sky tram doors](Screenshots/M13-Doors66.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 341 passage and lift samples, 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | 544 journeys through a boarding cutoff at security, reload and reassignment. Inbound reclaim and onward travel passed |
| M09 | 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 36 historical writers, 13 layouts, 640 checkout reloads and 66 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Tested timer logic at five frame rates and checked 1,800 synthetic frames from the archive. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Verified stop counts in both directions at four rates with separate CM and sample activity |
| M18 | Four carriers, 5,837 pending parcel IDs and nine historical freight writers |
| M19 | 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

The aggregate median was 15.3 ms in 0.6.65 and 15.6 ms in 0.6.66. District medians were 118.7 and 118.8 ms. Transfer medians were 214.4 and 218.9 ms in one batch, then 216.2 and 218.0 ms in a second batch. All 1,024 travelers arrived by 577.8 simulated seconds without lifts and 609.8 with lifts. These offline workload timings include process and machine variation. Live frame rates remain unmeasured.

## 0.6.65 offline checkpoints

[Results](Review/Offline-0.6.65.txt) · [Counter spacing](Screenshots/M13-Counter65.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding holds, bridge clearance and remote boarding at four refresh rates |
| M02 | Closure recovery, security and hold restores, settlement and 4,000 reassignments |
| M03 | 536 visits to underground counters and 104,520 paired passenger and suitcase checks |
| M04 | Two visitor positions in each shop, 129,712 clearance probes and 16 approach routes to lifts and escalators |
| M05 | Flight lists, ticket inspector and overrides passed |
| M06 | Multiple flights and independent stand access passed |
| M07 | 544 drops and 203,456 belt samples in 34 halls, plus 256 staffed approaches and mid-service saves |
| M08 | Inbound reclaim and onward travel with closures passed |
| M09 | 46,712 rider poses and 64 door transitions. Checked both orders of the Indianapolis and Sydney trip |
| M10 | 320 terminal checkout visits, daily statements and individual receipts passed |
| M11 | 1,760 bay pairs, shop histories, blocked edits and undo checks |
| M12 | Emergency response, vehicle dispatch and closures passed |
| M13 | Five archive entries, 1,685,684 matching triangles, 35 historical writers, 13 layouts, 640 checkout reloads and 60 preview hashes |
| M14 | All 16 paired layouts reloaded twice in simulation. Live acceptance remains open |
| M15 | 64 staffed stations, all 32 terminal layouts and upper reclaim checks |
| M16 | 26 propellers, 108 blades, wheel contact and flight controls checked |
| M17 | 392 entries and 320 exits across four services. Stationary rider updates dropped from 93,456 transform writes to 24,661 in the separate replay |
| M18 | Four carriers, 5,837 pending parcel IDs and eight historical freight writers |
| M19 | 384 PA calls, 32 board pages, 3,912 rolling suitcase samples, 1,428 vertical and 864 counter samples |

Compared with 0.6.64, the aggregate median moved from 15.5 to 15.4 ms and the district median from 125.7 to 125.5 ms. The transfer medians were 217.1 vs 214.8 ms and 210.7 vs 215.5 ms in two batches of nine pairs. All 1,024 travelers arrived by 577.8 simulated seconds without lifts and 609.8 with lifts. Live frame times remain unmeasured.

## 0.6.64 offline checkpoints

[Results](Review/Offline-0.6.64.txt) · [Checkout after reload](Screenshots/M13-CounterReload.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, hold and release replays passed |
| M02 | Passenger reassignment and recovery passed |
| M03 | All 2,420 final approaches passed without duplicate stops or reversals |
| M04 | 1,024 shared-lift transfers completed by 609.8 simulated seconds |
| M05 | Ticket identity and flight overrides passed |
| M06 | Multiple flights, stand access and disruption recovery passed |
| M07 | Cart assignments, manifest loads and tag ownership passed |
| M08 | Reclaim, delayed delivery and transit closures passed |
| M09 | 46,712 rider poses and 64 doorway transitions checked with model substitutes |
| M10 | 320 checkout visits at 64 vendors and 4,672 storefront probes. Verified one receipt per visit |
| M11 | 1,760 bay pairs plus blocked leases, security access and undo checks |
| M12 | Rescue dispatch, closures, towing and overflow passed |
| M13 | 34 historical writers and 13 layout formats, 640 checkout reloads, 72 timed runs and 51 preview hashes |
| M14 | 16 paired layouts and two reloads each in simulation. Live acceptance remains open |
| M15 | All 64 staffed stations checked across 32 terminals, including the impact of single fixture edits |
| M16 | Aircraft systems, 26 propellers, 108 blades and wheel contact checks passed |
| M17 | 16-line workload without lifts delivered all 1,024 passengers by 577.8 simulated seconds |
| M18 | Four carriers, 5,837 pending parcel IDs, 669,824 conveyor positions and seven historical freight writers |
| M19 | 384 airline calls, 32 board pages, 64 upper-level dining returns and screening queue tests |

The aggregate workload median went from 15.5 to 15.6 ms and the district workload from 120.4 to 119.9 ms. Two sets of nine transfer pairs took 215.8 vs 227.3 ms and 216.5 vs 221.2 ms for 0.6.63 vs 0.6.64. The candidate took 5.3% and 2.2% longer. Check frame time in CM under M14. The offline numbers measure whole simulation runs.

## 0.6.63 offline checkpoints

[Results](Review/Offline-0.6.63.txt) · [Boarding line](Screenshots/M13-BoardingLine.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | 640 station rides across 786,680 frames and 128 step-free passenger journeys. All 1,024 passengers reached their destinations by 609.8 simulated seconds with shared lifts. |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, owners and bay dispatch, 239,200 cart frames across four rates |
| M08 | 5,854 inbound reclaim frames with delayed deliveries, plus 96 service closure replays |
| M09 | 46,712 rider poses and 64 doorway transitions with stand-in models. All six seat arrangements, 32 group walks, a mid-walk reload and a blocked counter. CM only and mixed demand passed in simulation. |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 31 earlier writers and 12 layout formats, 36 management workload runs, 18 transfer runs and 39 distinct photo hashes. 34,186 cabin frames matched a full recalculation. |
| M14 | Two reloads in 16 paired layouts, 64 shops per pair and 160 late sales across the test. Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim, 729 suspended birds across 27 halls with at least 0.70 m sign clearance |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | 128 subway walks across 638,932 platform positions and 256 lift crossings. The ticket camera followed 64 trips. All 1,024 passengers in the 16-line test without lifts arrived by 577.8 simulated seconds. |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | 384 calls across 24 airlines and four languages, 32 departure board pages and 42 speech fragments in the packaged assembly. Verified dining, screening queues and reclaim sign updates. |

## 0.6.62 offline checkpoints

[Results](Review/Offline-0.6.62.txt) · [Departure hall](Screenshots/M13-Departure.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | 640 station rides across 786,680 frames and 128 step-free passenger journeys. All 1,024 passengers reached their destinations by 609.8 simulated seconds with shared lifts. |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, owners and bay dispatch, 239,200 cart frames across four rates |
| M08 | 5,854 inbound reclaim frames with delayed deliveries, plus 96 service closure replays |
| M09 | All six seat arrangements, 32 group walks, a mid-walk reload and a blocked counter. CM only and mixed demand passed in simulation. |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 30 earlier writers and 12 layout formats, 36 management workload runs, 18 transfer runs and 34 distinct photo hashes. 34,186 cabin frames matched a full recalculation. |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim, 729 suspended birds across 27 halls with at least 0.70 m sign clearance |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | 128 subway walks across 626,564 platform positions. The ticket camera followed 64 trips. All 1,024 passengers in the 16-line test without lifts arrived by 577.8 simulated seconds. |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | 384 calls across 24 airlines and four languages, 32 departure board pages and 42 speech fragments in the packaged assembly. Verified dining, screening queues and reclaim sign updates. |

## 0.6.61 offline checkpoints

[Results](Review/Offline-0.6.61.txt) · [Destination platform](Screenshots/M13-Transfer.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | 640 station rides across 967,424 frames. Checked both landings, closed doors, stairways, the platform edge, a stopped clock and four station rotations. |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, owners and bay dispatch, 239,200 cart frames across four rates |
| M08 | 5,854 inbound reclaim frames with delayed deliveries, plus 96 service closure replays |
| M09 | All six seat arrangements, 32 group walks, a mid-walk reload and a blocked counter. CM only and mixed demand passed in simulation. |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 29 earlier writers and 12 layout formats, 36 management workload runs, 18 transfer runs and 27 distinct photo hashes. 34,186 cabin frames matched a full recalculation. |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim, 729 suspended birds across 27 halls with at least 0.70 m sign clearance |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | 64 trips and 550,352 ticket positions across both stairways and train slots. All 1,024 passengers in the 16-line stress test arrived by 577.8 simulated seconds. |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | Gate calls, dining, screening queues and 50,000 stable reclaim sign updates without allocations |

## 0.6.60 offline checkpoints

[Results](Review/Offline-0.6.60.txt) · [Sky tram boarding](Screenshots/M13-Call.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | Upper gallery lifts and accessible connections |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, owners and bay dispatch, 239,200 cart frames across four rates |
| M08 | 5,854 inbound reclaim frames with delayed deliveries, plus 96 service closure replays |
| M09 | All six seat arrangements, 32 group walks, a mid-walk reload and a blocked counter. CM only and mixed demand passed in simulation. |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 28 historical writers, 12 layout formats, 32 halls and 728 peak reclaim comparisons. Median elapsed times from 0.6.59 to 0.6.60 were 15.5 → 15.3 ms for aggregate, 127.3 → 124.4 ms for district and 234 → 250.7 ms for transfers. The transfer simulation took 7.1% longer. Live frame time remains unmeasured. |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim, 729 suspended birds across 27 halls with at least 0.70 m sign clearance |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | 96 tickets climbed 48 steps each. The rider locator passed 75,118 sampled frames. All 1,024 passengers in the 16-line replay arrived by 577.8 simulated seconds. |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | Gate calls, dining, screening queues and 50,000 stable reclaim sign updates without allocations |

## 0.6.59 offline checkpoints

[Results](Review/Offline-0.6.59.txt) · [Return cart](Screenshots/M13-Return.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | Upper gallery lifts and accessible connections |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, owners and bay dispatch, 239,200 cart frames across four rates |
| M08 | 5,854 inbound reclaim frames with delayed deliveries, plus 96 service closure replays |
| M09 | CM only mode, mixed traffic and ticket identity through boarding |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 27 historical writers, 12 layout formats, 32 halls, 728 peak reclaim comparisons and 36 measured runs. Aggregate median 15.5 → 15.6 ms and district median 122.7 → 121.7 ms. Timings cover offline loops only. |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim, 729 suspended birds across 27 halls with at least 0.70 m sign clearance |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | Ticketed stair descent for 64 passengers, through trains, full cars and changes of line |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | Gate calls, dining, screening queues and 50,000 stable reclaim sign updates without allocations |

## 0.6.58 offline checkpoints

[Results](Review/Offline-0.6.58.txt) · [Cabin preview](Screenshots/M13-Cabin.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | Upper gallery lifts and accessible connections |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, baggage owners and bay dispatch |
| M08 | Transfers and 96 service closure replays, including alternate stops |
| M09 | CM only mode, mixed traffic and ticket identity through boarding |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 26 historical writers, 12 layout formats, all 32 halls and 36 measured runs. Aggregate median 15.6 → 15.1 ms and district median 123.0 → 127.1 ms. These measure offline loops only. |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | Ticketed stair descent for 64 passengers, through trains, full cars and changes of line |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | Gate calls, dining and screening queues |

## 0.6.57 offline checkpoints

[Results](Review/Offline-0.6.57.txt) · [Station preview](Screenshots/M13-Sky.jpg)

| ID | Offline result |
| --- | --- |
| M01 | Boarding, holds and flight release |
| M02 | Passenger reassignment and recovery |
| M03 | Corridor and gate routes across 16 pairs of terminals |
| M04 | Upper gallery lifts and accessible connections |
| M05 | Ticket identity and service overrides |
| M06 | Multiple flights, stand access and disruption recovery |
| M07 | Manifest loads, baggage owners and bay dispatch |
| M08 | Arrivals, transfers and onward journeys |
| M09 | Transfer tickets match at entry and on the aircraft manifest in simulated city traffic |
| M10 | Daily shop statement, district totals and single budget posting |
| M11 | Both elevated stairwells, 990 clearance checks and two icon states |
| M12 | Nearest available response, closures, tow legs and overflow |
| M13 | 25 historical writers, 12 layout formats, all 32 halls and 36 measured runs |
| M14 | Offline fixture only. Live acceptance remains open |
| M15 | Terminal amenities, departure halls and upper reclaim |
| M16 | Aircraft systems, propeller geometry and wheel rigs |
| M17 | Intermediate stops, changes of line, full cars, boarding and animated lift access |
| M18 | Named cargo flights, four carrier queues and settlement after reload |
| M19 | Gate calls, dining and screening queues |

## Work after 0.6.56

To test the development build, give one main terminal a curb or sidewalk and no local departure. Connect it by Sky tram or subway to another main terminal with an available flight in the same district. Open **CM residents** at the entrance hall and select **Locate passenger**. Record the ticket number, destination platform and the aircraft manifest. Check a direct trip first, then add a stop between the halls. A passenger already assigned to a local flight should keep that assignment.

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M09 / M17 | Keep a resident ticket through a one-stop tram or subway transfer before check-in | Nine tickets per mode in both directions. One observed-door fixture per mode reached an aircraft manifest with the same identity. Queue overflow, closure, suspension, reload recovery, the full offline suite and 18 assembly checks passed. | For halls without a departure. Walk time between hall and platform is estimated. Reload retries from the last confirmed hall. See the following checkpoint for intermediate stops. Live verification remains open. |
| M17 | Keep passengers aboard across intermediate stops | Six through riders and a queued passenger per run, both directions on Sky tram and subway. Checked an added stop and lower load. Full offline suite, 18 dependencies and 0.6.56 save migration passed. | This checkpoint covered a single line. See the next checkpoint for interchanges. Test the model and door transitions in CM. |
| M09 / M17 | Route tickets between tram and subway lines at shared main terminals | Both directions across a three-line detour. Checked a missed connection, queue release, a saved interchange, one receipt and the original passenger identity. Full suite and 18 reference checks passed. | Verify in CM. Walking time between platforms is estimated. Reload restarts at the last confirmed hall. CM controls city trips. |
| M10 | Show daily shop fees and the city budget transaction by district | Both accounting modes, terminal and two concourse levels, removed shops, debit 2037, credit 110, zero day, two reloads and three damaged reports. Full suite and 0.6.56 migration passed. | Check the visible statement against the CM budget entry. The optional report stores only the last day and never initiates a payment. |
| M09 / M10 / M17 | Document boarding, exit and daily accounts with offline previews | [View all three images](Screenshots/Checkpoints.md). The suite covered 75,118 transit frames, 392 entries and 320 exits. The sample daily statement reconciled to a $2,037 debit. All 18 dependencies matched. | Blender renders use stand-in travelers. The panel preview uses test transactions. Live confirmation remains under M14. |
| M12 | Dispatch the nearest available airport rescue crew and synchronize the bay lights and doors | [Compact rescue bay](Screenshots/M12-Rescue.jpg) and [base](Screenshots/M12-Response.jpg). Passed 6,225 frames at four rates, overflow, closure, recall, tow legs, the full suite, 18 dependencies and 0.6.56 save migration. Measured at least 0.74 m overhead and 0.70 m lateral clearance at three animated shutters. | One moving truck per station. Distance uses straight-line separation. Travel beyond the apron is simulated. Confirm live under M14. |
| M18 | Track parcel numbers and match freight loads to completed flights at daily close | [Register](Screenshots/M18-Register.png) and [sorter](Screenshots/M18-Sorter.jpg). Four carriers, 72 queued loads, 219 belt layouts, closure, save after departure, duplicate payment prevention, damaged evidence, full suite and migration from 0.6.56 passed. | Parcels travel together in each load. The register retains queues and the last daily shipment list. Belt boxes illustrate volume. Confirm with live flights under M14. |
| M13 | Stress 32 halls and 16 transit lines with 1024 simultaneous ticket holders | [Platform](Screenshots/M13-Platform.jpg) and [45 measurements](Review/M13-Transfers.md). All tickets reached their assigned halls and the last arrival took 568.3 simulated seconds. Matched both prior workloads and cleared all queues. Full suite and dependency checks passed. | The district workload median rose from 122.8 to 126.6 ms. Live rendering, memory under CM and other mods remain under M14. |
| M11 | Open both elevated tram stairwells and clear the path to the platforms | 990 mesh probes across 96 treads, landings and both boarding lanes. Minimum headroom 2.79 m. [Platform](Screenshots/M11-Stairs.jpg) and [street entrance](Screenshots/M11-Entrance.jpg). | Offline geometry only. Native stair routing and the view in CM remain unverified. |
| M17 | Animate both elevated station lifts and the full walk between street and platform | 29,880 frames at four rates. Both cabins stop before opening. 64 door probes and 24 shaft probes passed. [Steps](Screenshots/M17-Ascent.jpg), [platform](Screenshots/M17-Landing.jpg) and [street](Screenshots/M17-Street.jpg). Full suite and 18 assembly checks passed. | Local riders animate the route in mixed mode and add no tickets. Check the live models and transfer timing under M14. |

## 0.6.56 offline checkpoints

[Results](Review/Offline-0.6.56.txt)

| ID | Offline result |
| --- | --- |
| M03 | Pedestrian routes and joins |
| M04 | Accessible transfers and shared lifts |
| M05 | Airline service and ticket identity |
| M06 | Stand reservations and disruptions |
| M07 | Tags, aircraft manifests and ramp dispatch |
| M09 | Simulated CM entry and transit transfers |
| M10 | Sales and ledger reconciliation |
| M11 | Underground button states and interior editing |
| M12 | Disruption and inspection checks |
| M13 | 24 historical writer checks, 12 layout formats and 36 measured runs |
| M15 | All 32 hall comparisons |
| M16 | Wheel rigs, controls, radar and cargo loading |
| M17 | Boarding simulation and packed door and platform checks |
| M18 | Freight hub capacity, removals and settlements |
| M19 | Boarding calls, queue signals and dining |

## Work after 0.6.55

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M11 | Use an escalator sign for Underground Creator and record the live test gaps | Verified both embedded button states, 32 and 48 pixel previews, release build, full offline suite, dependency and archive checks. | Confirm hover, click and highlighted state on the next live test. |
| M17 | Let riders exit, board and ride through working tram doors | Verified four services at 15, 30, 60 and 144 FPS over 75,118 frames. Checked 96 closed and open doorway probes, 12 platform edges, motion during edits, a withdrawn call and both build targets. | Watch actors in CM on both layers and after editing a route. The visual sample follows service loads with a minimum for local travelers. It does not create tickets or track individual CM riders. |
| M13 | Verify Airport Pack 0.6.56 and refresh the beta checklist | 24 save writers, 12 formats, 36 timings, 18 references, 333 choices, both icon states and the four tram services passed. Verified the regular archive and staged five Workshop files with 15 gallery images. | Run M14 on a regular package. Compare city frame times with and without other mods. Steam submission is pending. |

## 0.6.55 offline checkpoints

[Results](Review/Offline-0.6.55.txt)

| ID | Verified in the offline suite |
| --- | --- |
| M03 | Gate walks and terminal routing |
| M04 | 128 gallery lift round trips and fallback routes |
| M05 | Bay lists, expiry and daily flight settlement |
| M06 | Additional flights, shared runway and blocked sky tunnel |
| M07 | Owner and luggage matching across 32 halls |
| M09 | Rail and bus journeys through both entrances |
| M10 | Order distribution across five flights |
| M11 | 1,760 tenant moves and 4,480 fixture rows |
| M12 | Inspection and integrated journey checks |
| M13 | 23 historical writers, current layout 29, damaged files and reload stability |
| M15 | 192 staffed islands, 128 screening approaches and 32 upper reclaim layouts |
| M16 | 26 propellers, eight side loaders, five radar models and bulldozer picking |
| M17 | Destination messages, gauge and wheel contacts, line edits and closures |
| M18 | Four freight carriers, 219 belt configurations and hub settlement |
| M19 | TSA signals, boarding captions, 17 sounds and 64 announcements |

The separate CM test opened both transport links, two terminals and 64 trading shops. The tram reached the end platform and accepted a custom message. Live save recovery, cab legibility, bulldozer input and sustained traffic remain under review.

## Work after 0.6.54

| ID | Changes | Offline coverage | Remaining |
| --- | --- | --- | --- |
| M14 | Start the walkthrough ledgers together after construction and record beta checks | Release, walkthrough build and offline suite passed. An early empty settlement reproduced zero same-day sales. The IND and SYD simulation had 2,682 exits, 201 upper, 723 lower and 202 terminal purchases. Receipts matched tills and 3,853 in fees posted once | Confirm the cause and city budget on a live run. The previous session shut down after a pre-construction autosave. The regular package is unchanged |
| M13 | Prepare the private Airport Pack Workshop listing and TROA INC credits | Verified the 0.6.54 archive and staged its regular DLL and artwork with updated listing text. Five payload hashes, 12 gallery images, 29 local preview links, matching credits and overwrite protection passed | Local preparation only. No Steam submission or live test of the regular package |
| M10 | Share small purchases across services and reserve tracked tickets for actual visits | Release and full offline suite passed. Five flights split 120 individual orders 20/20/20/20/40 instead of 100/20/0/0/0. All 64 reachable shops traded across 360 one-visitor days with 151 total purchases. Reload preserved valid receipts and rejected a receipt assigned past the last eligible traveler | Development change after 0.6.54. The installed private Workshop candidate remains on its tested release DLL. Verify live balance and shop staffing separately |
| M06 | Share one runway between different terminals connected by a walkable hall network | Release, walkthrough build and full offline suite passed. Both IND and SYD gate orders, all eight screening walks to the opposite stand, locked schedules and tunnel removal passed. Removed the forced IND assignment from the walkthrough | Check live taxi separation and both queues in a populated airport. This is a development change after 0.6.54 |
| M09 | Prefer a local gate when connected flights have equal availability | Release and full offline suite passed. Replayed train and bus arrivals at IND and SYD in both service orders. Tested holds, terminal overrides, tunnel closures, route recovery and preserving ticket IDs | Verify real CM curb arrivals at both doors in a populated city. The installed build remains on 0.6.54 |
| M13 | Give Airport Pack a sunset Workshop cover and a dedicated toolbar badge | Isolated model rebuild preserved both PNGs and the menu. Repeat exports, 192 px transparency, 672 px cover size, listing checksums and release checks passed. Installed only the two images and verified the linked manifest and release code were unchanged | Steam artwork update pending. The original 0.6.54 ZIP retains its original artwork |
| M13 | Replace the dramatic sunset with a daylight aviation cover | Checked the title at 128 px, validated the 672 px Workshop image, package hashes and local links. Installed only preview.png and verified the toolbar icon, linked manifest, DLL and menu were unchanged | Private Steam listing still requires a separate update |
| M13 | Use a game-style terminal and gate view for the Workshop cover | Generated artwork from the grand terminal and gate screenshots. Verified the 128 px thumbnail, 672 px package cover, gallery and listing checksums. Backed up the previous cover and installed only preview.png | Steam update pending. The private link and release code are unchanged |
| M11 | Connect placed airport assets to the native CM bulldozer | Release build and full offline suite passed. Verified the native tool methods and drag field, all 18 assembly references and gesture handling across 11 placement types including presets and runways | Live hover, overlapping mesh selection, deletion, road safety and coexistence with other tools still require CM |
| M16 | Add five airport radar sites and verify bulldozer picking on airport meshes | Release build and offline suite passed with all 333 choices. Checked five radar thumbnails, dimensions, search, animation and score. Ray probes tested all 32 main hubs, six runway layouts, three presets, two terminals, a curved taxiway including its empty corner and all five new radars. Verified all 18 assembly references | Offline renders use the exported geometry. The radars supply Airside points. Live CM input, animation and linked removal still need a playtest |
| M16 | Rebuild all 16 propeller aircraft and add a photo reference gallery | Offline suite passed. Verified 26 propellers, 108 blade tips, 16 airframe envelopes, 68 GLB exports and 333 selections. Reviewed every render and five matching before and after views. | Check motion, reflections, landing gear and frame rate in CM. Paint schemes and small fittings are approximations. |
| M16 | Open the ATR and SkyCourier cargo holds and synchronize the loaders | Release and full offline suite passed. Verified 234 rays through the two packed openings, 1,502 gate service poses, 1,311 moving surfaces across 58 fixed-wing models and both loader renders. | Check the door swing, truck approach and pallet movement at a live freight stand. Other side-loading jets still use the exterior panel mechanism. |
| M16 | Fit working cargo holds to six jets and verify all eight side loaders | Release and full offline suite passed. Checked 936 aperture rays, 6008 service poses, truck and pallet paths, 1317 flight controls, 68 exports and 333 selections. Reviewed [all eight close-ups](Screenshots/README.md#freighter-loading). | Verify in CM at modular stands. The Beluga uses its separate visor. Runway turnarounds have no loader. |
| M18 | Share parcels across airport hubs and count each open sorter and ramp unit | Release and full offline suite passed for four carriers, 219 queue cases, repeated hubs, closure and reopening, payout limits and removal. Added two Express belts and Sort, Ramp and Flights to the contract panel. | Belt parcels illustrate district activity. Observe belt movement and signs in CM. Individual parcels lack persistent tracking. |
| M17 | Scroll automatic destinations, presets and custom text on tram cabs and align the tracks | Checked 10 rail heads, eight tread contacts, 72,000 frames of stop changes and line messages. In a temporary CM city the tram reached SYD, opened its doors and accepted a custom caption. Both links opened and 64 shops recorded sales. | Check both cab faces at night, custom messages after a live reload and the revised wide starting view. The original camera started behind station stairs. |

## 0.6.54 offline checkpoints

[Results and timings](Review/Offline-0.6.54.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M14, M16 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. The M14 startup check is separate from these simulations.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 3c716fe follows the selected ticket through changing gates, loading, final call, takeoff and settlement. Tested reordering, cancellation, overnight rebooking and 5,000 idle frames | Verify the panel and seat text in CM |
| M06 | b679afc assigns tracked residents to three aircraft on a shared runway. Verified balanced bookings, independent seats and bag tags, a removed bay, rebooking and credit at takeoff | Follow boarding and baggage carts at adjacent bays in CM |
| M07 | 8f3df41 counts bags on individual aircraft. 32979c4 assigns each waiting group to a single stand before dispatch. Tested 2,211 slices of passenger groups and 384 combinations of boarding and takeoff order across three aircraft | Simulated inbound unloading uses new arrivals for this service day. Reload drops transient cart positions. Check vehicle timing in CM |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | fe7fe79 adds single-action rows of glass, stone, oak and queue rails. Checked 4,480 rows across 32 terminals, blocked routes, adjoining belts, rotation, undo, cancellation and reload | The upper gallery offers glass rows. Inspect the preview and joins in CM |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 46d8297 initializes the shared materials for runway wear, boarding platforms, freight equipment and cargo doors before any terminal is placed. A two-hub live session exposed the missing material array | No recurrence in the corrected session during startup. Inspect cargo doors and different weather states during play |
| M17 | 81c5cc7 preserves the current leg through platform edits. Tested braking, suspension, 72,000 edited frames and 60,000 steady frames on trams and subways | Check moving cars, countdown and doors on reconfigured lines in CM |
| M18 | 3f9bd68 reserves jobs and factory aircraft. Verified six specialist roles, simultaneous requests, cancellation, midnight, changes of operator and assembly through delivery | Active flights are transient. Check the dispatch panel in CM |
| M19 | a6af5db routes diners from upstairs counters to reserved seating in furnished gallery bays. Checked 64 lift and stair trips in all 32 halls, four seat headings, single payment, glass barriers and undo | The aisle must be clear. Inspect posture and spacing in CM |
| M13 | Release and full suite, 22 historical writers across 12 layouts, two-gate test, 36 timing samples, 32 hall comparisons and archive verification | MSB3277 remains. Offline timings exclude rendering |
| M14 | 5fcb5b3 adds the test scene. Corrected walkthrough verified at IND check-in with 84 placements, the SYD sky tunnel, 126 underground tiles, 64 vendors, seven street segments, a sidewalk route, tram and subway links and two flight paths | The empty city reported no residents or initial sales. Check income, crowd movement, sound, flight completion, rendering, frame time, save and reload during play |

### Live walkthrough controls

The isolated test session starts at Indianapolis check-in. The shortcuts below are specific to the walkthrough and work while walking, outside a lift, escalator or shop panel.

| Control | Destination or action |
| --- | --- |
| 1 and 2 | Indianapolis and Sydney check-in |
| 3 and 4 | Indianapolis and Sydney baggage claim |
| U and 5 | Upper and lower underground concourses |
| WASD and left Shift | Walk and speed up |
| Arrow keys or left mouse drag | Look around |
| Backspace or right click | Exit the terminal walk |

To check L2 dining, take the gallery lift behind Indianapolis check-in. The adjacent unit has seats for the food counter. Use the sky tunnel for the transfer to Sydney. Check the district flight list for a second scheduled service on the shared runway. The original Concorde and Overture on the separate apron remain parked until dispatched.

## 0.6.53 offline checkpoints

[Results and timings](Review/Offline-0.6.53.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M17, M18, M19 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. The M14 startup check is separate from these simulations.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 3c716fe follows the selected ticket through changing gates, loading, final call, takeoff and settlement. Tested reordering, cancellation, overnight rebooking and 5,000 idle frames | Verify the panel and seat text in CM |
| M06 | b679afc assigns tracked residents to three aircraft on a shared runway. Verified balanced bookings, independent seats and bag tags, a removed bay, rebooking and credit at takeoff | Follow boarding and baggage carts at adjacent bays in CM |
| M07 | 8f3df41 counts bags on individual aircraft. 32979c4 assigns each waiting group to a single stand before dispatch. Tested 2,211 slices of passenger groups and 384 combinations of boarding and takeoff order across three aircraft | Simulated inbound unloading uses new arrivals for this service day. Reload drops transient cart positions. Check vehicle timing in CM |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | fe7fe79 adds single-action rows of glass, stone, oak and queue rails. Checked 4,480 rows across 32 terminals, blocked routes, adjoining belts, rotation, undo, cancellation and reload | The upper gallery offers glass rows. Inspect the preview and joins in CM |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 81c5cc7 preserves the current leg through platform edits. Tested braking, suspension, 72,000 edited frames and 60,000 steady frames on trams and subways | Check moving cars, countdown and doors on reconfigured lines in CM |
| M18 | 3f9bd68 reserves jobs and factory aircraft. Verified six specialist roles, simultaneous requests, cancellation, midnight, changes of operator and assembly through delivery | Active flights are transient. Check the dispatch panel in CM |
| M19 | a6af5db routes diners from upstairs counters to reserved seating in furnished gallery bays. Checked 64 lift and stair trips in all 32 halls, four seat headings, single payment, glass barriers and undo | The aisle must be clear. Inspect posture and spacing in CM |
| M13 | Release and full suite, 21 historical writers across 12 layouts, 36 timing samples, 32 hall comparisons and archive verification | MSB3277 remains. Offline timings exclude rendering |
| M14 | Backed up 0.6.25, verified five installed files, launched via Steam and confirmed the CM startup log for 0.6.53 with 328 selections | Startup only. No city loaded by the test operator. Routing, save and reload, frame rate, rendering, sound and mod interactions remain open |

## 0.6.52 offline checkpoints

[Results and timings](Review/Offline-0.6.52.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M05, M07, M11 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 3c716fe follows the selected ticket through changing gates, loading, final call, takeoff and settlement. Tested reordering, cancellation, overnight rebooking and 5,000 idle frames | Verify the panel and seat text in CM |
| M06 | b679afc assigns tracked residents to three aircraft on a shared runway. Verified balanced bookings, independent seats and bag tags, a removed bay, rebooking and credit at takeoff | Follow boarding and baggage carts at adjacent bays in CM |
| M07 | 8f3df41 counts bags on individual aircraft. 32979c4 assigns each waiting group to a single stand before dispatch. Tested 2,211 slices of passenger groups and 384 combinations of boarding and takeoff order across three aircraft | Simulated inbound unloading uses new arrivals for this service day. Reload drops transient cart positions. Check vehicle timing in CM |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | fe7fe79 adds single-action rows of glass, stone, oak and queue rails. Checked 4,480 rows across 32 terminals, blocked routes, adjoining belts, rotation, undo, cancellation and reload | The upper gallery offers glass rows. Inspect the preview and joins in CM |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 9d2bd9c adds intermediate platforms on sky trams and subways. Tested two to 42 stops, rotated placement, through loads, reverse trips, shared capacity, closures and restoration of assigned platforms on reload | Straight guideways. Check the controls, platform clearance and moving cars under M14 |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | edb761d lets ground-floor diners use individual seats on a shared bench. Verified all seven cushions at four headings, overflow, release and continuous movement from a food counter | Watch posture and crowd spacing. A saved diner resumes at the route junction |
| M13 | Reopened four glass panels and nine staged travelers. Full suite, 20 historical writers across 12 layouts, 36 timed runs and archive verification | MSB3277 remains. Offline timings exclude rendering. No game launch or installation |

## 0.6.51 offline checkpoints

[Results and timings](Review/Offline-0.6.51.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M07, M11, M19 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 0d7b9b0 adds a CM passenger list for the selected aircraft. Tested all three flights on one runway, selection expiry, an overnight passenger, one settlement and an idle day in CM-only mode | Check the flight panel and service day rollover |
| M06 | b679afc assigns tracked residents to three aircraft on a shared runway. Verified balanced bookings, independent seats and bag tags, a removed bay, rebooking and credit at takeoff | Follow boarding and baggage carts at adjacent bays in CM |
| M07 | deff730 releases the crew when a ramp is blocked, keeps equipment active at neighboring bays during repairs and skips unused cart runs. Tested all Terminal D maintenance positions, crew recovery, freight, inbound demand and empty cart routes | Check lane clearance and vehicle visibility. Aggregate bag demand is shared by runway |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | 2e7a0a6 moves or swaps tenants across both floors of a main terminal. Checked 1,760 pairs of units and their reverse moves, shopper and payment locks, restored furniture and reload | The two units must be in the same terminal. Check control layout and signs |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 9d2bd9c adds intermediate platforms on sky trams and subways. Tested two to 42 stops, rotated placement, through loads, reverse trips, shared capacity, closures and restoration of assigned platforms on reload | Straight guideways. Check the controls, platform clearance and moving cars under M14 |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | edb761d lets ground-floor diners use individual seats on a shared bench. Verified all seven cushions at four headings, overflow, release and continuous movement from a food counter | Watch posture and crowd spacing. A saved diner resumes at the route junction |
| M13 | Reopened a cross-floor swap and compared both tenants’ accounts. Full suite, 19 historical writers across 12 layouts, 36 timed runs and archive verification | MSB3277 remains. Offline stress timings exclude rendering. No game launch or installation |

## 0.6.50 offline checkpoints

[Results and timings](Review/Offline-0.6.50.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M05, M06 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 0d7b9b0 adds a CM passenger list for the selected aircraft. Tested all three flights on one runway, selection expiry, an overnight passenger, one settlement and an idle day in CM-only mode | Check the flight panel and service day rollover |
| M06 | b679afc assigns tracked residents to three aircraft on a shared runway. Verified balanced bookings, independent seats and bag tags, a removed bay, rebooking and credit at takeoff | Follow boarding and baggage carts at adjacent bays in CM |
| M07 | f101b30 uses one arrival ticket to assign the hall and belt for the passenger, bag and flight panel. Verified both floors, 320 queue positions and ten district sizes from one to 32 halls | Visual samples are bounded. Service reassignment can change the building |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | 0433043 lets players furnish empty ground-floor bays and guards against occupied refits and restoring invalid furniture layouts. Tested all 256 units in four orientations through vacancy, refit, undo and reload scenarios | Core structures and through routes are fixed. Check placement previews in M14 |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 9d2bd9c adds intermediate platforms on sky trams and subways. Tested two to 42 stops, rotated placement, through loads, reverse trips, shared capacity, closures and restoration of assigned platforms on reload | Straight guideways. Check the controls, platform clearance and moving cars under M14 |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | ad87caf shows the current PA call in the header across timetable pages. Verified 32 combinations across four languages, changed gates, district boundaries, closed service and reused flight numbers | Translations use phonetic approximations with synthetic English voices. Check timing, legibility, pronunciation and sound isolation under M14 |
| M13 | Restored two occupied bays with six tracked residents and reopened assigned tram and subway stops. Full suite, 18 historical writers across 11 layouts, 36 timed runs and archive checks | Existing MSB3277 warning. Offline stress timings exclude game rendering. No game launch or installation |

## 0.6.49 offline checkpoints

[Results and timings](Review/Offline-0.6.49.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M09, M17, M19 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | f101b30 uses one arrival ticket to assign the hall and belt for the passenger, bag and flight panel. Verified both floors, 320 queue positions and ten district sizes from one to 32 halls | Visual samples are bounded. Service reassignment can change the building |
| M09 | 4545362 routes new or displaced arrivals to available flights first. Verified 4,000 reassignments, 32,000 traffic slots, service interruptions, seat limits, district edits and recovery | CM chooses residents and destinations. Check native turnout and reassignment under M14 |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | 0433043 lets players furnish empty ground-floor bays and guards against occupied refits and restoring invalid furniture layouts. Tested all 256 units in four orientations through vacancy, refit, undo and reload scenarios | Core structures and through routes are fixed. Check placement previews in M14 |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 9d2bd9c adds intermediate platforms on sky trams and subways. Tested two to 42 stops, rotated placement, through loads, reverse trips, shared capacity, closures and restoration of assigned platforms on reload | Straight guideways. Check the controls, platform clearance and moving cars under M14 |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | ad87caf shows the current PA call in the header across timetable pages. Verified 32 combinations across four languages, changed gates, district boundaries, closed service and reused flight numbers | Translations use phonetic approximations with synthetic English voices. Check timing, legibility, pronunciation and sound isolation under M14 |
| M13 | Replayed a saved subway and tram with intermediate stops. Full suite, 17 historical writers across 11 layouts, 36 timed runs and archive checks | Existing MSB3277 warning. Offline stress timings exclude game rendering. No game launch or installation |

## 0.6.48 offline checkpoints

[Results and timings](Review/Offline-0.6.48.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M10 and M13. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | f101b30 uses one arrival ticket to assign the hall and belt for the passenger, bag and flight panel. Verified both floors, 320 queue positions and ten district sizes from one to 32 halls | Visual samples are bounded. Service reassignment can change the building |
| M09 | da47939 removes an old vehicle approach after it leaves the sensor. Replayed a later walk, an overpass and a transfer in 32,000 slots | CM owns agent IDs and trip destinations. Nearby traffic alone never proves a boarding |
| M10 | 20f5c15 counts ticket holders currently at terminal and underground counters. Verified kitchen wait, district boundaries, payment, closure, returning shoppers and pending receipts after reload | Counts exclude passers-by and aggregate demand. Historical orders and estimated costs are separate. Verify CM credits in M14 |
| M11 | 0433043 lets players furnish empty ground-floor bays and guards against occupied refits and restoring invalid furniture layouts. Tested all 256 units in four orientations through vacancy, refit, undo and reload scenarios | Core structures and through routes are fixed. Check placement previews in M14 |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 8376281 distributes rental demand across the service day. Verified capacities, even depot loads and waiting passengers from one to 2,790 requests | Local demand uses daily totals. CM assigns native vehicles |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | bfaac83 updates the visible TSA queue, officers, walking routes and lane signals for service limits. Tested 272 queue configurations, both signals and passenger continuity | Four waiting models per lane. Previously assigned residents can finish screening. Check sightlines and listen to PA and radio traffic in M14 |
| M13 | Verified 32 furnished catalog counts directly from exported meshes. Full suite, 16 historical writers across 11 layouts, 36 timed runs and archive checks | Existing MSB3277 warning. Offline stress timings exclude game rendering. No game launch or installation |

## 0.6.47 offline checkpoints

[Results and timings](Review/Offline-0.6.47.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M11, M13, M15 and M19. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | f101b30 uses one arrival ticket to assign the hall and belt for the passenger, bag and flight panel. Verified both floors, 320 queue positions and ten district sizes from one to 32 halls | Visual samples are bounded. Service reassignment can change the building |
| M09 | da47939 removes an old vehicle approach after it leaves the sensor. Replayed a later walk, an overpass and a transfer in 32,000 slots | CM owns agent IDs and trip destinations. Nearby traffic alone never proves a boarding |
| M10 | 865257b separates L1 and L2 pending purchases, daily orders, costs and fees. Verified closed tenants settle once and reset the next day | Costs are estimates. Compare native city credits |
| M11 | 0433043 lets players furnish empty ground-floor bays and guards against occupied refits and restoring invalid furniture layouts. Tested all 256 units in four orientations through vacancy, refit, undo and reload scenarios | Core structures and through routes are fixed. Check placement previews in M14 |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | 529dcdb gives 32 hubs separate check-in layouts and adjusts lane spacing. Verified 192 islands with staff, 128 screening approaches, both claim routes per hub and updated floor plans | These are game-scale designs with shared ports and circulation. Inspect the actual camera views in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 8376281 distributes rental demand across the service day. Verified capacities, even depot loads and waiting passengers from one to 2,790 requests | Local demand uses daily totals. CM assigns native vehicles |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | bfaac83 updates the visible TSA queue, officers, walking routes and lane signals for service limits. Tested 272 queue configurations, both signals and passenger continuity | Four waiting models per lane. Previously assigned residents can finish screening. Check sightlines and listen to PA and radio traffic in M14 |
| M13 | Verified 32 furnished catalog counts directly from exported meshes. Full suite, 15 historical writers across 11 layouts, 36 timed runs and archive checks | Existing MSB3277 warning. Offline stress timings exclude game rendering. No game launch or installation |

## 0.6.46 offline checkpoints

[Results and timings](Review/Offline-0.6.46.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after changes to M04, M07, M11, M13 and M15. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | e98d835 lets step-free shoppers and the player share the gallery lift. Tested four simultaneous visitors per hall, mid-ride reload, a deleted occupant, door timing, one payment per ticket and fitted paths on both levels | Inspect cabin, queue and camera timing in M14 |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | f101b30 uses one arrival ticket to assign the hall and belt for the passenger, bag and flight panel. Verified both floors, 320 queue positions and ten district sizes from one to 32 halls | Visual samples are bounded. Service reassignment can change the building |
| M09 | da47939 removes an old vehicle approach after it leaves the sensor. Replayed a later walk, an overpass and a transfer in 32,000 slots | CM owns agent IDs and trip destinations. Nearby traffic alone never proves a boarding |
| M10 | 865257b separates L1 and L2 pending purchases, daily orders, costs and fees. Verified closed tenants settle once and reset the next day | Costs are estimates. Compare native city credits |
| M11 | fa6231b opens Walk L2 / Belt 02 beside the upper belt from the gallery editor. Probed every furnished start, verified 192 passenger paths and updated all 32 plans in the atlas | Editing is limited to supported areas. Inspect camera clearance and overlays |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | d68056e connects the second staffed arrivals hall to the gate stair, moving carousel, transport desks and gallery. Verified both arrival routes and a level walk from the gallery lift to Belt 02 in all 32 hubs | Check-in and screening still share a basic arrangement. Check lighting, staff and slat movement in M14 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 8376281 distributes rental demand across the service day. Verified capacities, even depot loads and waiting passengers from one to 2,790 requests | Local demand uses daily totals. CM assigns native vehicles |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | e3a8d3b rotates PA and radio call priority independently. Checked changing rosters from one to 107 sources | Listen for interruptions, mixing and underground isolation |
| M13 | Defer the second mesh until the player opens a cutaway. Verified interior index ranges in 32 designs. Placing all 32 closed builds 11,694,224 main mesh triangles versus 19,782,004 previously. Full suite, 14 historical writers across 11 layouts, 36 timed runs and archive checks | Opening every design brings the total to 21,506,420 triangles. Counts exclude separate fixtures, actors and vehicles. MSB3277 remains. CM stayed closed |

## 0.6.45 offline checkpoints

[Results and timings](Review/Offline-0.6.45.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

This build retests all 14 workstreams after the M04 and M11 changes. Commit IDs point to the implementation tested. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | eeaa4d4 adds a two-way player lift and indexes upstairs shop walls during walkthroughs. Checked both approaches and door interlocks in all 32 hubs. 1130516 follows a shopper upstairs, through purchase and reload, then back to check-in in each of the 32 hubs. An empty gallery falls back to lobby shops | The new lift serves the player. Simulated shoppers use the stairs or keep to step-free routes on L1 and underground |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | ec2b3ea resumes a stalled cart only with a matching tag and before the service cutoff. Tested six times, replacement bays and missing tags | Observe loading, boarding and tug alignment |
| M09 | da47939 removes an old vehicle approach after it leaves the sensor. Replayed a later walk, an overpass and a transfer in 32,000 slots | CM owns agent IDs and trip destinations. Nearby traffic alone never proves a boarding |
| M10 | 865257b separates L1 and L2 pending purchases, daily orders, costs and fees. Verified closed tenants settle once and reset the next day | Costs are estimates. Compare native city credits |
| M11 | be9339c marks the lift on both editor levels and in all 32 hub plans. 7892cd0 draws gallery routes in the editor and atlas. d89e662 opens empty units to furniture, protects tenants on undo and checks 3,840 combinations across 96 bays | Editing is restricted to supported floor areas. Inspect overlay visibility and camera clearance |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | fc92e3f adds three editable units per hub, a glazed gallery overlooking check-in and floor directory entries. Probed 384 gallery routes and checked 352 bay entrances | The 32 halls share circulation and screening geometry. Arrival lounges are mezzanines, with baggage claim on L1 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 8376281 distributes rental demand across the service day. Verified capacities, even depot loads and waiting passengers from one to 2,790 requests | Local demand uses daily totals. CM assigns native vehicles |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | e3a8d3b rotates PA and radio call priority independently. Checked changing rosters from one to 107 sources | Listen for interruptions, mixing and underground isolation |
| M13 | Release assembly, combined simulation, 13 historical writers including occupied and vacant v28 gallery units, 36 measured runs, gallery links and archive verification | Existing System.IO.Compression warning MSB3277. No game launch or installation |

## 0.6.44 offline checkpoints

[Results and timings](Review/Offline-0.6.44.txt) · [Floor plans](FloorAtlas.svg) · [Per-commit checks](Progress.md)

All 14 workstreams received changes and offline checks. The tests use simulated CM traffic callbacks, clocks and ledger events. They establish the outcomes below within the test fixtures. M14 remains deferred.

| ID | Implementation and offline check | Limits or live check |
| --- | --- | --- |
| M03 | 6ce3df1 keeps queues together up to the fork, including unequal segment counts on a rebuilt walkway. Tested elevated crossings, forks and lifts | Watch moving crowds on shared approaches |
| M04 | 1130516 follows a shopper upstairs, through purchase and reload, then back to check-in in each of the 32 hubs. An empty gallery falls back to lobby shops | The new gallery uses stairs. Step-free shoppers use L1 or accessible underground routes |
| M05 | 29a3870 retains the first boarding pass across changes to aircraft, carrier, gate and destination. Verified the remaining seat numbers and cancellation | Check live board and ticket timing |
| M06 | 8bfac59 checks wing clearance where sloped taxi routes converge between endpoints at 72 headings in both directions | Check actual aircraft placement at pavement joins |
| M07 | ec2b3ea resumes a stalled cart only with a matching tag and before the service cutoff. Tested six times, replacement bays and missing tags | Observe loading, boarding and tug alignment |
| M09 | da47939 removes an old vehicle approach after it leaves the sensor. Replayed a later walk, an overpass and a transfer in 32,000 slots | CM owns agent IDs and trip destinations. Nearby traffic alone never proves a boarding |
| M10 | 865257b separates L1 and L2 pending purchases, daily orders, costs and fees. Verified closed tenants settle once and reset the next day | Costs are estimates. Compare native city credits |
| M11 | 7892cd0 draws gallery routes in the editor and atlas. d89e662 opens empty units to furniture, protects tenants on undo and checks 3,840 combinations across 96 bays | Editing is restricted to supported floor areas. Inspect overlay visibility and camera clearance |
| M12 | 1655815 frees the responder during tow legs. Checked simultaneous repairs on both sides of the workshop interval | Check tug and crew timing |
| M15 | fc92e3f adds three editable units per hub, a glazed gallery overlooking check-in and floor directory entries. Probed 384 gallery routes and checked 352 bay entrances | The 32 halls share circulation and screening geometry. Arrival lounges are mezzanines, with baggage claim on L1 |
| M16 | 72dc378 holds late snowfall departures for treatment after ramp clearance. Checked thaw, replacement aircraft and repeat suppression | Weather is simulated. Check live truck and spray effects |
| M17 | 8376281 distributes rental demand across the service day. Verified capacities, even depot loads and waiting passengers from one to 2,790 requests | Local demand uses daily totals. CM assigns native vehicles |
| M18 | 1b77fee preserves specialist aircraft selection per district through save and reload. Tested removal, explicit automatic selection and invalid records | Verify the panel after loading a live district |
| M19 | e3a8d3b rotates PA and radio call priority independently. Checked changing rosters from one to 107 sources | Listen for interruptions, mixing and underground isolation |
| M13 | Release assembly, combined simulation, 12 historical writers, 36 measured runs, gallery links and archive verification | Existing System.IO.Compression warning MSB3277. No game launch or installation |

## 0.6.43 offline checkpoints

[Results and timings](Review/Offline-0.6.43.txt) · [Per-commit checks](Progress.md)

All 14 workstreams changed since 0.6.42. The tests cover the cases listed here. Offline fixtures use simulated CM traffic and time. They cannot establish live compatibility. M14 stays deferred.

| ID | Implementation and offline check | Limits or next live check |
| --- | --- | --- |
| M03 | 14f02b9 keeps the queue behind a passenger waiting for an occupied lift and restarts it in order | Watch opposing travelers and boarding queues |
| M04 | 5f60ccc uses separate terminal escalator lanes, books both halves of the shaft and falls back to a lift. Checked 34 terminals at 50 Hz and all 32 fitted hub routes | Watch the cut between the hall and the underground camera. Even tickets require step-free routes |
| M05 | e952807 protects published freight and empty flight assignments from overrides. Cancellation releases them without a seat block | Compare flight boards at the moment of release |
| M06 | 3fa141e prevents a new diversion from bypassing an earlier conflicting request. Independent routes stay available | Check aircraft separation on live crossings |
| M07 | 84bafa1 pauses newer turnarounds first on depot loss. Verified priority under reversed requests and district changes | Inspect paused ramp teams and equipment |
| M09 | d9e5e38 invalidates employee evidence when a job disappears outside the sensor grid. Verified a fresh observation after rehire | CM owns job assignments, agent identities and destinations |
| M10 | 75569c8 drops stale shopping paths and keeps paid receipts across refits and reloads. Replayed replacements at all hubs | Temporary underground visits resume at the check-in fork. Compare actual city credits |
| M11 | 1ada9fa traces 14 amenity types in four orientations with blockage and undo. Probed 29 default amenity doors and 2,048 shop paths | Review markings and model clearance in CM. Editing is limited to supported zones |
| M12 | 98a9ac3 protects committed diversions before inspections, then blocks new conflicting movements, including crossing plows | Observe simultaneous airport responders |
| M15 | 0e2a385 makes the L1 information sign list current fitted facilities, floor and access status across 32 hubs | Check notification readability. The terminals retain shared circulation geometry |
| M16 | ee58123 drives staggered plows along the snow bands, preserves rubber and clears trucks before release | Simulated weather and compressed service times. Check wheel contact and scene scale |
| M17 | 6397f41 reroutes transfer demand through a second interchange when the shortest line fills | Capacity represents simulated riders. CM chooses native trips |
| M18 | 81d7796 keeps a selected mission aircraft per district. If unavailable, no substitute flies without switching to automatic | Manual selections last for this session. Check live panel refresh |
| M19 | 1276639 retries radio calls until the phase changes and clears boarding group state on each new flight | Listen for overlap and check the indoor sound boundary |
| M13 | Release, combined scenario replay, 11 historical writers, 36 performance runs, gallery checks and ZIP verification | System.IO.Compression warning MSB3277 remains. No game launch or installation |

## 0.6.42 offline checkpoints

[Results and measurements](Review/Offline-0.6.42.txt) · [Individual checks](Progress.md)

All 14 workstreams received code changes. The results below cover the offline fixtures and the released model data. M14 remains deferred. Use a copy of a city with the v26 save format.

| ID | Implementation and tests | Remaining limits and M14 checks |
| --- | --- | --- |
| M03 | 9610f0b checks the original shaft on a gate change, opposing traffic and release on return to the fork | Inspect queues. A demolished floor still returns travelers to the screened hall |
| M04 | 47e627d matches the escalator tread speed and cabin door cycle on both decks. Replayed at 50 Hz in both directions and four orientations | Verify the first-person ride, transitions and underground masking |
| M05 | 059f20f retains the flight, destination, stand and aircraft through climb-out, including an empty cargo movement | Compare the live board and manifest |
| M06 | 3127213 preserves taxi progress and phase times when inbound or outbound route lengths change. Three asymmetric cycles sampled at 30 Hz | Inspect edited pavement alignment and separation |
| M07 | c0b2879 checks the bag tag on the current cart and bay at boarding. A replacement aircraft must reload the sorted bag | Inspect physical handoff and clearance |
| M09 | 22ba51b rejects a false door crossing across a native clock reset and accepts a fresh crossing in the 32,000-slot fixture | CM owns trip choice. Verify actual job, agent and callback behavior |
| M10 | 01285d4 queues underground kitchen orders to preparation capacity and charges once after service | Compare with live treasury entries |
| M11 | 418c9ad traces the same cached passenger paths in the editor and flags blocked access. Tested moving a vendor, blocking and reopening counters and portals. The subsequent fitted-scene replay added the real bay and furnishing meshes to the collision index and found zero blocked routes | Check overlay contrast. Editing stays in [supported rooms](BuildingAccess.md) |
| M12 | 7cd6412 handles standalone emergencies, blocked inspections and automatic release after disconnection | Inspect rescue dispatch in the city. Response is airport-local |
| M15 | 1a0f4c4 equips all 32 new hubs with both staffed desk types. Tested 256 approaches to 64 desks and 2,048 shop routes. [Floor atlas](FloorAtlas.svg) | Shared circulation and structural geometry remain. Existing interiors are preserved |
| M16 | 83d1600 adds repairs and deicing during classic turnarounds, with automatic release before roll | Classic flights turn at the runway end. Weather is simulated. Observe effects in CM |
| M17 | 1737ab3 logs scheduled parking exits, lost spaces and refusals by ticket, with no duplicate charge | Parking estimates are local. Daily dispositions reset on settlement or load |
| M18 | d97abc4 adds presidential escort handoffs and recognizes attached aircraft. 8dbffaa tries other parked aircraft in automatic mode and honors explicit selection | Inspect launch positions and convoy clearance for placed assets |
| M19 | dcf48fc follows actual flight status for radio and boarding calls. 0e7283f checks 1,088 storefront approaches. f51b36f scopes indoor announcements to the active district | Verify audio mix, phonetic translations and lighting |
| M13 | Ten historical writer checks from v11 through v26, damaged records, teardown, archive and paired comparisons with f5f5483 | Existing compression warning. M14 requires separate approval to open CM |

## 0.6.41 offline checkpoints

[Results and measurements](Review/Offline-0.6.41.txt) · [Checkpoints](Progress.md)

All 14 workstreams were exercised again. The table distinguishes new fixes from regression coverage. Passing a simulation does not establish behavior inside CM. Save a separate city copy before writing v26.

| ID | Evidence | Remaining limits and M14 checks |
| --- | --- | --- |
| M03 | d0ae7ac checks occupied sky tunnel removal, rebuilding and an unchanged route | Loss of the floor sends travelers to the screened hall. Inspect the transition and queue spacing |
| M04 | Both decks, lifts, escalators, blocked paths, removals and 17 paired terminal tours reran | Check camera, audio restoration and masking |
| M05 | 1e539ae holds a loaded flight for three daily updates before a single departure credit | Compare the live board and manifest at takeoff |
| M06 | cd32596 retains aircraft type with a loaded cabin. Crossings, independent bays and holds reran | Older saves lack a cabin type. Observe simultaneous movements and fleet changes |
| M07 | ec83b58 reassigns a boarded passenger with a sorted bag after runway removal. 599 equipment combinations reran | Check ramp clearance and bag handoff |
| M09 | 566dcfc follows an identified CM rail to bus to sidewalk transfer within one sweep across 32,000 fixture slots | CM chooses trips. Verify actual callback cadence, jobs and household handoffs |
| M10 | Both mall decks, upstairs retail, 64 vendors, refits, receipt and single payment tests reran | Verify the city treasury against the ledger |
| M11 | 1e25c02 tests 236 approaches to 59 staffed desks including busy desks and mid-service reloads | Standard lanes handle overflow. Editing stays within the [supported rooms](BuildingAccess.md) |
| M12 | Alternate landings, controls, inspections, blocked services and recovery reran | Local response only. Check live aircraft separation |
| M15 | All 32 [hub plans](FloorAtlas.svg), both base halls and 256 gallery bays reran | Shared routing cores and fixed structural geometry remain. Inspect lighting and staff |
| M16 | Fleet, control surfaces, cargo, winter service and taxi joins reran | Visual effects and simulated weather need live review |
| M17 | 26e7387 records cars before boarding. 9e88e10 records missed final calls for travelers still in a road queue | Road delay is estimated. CM parking, rideshare operators and trip choice are external |
| M18 | Eight programs, equipment loss, recovery and payment checks reran | Local drills cannot suppress city fires. Inspect specialist movements |
| M19 | Announcements, display languages, 32,000 companion poses and staff checks reran | Non-English calls use phonetic approximations. Listen for timing and pronunciation |
| M13 | Nine historical migrations including a loaded v25 ticket, damaged records, teardown, build, archive and comparison against 5af4271 | Existing compression assembly warning. M14 deferred, CM closed |

## 0.6.40 offline checkpoints

[Offline report](Review/Offline-0.6.40.txt) · [Per-commit ledger](Progress.md)

The current build reruns the offline scenarios for all 14 workstreams. A pass applies to the tested cases. Earlier checkpoint tables below describe those builds. Keep a copy of the city before using layout v25. Concession records remain v3.

| ID | Current offline evidence | Scope and M14 checks |
| --- | --- | --- |
| M03 | 222a71c checks 2,048 shop routes, both gate sides and lift approaches. Earlier walking and mobile stair checks also reran | Observe passengers at edited joins, stairs and doors |
| M04 | 17 hall pairs, two-way vertical transfers, blocked paths, removal and lift detours | Camera, ambient sound restoration and surface masking |
| M05 | Departure identity, window and override replay, 45 cabin sellouts, nine freighter exclusions | Simultaneous board and ticket updates |
| M06 | 47ec2d5 retains all three presets, grass and water strips in the crossing locks even without taxi pins. Five cases keep two parallel runways independent | Verify separation at user-built crossings and during holds |
| M07 | Baggage, turnaround, road and 599 equipment combinations rerun | Forward hold position is estimated. Check vehicle and crew alignment |
| M09 | 32,000 simulated activity slots including stale IDs and curb handoffs | CM owns destination choice, employment and return trips. Anonymous vehicles issue no tickets |
| M10 | 64 vendors, 2,048 assignments, closures, refits, settlement and reload | Reconcile with the live CM treasury |
| M11 | 0e985f0 and 222a71c add editable staffed equipment and test both old and new galleries. [Building survey](BuildingAccess.md) covers 102 models. [Floor atlas](FloorAtlas.svg) covers 34 main halls | Player edits stay inside supported zones. Core routing and load-bearing geometry remain fixed. Review selection and lighting |
| M12 | Diversions, technical stops, inspection queues, cancellations and emergency recovery rerun | Actual city emergency services remain external |
| M15 | 9abf220 fits 32 individual layouts. All 256 bay approaches remain open. 29 hubs accept both new stations, IND an extra counter, BUF and CDG their existing service core | Adaptations share check-in and claim routing. Inspect first-person views, upper galleries, revolving exits and staff |
| M16 | 58bfc02 covers two more side loaders and wet pavement. e6b8e5a adds the BelugaXL visor and roller bridge. Nine freight types, 1,335 moving controls, 160 exhaust outlets and all 68 GLBs tested | Weather is simulated. Inspect reflections, spray, plowing and loader clearances |
| M17 | 853dfff schedules curb vehicles and 16-seat rental departures, with congestion, capacity, closure and two-deck tests | Local vehicle and shuttle movements use modeled demand. CM does not identify ride providers |
| M18 | dd53a9a, d25bb64 and 6d22af2 add three aircraft, grass and marine fields, four facilities, production and firefighting drills. Eight contract replays include service removal and restoration | Drills are local. No city fire suppression. Inspect water effects, flight clearances and aircraft movements |
| M19 | cd29c27 adds technician shifts, tool carts and 7,680 path samples. Family, seating, retail, sounds and flight board checks rerun | French, Spanish and Dutch calls use phonetic approximations with an English voice. Check pronunciation, spatial audio and CM poses |
| M13 | e5bccd2 reuses adjacent manifest blocks. Eight historical layouts migrated through v25. See the report for the 36 timed runs, archive hash and gallery checks | M14 remains deferred. No game launch, install or save edits |

## 0.6.39 offline checkpoints

[Offline report](Review/Offline-0.6.39.txt) · [Progress ledger](Progress.md)

Layout v24 saves snow depth and active plowing. Concessions remain v3. Keep a separate city copy. Older builds cannot open the new layout.

| ID | Evidence | Remaining work |
| --- | --- | --- |
| M03 | 42f177d checks 1,024 shop paths including refits. ad3d391 holds the queue ahead of mobile stairs and checks all 54 sill transitions at 30 Hz | M14 rendered gate seams and geometry on player builds |
| M04 | e9808bd reroutes around busy shafts and landings. Both entrances in 17 pairs each reach 64 step-free stores | M14 camera, underground visibility, elevators and audio isolation |
| M05 / M06 | Departure manifests, overrides, crossing locks, runway circuits and arrival spacing rerun | M14 real traffic |
| M07 | 56ae7c6 samples 599 combinations of vehicle, pad and aircraft. The forward hold position is estimated from the sill | M14 equipment clearance and baggage timing |
| M09 / M10 | Identity, transit, receipt and revenue replays repeated | M14 actual city requests and budget |
| M11 | dfbe519 checks operational capacity from fixture approaches. Screen or portal obstruction now removes the bonus until cleared | More editable staffed stations and updated interior views |
| M12 | 595e7cf joins diversions to an alternate runway through 72 continuous trajectories with different heights and headings | M14 observe aircraft in the turn and during recovery |
| M15 | 51a8578 fits rotating two-wing transport exits, with sensors, fixed spindle and 960 lane probes | Expand distinct staffed floor plans and amenities |
| M16 | 31d937c preserves plow progress across reload and rejects impossible depths | Additional pavement and airframe coverage, M14 snow and wet surfaces |
| M17 | 18120b9 schedules 3,000 modeled pickup requests at three traffic loads, including overflow, and adds a paged register | Physical curb traffic and rental shuttle operations. CM supplies no taxi operator identity |
| M18 | c214149 adds fixed-wing circuits and requires a working rental desk or delivery center for program credit on a returned trainer or test flight | Water flights and docks, specialist vehicles and aircraft, production pipeline |
| M19 | e6894a0 reserves gallery seating after a meal receipt and returns the passenger to the same queue | Additional shifts, M14 seated rig checks and listening tests |

## 0.6.38 offline checkpoints

[Offline report](Review/Offline-0.6.38.txt) · [Progress ledger](Progress.md)

The table separates outstanding development from live verification. A pass covers the automated scenarios listed here and in earlier releases. It does not certify a player-built city.

| ID | Latest verified change | Outstanding development or coverage | M14 live check |
| --- | --- | --- | --- |
| M03 | 61fbd32 opens the transfer divider. The shell sweep covers 256 gate and 128 elevator approaches including the car | Extend coverage to every player-edited bridge and mobile stair combination | Passenger continuity and clearances |
| M04 | a952dfa follows one curb ticket through both mall levels, a sale, TSA, baggage, an arrival conflict and settlement | Extend path checks to more accessible transfer layouts | Elevator motion, sound isolation, camera and tree masking |
| M05 | a9ce567 keeps booked flight information and counts on the published leg after equipment changes | Offline manifest and override checks passed | Player controls and simultaneous board changes |
| M06 | 40acf34 spaces simultaneous holds around the shared fix and keeps independent approaches open | Offline crossing, queue and approach checks passed | Separation, photo holds and loop transitions |
| M07 | 217bf1f aligns equipment returning from the staging area at 24 headings | Check every airframe and service vehicle pairing | Cart and cargo transfer timing |
| M09 | 4a82029 deduplicates anonymous road and rail samples, which cannot create tickets | Fixture identity and stale-slot checks passed. CM controls hiring and return trips | Real household and employee callbacks |
| M10 | 1c197c2 sends shoppers around planters and chairs. All 512 default approaches pass | Offline receipt and geometry checks passed | Compare the actual treasury and report during refits |
| M11 | 6894867 excludes built-in furniture, dividers and supports. [Walking survey](BuildingAccess.md) now covers 98 models plus 34 main halls separately | Editable operational zones and more room-level coverage | Preview, picking, clearance and lighting |
| M12 | 242a8de retries diversions after a competing arrival | Link the off-map departure and technical approach visually | Emergency dispatch and runway reopening |
| M15 | 754853d and 04b1bd8 open a chapel aisle and play entrance, verify 24 amenity walks and preserve the step-free route | Airport-specific staffed floor layouts, editable equipment, revolving doors and amenity inventory | Fit-out clearance and lighting |
| M16 | 25e5d3e limits local snow and deicing crews independently | Snow depth remains transient. Additional pavement and aircraft coverage | Verify wet, snow, wheel effects and livery rendering |
| M17 | 441ff1f reserves parallel shuttle capacity across transfers to rail | Provider-specific services and individual vehicle assignment beyond current parking and transit accounts | Platforms and native traffic |
| M18 | 2c454be adds eight staffed facilities, one per program, including four express sorting bays of capacity | Dedicated aircraft, docks, water flight, motorcades, rental and production operations remain | Specialist operations alongside ordinary traffic |
| M19 | 4324b4a pairs ticketed arrivals on the step-free route and tests 32,000 poses | Child rigs require compatible CM models. Adult fallback, additional staff and seated behavior remain | Listen to announcements and verify actors, lighting and displays |

## 0.6.37 offline checkpoints

[Offline report](Review/Offline-0.6.37.txt) · [Progress ledger](Progress.md)

| ID | Verified change | Open work or live check |
| --- | --- | --- |
| M03 | 1335d17 replays the broken sky tunnel, fenced baggage road, reroute and single receipt from curb to departure | Test actual corridor geometry around side doors and fixed partitions |
| M04 | 759f2a4 arbitrates the lift cabin between shoppers and the player | Test interrupted visits, step-free landings, camera and sound isolation |
| M05 | c40171a limits all 54 cabins and excludes freighters from booking | Verify manifests across schedule and equipment changes |
| M06 | 9024f75 and 0dcad1f reserve crossing strips for classic and prefab traffic | Check live separation, including multi-bay routes after edits |
| M07 | 2a109b3 locks intersecting roads, depot spurs and service approaches | Verify physical baggage handoff and vehicles under live edits |
| M09 | f2c3132 resolves reordered native seats and long approaches against a 32,000-slot fixture | Native hiring, travel and return destinations belong to CM. Verify real callbacks |
| M10 | 998e6b7 adds landside visits and rejects new sales in blocked outlets | Observe CM treasury postings and daily reports |
| M11 | 07c8c93 adds ten furnishings above the arrivals hall, including independent move, rotation, delete and undo | Extend editable operational areas. Inspect camera picking |
| M12 | d042308 recovers a diverted aircraft at an unused local strip, with movement and wear accounting | The turn off map and return on final are separate. Verify clearance live |
| M15 | 10cafd8 adds upper floor boards and transport desk interaction across all hubs | More airport-specific floors, editable staffed areas and amenity coverage |
| M16 | f09eabd adds snow depth, clearance windows and windward classic approaches | Depth is transient. Inspect visual weather effects and live turns |
| M17 | 8f5da97 adds curb delays to car and bus handoffs | Provider identity and real city trips remain CM-owned. Further landside routing |
| M18 | 25ac4a6 ties payment to a specific mission from dispatch through completion, tested for all eight programs | Dedicated specialist assets, water operations and mission routes |
| M19 | ca02669 adds scheduled cleaning and spatial equipment effects | Staff behavior, passenger groups and live audio review |
| M13 | Tested 0.6.31 through 0.6.36 save fixtures against layout v23 | M14 remains deferred |

## 0.6.36 offline checkpoints

[Offline verification](Review/Offline-0.6.36.txt) · [Activity across 310 designs](Activity.md)

| ID | Verified change | Remaining work |
| --- | --- | --- |
| M05 | 5d73aca assigns seats at pushback and confirms them on climb across midnight or reordered departures | Transient reservations return to the gate on reload. Check contract changes mid-flight |
| M06 | 6cf7b61 compares the swept paths of independent taxiways and pushbacks | Whole-route locking. Check stand clearance and ungated classic movements |
| M07 | 4525f78 drives ramp vehicles from depot to staging and back with road reservations | Local fallback for unreachable staging points. Review turns and fence clearance |
| M11 | 80adba9 repairs the activity survey and adds ten side-zone furnishings including modular walls | Scales and service counters are decorative. Extend editable service zones |
| M12 | ae8f2d3 dispatches tugs to compatible hangars and reverses after repairs | Straight maintenance lanes only. Alternate landings remain open |
| M16 | 0514c6a and cd51466 add persistent registrations, seven paint choices and adjustable curves | Original airline titles remain. Verify materials, weather and turn clearances |
| M13 | Historical layouts v11, v16, v18, v19 and v21 migrate to v22. Ledger v3 retained | M14 remains deferred |

M03, M04, M09, M10, M15, M17, M18 and M19 carry forward their 0.6.35 scope. All earlier open items remain tracked unless explicitly resolved.

## 0.6.35 offline checkpoints

[Verification](Review/Offline-0.6.35.txt) · [Walking survey](BuildingAccess.md) · [Main hall routes](FloorAtlas.svg)

| ID | Verified change | Remaining work |
| --- | --- | --- |
| M03 | a780cfc and 73818ee bind stairs to 54 generated boarding positions | Legacy cabin fits use estimates. Check passenger and vehicle clearance on edited aprons |
| M04 | d477b13 allows simultaneous visits from separate halls, reserving both legs of each trip | Ambient riders and the walking camera share cabins with tracked visitors. Check conflicts and sound transitions |
| M05 | ddae575 allocates simulated passengers to actual departure records and retains seat receipts | Daily allocation happens after departures. Timed manifests before pushback remain open |
| M06 | b149052 gives extra aircraft their own board entry, selection and hold | Secondary aircraft inherit route contracts. Check edited taxiway clearances |
| M07 | c2b79f6 adds wheeled cargo loaders with a transfer interlock | Transfers at the stand still need end-to-end haulage across the apron |
| M09 | 5b484cd separates commute modes and deduplicates identified curb arrivals | CM controls hiring, native trips, destinations and return journeys. Verify callbacks in M14 |
| M10 | 26f0235 preserves unsettled orders after demolition and adds pending sale totals | Verify native budget credit and reports during live edits |
| M11 | 47ef130 removes partitions blocking three links and surveys 90 buildings plus 34 main floors | A reachable floor sample cannot prove access to each room. Additional furniture and structural editing remain |
| M12 | 39fb1eb allocates rescue bays to airborne incidents first and reports overflow repairs | Alternate landings and towing to hangars are outstanding |
| M15 | 4da47e5 adds upper arrival galleries, stairs and accessible ground bypasses in all 32 hubs | Separate upper drop-offs, more editable amenities and dedicated floor services |
| M16 | 23975c9 animates six freighter hatches, roller beds and pallets | Per-airframe livery controls, curve editing and hangar recovery |
| M17 | 6a9e13e clears stale reservations when the last airport site closes | Native provider identity and routing remain with CM. Improve road and interchange modeling |
| M18 | 7ddabaf adds four freight partners, warehouse sorting and dispatch limits | Full specialist buildings, mission routes, water operations and road transfers |
| M19 | 70b1591 adds bilingual and disruption announcements | Non-English speech uses phonetic approximations. Review audio and expand staff duties |
| M13 | Offline release checks for layout v21 and concession ledger v3 | Live verification remains deferred under M14 |

Earlier open items carry forward unless explicitly resolved above.

## 0.6.34 offline checkpoints

[Verification and measurements](Review/Offline-0.6.34.txt) · [Checkpoint history](Progress.md)

| ID | Tested changes | Open scope |
| --- | --- | --- |
| M04 | 0677c66 routes tracked visitors between 34 halls and either deck, with an accessible return | Concurrent detours per district and real crowd overlap |
| M10 | 0cdba0b preserves individual mall receipts after disconnect, removal and ledger reload | Budget callback verification in CM |
| M07 | 5527ae0 and 66c6142 dispatch remote teams, including shared service roads and exclusive crew routes | Other vehicles use local stand routes. Cargo handoff remains open |
| M03 | 228571d moves passengers up deployed remote stairs before departure | Aircraft-specific doorway alignment |
| M17 | f50d132 records individual parking stays and designates pickup and staff areas | Provider split is simulated. CM controls native traffic |
| M13 | Layout v19, concession ledger v3 and historical migration checks | Use a copy of your city. M14 remains deferred |

Earlier open items carry forward unless resolved above.

## 0.6.33 offline checkpoints

[Offline verification](Review/Offline-0.6.33.txt) · [Main-level floor atlas](FloorAtlas.svg) · [Details of each delivery](Progress.md)

| ID | Tested changes | Open scope |
| --- | --- | --- |
| M03 | 9fe9ca5 separates shared-door queues and updates bridge targets | Obstacle clearance and remote stand transport |
| M04 | 0e977ee preserves lift motion and restores a safe landing after removal | Route individual residents through both concourse decks |
| M05 | 09c4e4b and 1cd06c4 add operating windows and a spare-seat pool across modular departures | Individual assignments for generated traffic and classic timetable estimates |
| M06 | 9815b1f and 991478b add up to three rotations, protect shared spacing and isolate diversions | Additional named manifests and physical clearance review |
| M07 | eaa7a63 assigns bags to finite carts and unloads in dispatch order | Dedicated service roads and cargo door handoff |
| M09 | a79fd92 and cc408ce separate observed worker commutes and expire retired identities | CM retains trip destinations and return journeys |
| M10 | 6c7249e and 1cf5049 route shoppers to relocated stores and require reachable underground doors | Tracked underground purchases and live budget reconciliation |
| M11 | 20327a4 and d0456d7 add fixture relocation, undo and 34 floor schematics | Remaining fixed equipment and access audit beyond the main halls |
| M12 | e6d942f adds emergency arrivals, local response and inspection clearance | On-map alternate landings and towing |
| M15 | 519f8eb adds observation decks, steps and rail collisions | Independent arrival stories and per-building detail |
| M16 | ef831ce and c4c09e6 add wheel effects and optional seasonal forecasts | Interactive curve editing, liveries and repairs |
| M17 | 1800d0a exposes endpoint assignment and interchanges | Per-vehicle reconciliation and curb zones |
| M18 | babfb7c matches specialist fleets and fallback aircraft | Dedicated facilities, water operations and mission routes |
| M19 | ab5d480 adds two-station food preparation and animated counter staff | Localized speech, additional staff duties and audio review |

M13 checks layouts v11 and v16 against the current v18 writer. M14 needs a separately authorized live session.

## 0.6.32 offline checkpoints

[Verification report and measurements](Review/Offline-0.6.32.txt) · [Delivery log](Progress.md)

| Milestone | Changes and revisions | Remaining scope |
| --- | --- | --- |
| M03 | Elevated paths, backtracking and gate lifts (c92afce, b8eae75) | Obstacle sweeps, side doors and remote stands |
| M04 | Lift door and escalator capacity for commuters (5e4fa53) | Route actual ticket holders through both floors and verify accessibility |
| M05 | Configurable service intervals and automatic agreements (c092bc8, ebaafe9) | Calendar departures and unified seat counts |
| M06 | Taxi queues, holding, shared strip locks and special flights (b4297cb, cc0d47f) | Concurrent scheduled services per runway and live separation |
| M07 | Ramp detours and departure interlocks (4a3ec8a, e9e423e) | Dedicated service road network and physical bag handling |
| M08 | Shared claim capacity and cancellation recovery (fadc1c6, a578ead) | Ticket simulation passed. See M09 for city trips |
| M09 | Two observed modes at doors with height filtering (ba15e14) | CM destinations, native return trips and staff commutes |
| M10 | Airside purchase detours, tenant estimates and day-end settlement (d315681, 59d2b86, a9e140b) | Custom and underground routes, budget verification in CM |
| M11 | Adjustable processing capacity from placed equipment (928c443) | Independent queues and remaining fixed furnishings |
| M12 | Maintenance cycles and off-map diversions (605105b, 326c26b) | Alternate airport landings, rescue and towing |
| M13 | Save extension tests and district stress scenario (75b387f), release archive and baseline comparison | Live city migration, optional mod interactions and Unity resource teardown under M14 |
| M15 | Inlays and ceiling art for all 32 hubs (4507701) | Separate floors, observation decks and amenity reachability |
| M16 | Pavement effects and rubber wear (c6c43a2) | Automatic weather, curve editing and live wheel effects |
| M17 | Paid parking stays, capacity and overflow (7d61a5a) | Individual vehicle trips, pickups and transit networks |
| M18 | Movement eligibility across eight programs (7d8a685) | Dedicated fleets, facilities and mission routes |
| M19 | Translated board status and timed lighting (ba8e04d) | Multilingual speech, staff shifts, kitchens and audio checks |

M01 and M02 remain covered by regression tests. M14 is deferred. The next table is historical.

## What the 0.6.30 test package covers

| Workstream | Implemented in this pass | Outstanding work |
| --- | --- | --- |
| M03–M04, M08 | Door motion, extra screening time on selected tickets, individual belt progress and a matching bag load before boarding | A continuous path from a car to a terminal, optional shopping and a seat on a specific aircraft. Keep the same traveler through connections, claim and the return to CM. |
| M05 | Airline and service code, destination choice, modular terminal assignment, exclusive preferred gate, minimum arrival spacing and cancellation of the next slot | Per-departure timetables, manifests and seat inventory. Integrate commercial airline agreements with gate leases. |
| M06 | Shared modular taxi segments lock before release. Approaches are staggered within a district. Other routes may run together. | Airborne holding patterns, multiple aircraft per strip, independent bays, route fairness and physical collision tests. The current hold is offscreen. |
| M07 | Check-in and tray animations, manual TSA lanes, automatic relief, secondary screening, tagged bags, loading windows and conditional cart dispatch | Baggage sorters and dedicated service-road routing, crew pools and physical delivery to aircraft cargo doors. Simulated claim cases and resident outbound bags are separate. |
| M09, M17 | Read-only CM car, bus and rail samples near monitored entrances. Slow traffic affects generated demand. | Follow native taxi, bus and employee commutes. Verify curb linkage on existing road and transit assets. |
| M10 | 12 monthly statements, landing charges, leased gates, fuel, concession share, estimated parking, linked payroll, upkeep, cancellation and delay counts, satisfaction and rating. Optional city debits. | Individual shop visits during the walk, retail rent contracts, long-term reputation, verified vehicle occupancy and P&L by terminal. |
| M11, M15 | Move existing bays, place ten furniture or amenity types, rotate and retain them in 32 hub side galleries. Sliding doors respond to nearby people. | Free placement of staffed equipment, full floor-by-floor architecture, access checks against all fixed details and visual review. |
| M12, M16 | Player-selected dry, rain and snow conditions. Turnaround penalties, maintenance, a rubber index and contact effects. Simulated wind can reverse suitable modular operations. | Weather input from CM if supported, surface geometry, visible holding, repairs and emergencies. |
| M18 | Specialist contracts require open assets and recorded departures. | Dedicated vehicles, buildings and actual missions for each type. |
| M19 | English boarding calls, tower radio cues, four display languages for boarding groups, updated terminal screens. | Multilingual audio, more varied travelers and staff, retail interaction, independently scheduled arrivals and lighting. |

The operations tests cover account arithmetic, no duplicate payments, cancellation, taxi conflicts, reversal, belt and bay changes, congestion, amenity geometry, 32 terminal edits and older room records. The traffic replay separates vehicle samples from resident admissions. The asset suite checks audio resources and signal bounds. None of these tests launch CM.

## Acceptance checks

### M01 • Boarding
- Pace gate admissions by elapsed stand service time. Test the same queue at 15, 30, 60 and 144 FPS. Check both remote stands and jet bridges.
- Pause on a player hold, resume without skipping the boarding window, and prevent pushback until the last person clears the bridge.
- Retain progress through a rebuild of the same occupied stand. A changed bay or aircraft must cancel a crossing safely. Credit the passenger once at the aircraft.

### M02 • Recovery
- Preserve ticket, bag and checkpoint after a route is cut. Reassign only to an eligible service for that hall. Keep a ticket waiting if none exists. Resume it when service returns.
- Explain a closed terminal, missing service, absent stand, hold, boarding cutoff or queue in the passenger panel. Make stranded trips reachable from the terminal inspector.
- Exercise shared halls, manual holds, closure, removal, reconnection and saving halfway through a disruption. Verify no duplicate ticket, boarding or sale.

### M03 • Walkable connections
- Replace the current hall-to-bridge position change with a connected walk from the actual screening exit through passages, sky tunnels and the assigned gate. Provide a grounded route or shuttle for remote stands.
- Validate every segment against floors, doors, walls, level changes and closures. Test direct, rotated, disconnected and multi-hall layouts. When a path breaks, wait at a safe point and replan.

### M04 • Vertical travel
- Route passengers both ways between check-in and underground concourses using lifts, escalators, stairs and moving walks. Respect capacity, door state and accessible alternatives.
- Check both levels, blocked landings, removal during transit, camera transitions, underground-only audio and restoration of surface sounds. Verify no surface trees or geometry leak through.

### M05 • Airlines and timetables
- Give each departure an identity, destination, seats, departure window, gate and manifest. Carry them consistently through the board, terminal displays, ticket, delay and final receipt.
- Automate schedules and airline agreements with optional player overrides. Test incompatible aircraft, conflicting gate requests, contract changes, delayed departures and returning to automatic control.

### M06 • Airfield traffic
- Replace the single scheduled movement per runway with compatible arrivals, departures and stand reservations. Separate Terminal D’s three bays. Reserve conflicting runway segments, taxi junctions and pushback space.
- Simulate crossing and parallel runways, shared taxiways, closures and special flights. Check separation, fairness, deadlocks and manual holds. Preserve classic layouts and photo controls.

### M07 • Bags and ground operations
- Track individual checked bags from drop to sort, loading and claim. Dispatch available tugs, belt loaders, fuel, catering and cleaning teams against the correct aircraft.
- Queue work according to capacity. Delay only affected services, release equipment after work and recover automatically. Check blocked vehicles, missing bags, late crews and no pushback with equipment attached.

### M08 • Complete journeys
- Retain passenger and bag identity through international or domestic arrival, passport control, reclaim, recheck, transfer screening and onward boarding or exit.
- Test missed flights, rebooking, canceled services and day boundaries. Reconcile arrivals, exits, transfers and people still waiting.

### M09 • CM connectivity
- Keep road access optional. Identify reachable sidewalks, transit stops, drop-offs, parking and map-edge routes separately. Show evidence for native arrivals and label local links and generated traffic.
- Verify the CM household and job APIs before extending tracking. Keep CM in control of trips. Test reused slots, road edits, worker vacancies, detached terminals and district changes. Report any identity or destination limits.

### M10 • Retail and finances
- Connect actual route opportunities and dwell time to purchases in reachable open shops. Show receipts, footfall, gross sales, fees and operating costs by store, terminal and district.
- Check all 64 vendors, upstairs and downstairs, closed and replaced outlets, duplicate day events and save recovery. Reconcile every credit against the city budget.

### M11 • Building quality
- Audit the 32 hubs and both base halls, modular terminals, gates, towers and support buildings. Record which rooms and stories are accessible. Extend player editing, fixtures, signage, glass, lighting and staff detail where missing.
- Recheck rotation, placement previews, snapping, pavement seams, vegetation clearance, road-free builds and undo. Produce labeled offline views for visual review.

### M12 • Disruptions
- Add player-visible responses to runway closures, aircraft diversions, equipment failures and rescue calls. Keep emergency dispatch scoped to the airport until a supported CM interface is verified.
- Test blocked routes, recovery, multiple incidents, helicopter clearance and cancellation without a permanently reserved runway.

### M13 • Release candidate
- Stress large layouts with simultaneous traffic, active queues, many terminals and retail. Record CPU time, memory, allocations and maximum wait. Compare against the same machine and scenario on the prior build.
- Exercise old layouts, round trips, corrupt data handling, missing optional mods, controller teardown and packaging. Verify version numbers, asset counts, links and archive contents. Document outstanding risks.

### M14 • Live checks

**Offline log comparison** works on two saved logs in a private checkout with .NET 8. Use copies containing the intended captures. The tool reads only local files, shows both build versions and reports B minus A. Run these commands from the pack root.

```powershell
dotnet build Tests/Tests.csproj -c Release -p:NuGetAudit=false
dotnet Tests/bin/Release/net8.0/Tests.dll --compare-frames baseline.log candidate.log
```

The last completed frame test in each log must be steady. A missing camera, a truncated record, a paused simulation or mismatched view settings returns a nonzero exit code. The comparison uses the same view tolerances as the mod. Memory growth is the change between the start and end of that run. If a counter is unavailable the tool leaves its difference unavailable. Confirm that the city copy, traffic load and mod list match separately. See the [Belt 02 reference view](Screenshots/M14-Compare.jpg).

In a development build containing the frame test, use **Overview → Performance test → Start test**. There are three seconds to close the panel. Leave the game focused and hold the view steady for another 30 seconds. Reopen the panel to read the last completed result. Changing focus cancels a run. Search the local game log for `[Airport Pack] 30 s frame test` to compare runs.

In builds with view tracking, compare runs with `flags None`. The local log records the mod version, district, site count, resolution, Unity quality index and time scale, camera position and rotation, and vertical field of view or orthographic size. The test checks every sample against the starting view. Moving over 0.5 world units, turning more than 0.5° on an axis, switching projection, changing the lens by more than 0.01, losing the camera or changing the tracked settings flags the run even if you switch back. You can still read the measurements. Repeat flagged runs before making a fixed-view comparison. Record the save, mod list, CM simulation speed and individual graphics options separately.

For each comparison, match the save, camera position, simulation speed, resolution and graphics settings. Record the build and mods. Use the same active gates and the [Sydney carousel](Screenshots/M14-FrameTrial.jpg) with the pack alone and then with additional mods. Report median, P95, P99 and worst frame times, along with frames over 50 ms. P95 is the time within which 95% of sampled frames finished. Managed memory, Unity allocations and graphics driver readings may overlap. Record each separately. An unavailable counter means no reading. These are whole-game observations.

- Only after authorization, use an isolated test city for real CM turnout, boarding continuity, traffic separation, audio, walkthroughs, save/reload, mod compatibility and frame-time captures.
- Keep screenshots and measured results separate from offline simulations. Record open issues by milestone. Publish only when requested.

### M15 • Architecture and amenities
- Build airport-specific arrivals and departures floors for the 32 hubs. Track restroom, check-in, claim, security, retail, lounges and first-class suites separately for each floor. Include local artwork and landmarks, airline-branded gate seating and digital advertising.
- Add revolving doors, curbside luggage acceptance, moving walks, observation decks and plane-spotting areas. Check collision, lighting and reachability of every chapel, nursing room, pet area and play space. Give the player complete control over walls and staffed equipment.

### M16 • Airfield and aircraft
- Test wind selection on intersecting strips and one-way high-speed exits. Add wet pavement, standing water, visible rubber, snow accumulation, dispatchable deicing and operational restrictions. Verify tyre smoke, spray and snow effects at each wheel track.
- Connect faults to hangar tows and repairs, animate cargo doors, add emergency landings and controlled runway closures, and give each airframe a registration and selectable livery. Extend the existing curved pieces with editable curves and continuous pavement joins.

### M17 • Landside traffic
- Connect separate arrivals and departures roads to actual taxis, Uber and Lyft pickup zones, cellphone waiting lots, employee lots, rental shuttles and paid garages. Reconcile entries and exits to each vehicle. Carry congestion into arrival times and missed flights.
- Build customizable multi-stop tram routes and connect airport express rail and subway transfers. Preserve road-free building and support multiple main terminals per district.

### M18 • Specialist airport programs

| Program | Dedicated assets and behavior required beyond the current contract |
| --- | --- |
| Military | Fighters, hardened hangars, military aprons and independent base services |
| Cargo | FedEx, UPS, DHL and Amazon Air hubs, parcel sorting and ramp transfers |
| Presidential | VIP reception, secure motorcades and reserved hangars |
| General aviation | Private terminals, staffed flight schools, training traffic and aircraft rentals |
| Island | Seaplane terminals, floating docks, water operations and coastal strips |
| Emergency | Medical evacuations, firefighting aircraft and rescue bases |
| Regional | Grass strips, small-town airfields and commuter terminals |
| Manufacturing | Assembly, paint hangars, delivery centers and test flight handoff |

For each program test a working airport, remove a required asset, restore service, verify payment once, and exercise coexistence with public flights.

### M19 • Terminal activity and audio
- Connect spoken multilingual and airline-specific calls to boarding groups, gate changes and delays. Place rolling luggage, kitchen and cleaning sounds at their source. Keep the underground sound boundary intact.
- Add families, children, business travelers, cleaning and maintenance shifts. Tie seated, dining and shopping behavior to available places and actual receipts. Operate restaurant kitchens. Check day and night illumination and arrival and departure boards against the same live schedule.

## Verification record

| Milestone | Offline evidence | Still to observe in CM |
| --- | --- | --- |
| M01 | Boarding tests exercise four frame rates, remote stands, a 36 m crossing, a mid-crossing hold, admission limits and stand identity. Asset tests exercise the shipped bridge spans. | Hold and release a live flight across a service-day refresh. Check bridge clearance during a gate change. |
| M02 | Disruption tests cover two halls, a closed runway, TSA save and reload, interrupted boarding, one-time settlement and 4,000 additional tickets. Traffic replay checks the CM callback with 32,000 fixture slots. | Follow a real CM arrival in a populated city, edit its route and verify the wait reason, ticket, visible path and settlement. |
| M03 | Passages and corridors cover rotated entrances, blocked links and the route to each seller. | Watch passengers change direction at the last bridge joint when a connection closes. |
| M04 | Lift tests and terminal tours exercise shared cars, two underground levels and landing access. | Ride in both directions beside a passenger. Check surface visibility and sound when changing floors. |
| M05 | Ticket inspection follows a passenger through reordering and rebooking. Service tests and operations check seat identity, flight changes and manual limits. Flight lists cover a loaded aircraft in a CM-only airport through the next service day. | Match the final ticket with the gate display after an airline override. |
| M06 | Traffic checks exercise bay allocation and wing clearance. Resident bookings cover separate seat maps, lost bays and takeoff credit. Circuits cover 144 placed-aircraft departures. | Inspect separation at crossing strips, pushback and curved taxi joins. |
| M07 | Stand loads and manifests isolate bags by aircraft. Bag tests match passengers to tags and levels. Replay blocks a cart on a journey to an aircraft. | Observe unloading, service truck clearance and belt motion. |
| M08 | Passenger tests cover transfers and settlement over 120 randomized days. | Trace an international rebooking across a city save. |
| M09 | Resident fixtures and callback replay cover 34 entrances and reused traffic slots. | Establish real turnout, job changes, vehicle handoff and valid CM identities. CM chooses destinations. |
| M10 | Shop tests cover counter occupancy, lease settlement, blocked stores, replacement and reload. | Match a real purchase and its daily payment with the city budget. |
| M11 | Panel rows check joins and undo on both floors. Tenant moves exercise 55 unit pairs per hub. Placement, walking and hub tests cover headings, fitted floors and entrances. | Check cursor alignment, undo and vegetation at the perimeter of a rotated build. |
| M12 | Recovery and inspection tests check closure, delay and return to service. | Confirm the timing of physical responders, tow vehicles and diverted aircraft. |
| M13 | Save compatibility, stress tests and archive audit cover the published build. | Measure frame times and GPU memory with and without other mods. |
| M14 | The corrected 0.6.53 walkthrough reached IND check-in. A startup autosave preceded construction, so it provides no evidence of airport persistence. | The 0.6.55 temporary city verified links, door motion and recorded sales. Run the regular package in a populated test city. See the beta checklist above. |
| M15 | Hub tests and staffed desks check the [32 floor plans](FloorAtlas.svg), two claim levels and staffed approaches. | Check visual clearances at the lift, security arches and claim desks. The hubs use scaled layouts and share structural modules. |
| M16 | Controls and service tests cover mechanical motion and winter holds. | Check smoke, spray, moving surfaces and wheel contact with the runway under changing weather. |
| M17 | Through trains, station entry, curbside seats and traffic replay cover transfers, entrance queues, paid parking and arrival delays. | Compare curb bookings to actual CM vehicles and sidewalk transfers. |
| M18 | Contracts and saved layouts check program selection and persistent preferences. | Check each role with public flights on a populated field and after removing its required asset. |
| M19 | Signals and lane allocation and activity tests check lane occupancy, boarding groups and sound selection. | Listen for district bleed and overlapping calls. Check staff and signal visibility at night. |

### Integrated acceptance scenario

TrafficReplay now covers the curb, store, security, broken and restored sky tunnel and baggage route, tagged cart, jet bridge, IND flight, parking stay and single account entry. The callback uses fixture slots. The second replay includes both mall levels, competing traffic and specialist settlement.
