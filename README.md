# Airport Pack

**[Browse all 2,029 images](Photos/README.md)** · [56 new props](Screenshots/Props/README.md) · [Earlier design gallery](Gallery.md) · [68 aircraft](Fleet/README.md) · [Terminal interiors and plans](Review/Terminal-Architecture-32/README.md) · [Test reports](Review/README.md)

[![Airport terminal and raised departures road](Screenshots/Grand.jpg)](Screenshots/README.md)

Build from a local flying club to an international hub. Explore 32 main terminals, tour the shops and compare aircraft on the ramp. The galleries distinguish staged game scenes, offline model renders and early design studies.

## Terminal traffic · 0.6.115

[![City Gateway entrance with native traffic](Screenshots/Traffic-0.6.115/hub1-B-sign.jpg)](Screenshots/Traffic-0.6.115/README.md)

[41 in-game screenshots and live results](Screenshots/Traffic-0.6.115/README.md) · [Compare the road connections](Screenshots/Traffic-0.6.115/Connections.md)

CM cars completed an entry, curbside stop and exit on all 12 layouts in a controlled test city.

## New in 0.6.98 · 56 individually placeable props

[![Runway sweeper and airfield signs, offline model render](Screenshots/Props/Runway-inspection.jpg)](Screenshots/Props/README.md)

[Browse six prop collections](Screenshots/Props/README.md) · [Runway and taxiway close-ups](Screenshots/Props/Group-2.md) · [0.6.98 offline checks](Review/Offline-0.6.98.md) · [Earlier previews](Screenshots/Checkpoints.md)

| Explore | Guides |
| --- | --- |
| Terminals | [32 designs](Main-Terminals.md) · [Floor atlas](FloorAtlas.svg) · [Walkthrough coverage](BuildingAccess.md) · [Shops](Vendors.md) |
| Airfield | [Aircraft profiles](Fleet/README.md) · [Helipad names](Helipads.md) · [Asset list](Helipad-Asset-Names.csv) |
| Operations | [Activity by asset](Activity.md) · [Catalog](Catalog.md) · [Progress](Progress.md) · [Milestones](Milestones.md) |
| Design | [Concept art](Art/Prompts.md) · [References](References.md) · [Terminal review](Review/Terminal-QA-0.6.26.md) |

This public showcase contains images, guides and test reports only. The release notes describe features at the time of each build. Offline checks use simulated scenarios. Live testing began in a temporary Indianapolis and Sydney airport. See the milestone log for the checks still open.

## Airport guide and release notes through 0.6.87

**[Browse all 181 terminal images on GitHub](Review/Terminal-Architecture-32/README.md)** · [64 storefronts](Review/Terminal-Architecture-32/Shops.md) · [12 close-ups](Review/Terminal-Architecture-32/Details.md) · [9 concept boards](Review/Terminal-Architecture-32/Concepts.md) · [About TROA INC](#about-troa-inc)

[![Indianapolis departures hall](Review/Terminal-Architecture-32/main_ind-inside.jpg)](Review/Terminal-Architecture-32/README.md)

In the two-terminal test, both aircraft reached their stands and closing a taxiway isolated only the affected route. CM found a sidewalk path for one terminal and reported no curb road for the other. Check the cyan route before relying on city access.

With no construction tool active, click the aircraft itself to see its flight status, locate it or open its runway. Selecting the aircraft leaves its hold unchanged. On modular flights only **Release flight** clears a photo hold from the flight panel. Concorde has dedicated takeoff and touchdown sounds mixed from generated jet effects and the pack’s existing runway recordings.

Build an airport in **Citystate Metropolis**, from a flying club with a single runway to a hub with widebody gates and international arrivals. Open **Roads → Airport Pack** and choose from **262 modules**, **68 aircraft** and **three complete layouts**. Add a hall, extend a concourse or attach another gate as your city grows.

**[See all 333 designs with pictures](Gallery.md)** · [Offline results](Review/Offline-0.6.87.txt) · [Activity by asset](Activity.md) · [Browse the catalog](Catalog.md) · [See the reference notes](References.md)

### Private test build 0.6.87

- [Sydney upper carousel](Screenshots/M13-Upper87.jpg) · Both floors at A10 show their own delivery counts. The [offline report](Review/Offline-0.6.87.txt) includes checks of the packaged signs.

- [Sydney widebody baggage delivery](Screenshots/M19-Widebody.jpg) · Belt signs count all checked bags assigned to their hall and floor. The display keeps cycling through stands even when more than 13 share a belt.

- [Returning on foot at Indianapolis](Screenshots/M09-OnFoot.jpg) · A trip back on foot no longer inherits a car approach after leaving the curb area. Rebuilt entrances require a new crossing.

### Private test build 0.6.86

- [Subway exit after reload](Screenshots/M13-ResumeExit.jpg) · Keep `airport-rides.bin` with the city. Missing ride data or a changed line sends passengers back to the last confirmed hall to replan.
- [Resume boarding after a save](Screenshots/M17-Resume.jpg) · Ticketed passengers keep their car and door through a reload on Sky tram, subway, local people mover and rail interchange services.

### Private test build 0.6.85

- [Same ticket, same parking bay](Screenshots/M10-Stay.jpg) · Restore each tracked car to its saved lot and bay after other drivers check out. Keep the parking estimate and bill unchanged.

- [Arrivals after reload](Screenshots/M17-CurbReturn.jpg) · Keep pickup times, both curb levels, rental shuttle loads and staff parking across same-day reloads. New depots wait for an assignment.

### Private test build 0.6.84

- [Checkpoint screens](Screenshots/M11-Scan.jpg) · Watch the document reader, scanner and tray monitor change as passengers pass through each security lane. Closing a lane clears its displays.

- [Concourse advertising](Screenshots/M15-Coffee.jpg) · Look for rotating shop and product displays on the glass divider next to security. Each side points to reachable tenants on that side of the checkpoint.

### Private test build 0.6.83

- [Walking around a blocked patch](Screenshots/M03-Detour.jpg) · Follow the same ticket around short breaks in the ground between the terminal and station. A continuous barrier still closes the walk.

- [Open platform access](Screenshots/M17-ClearLift.jpg) · Passengers now reserve the train side that connects both walking routes. They can switch between a lift and stairs when one approach is blocked.

### Private test build 0.6.82

- [Contract income](Screenshots/M10-Handoff.jpg) · Open Accounts → Contracts to see expected daily income, eligible jobs and capacity warnings for all eight specialist programs.

- [Factory floor](Screenshots/M18-Assembly.jpg) · Watch the assembly and paint cranes pause when work backs up. Check both faces of the floor signs for current stock and the count expected at daily close.

### Private test build 0.6.81

- [Hear the train from the platform](Screenshots/M19-RailOpening.jpg) · The Sky tram, airport shuttle and Rail interchange now have positional train and door sounds on foot. On all four services the door sound comes from the nearest sill on your side of the train.

- [Watch doors from the platform](Screenshots/M17-DoorEntry.jpg) · Watch doors now opens a walking view aimed at the selected sill on the Sky tram, subway, airport shuttle and Rail interchange. Walk with WASD and return with Backspace or right-click.

### Private test build 0.6.80

- [Walk to a parked car](Screenshots/M11-Below.jpg) · In District office → Parking & curb → Stays, select a parked ticket to start on foot facing its car. Cars block occupied spaces and release them on checkout.

- [Garage accounts](Screenshots/M10-GardenGarage.jpg) · In District office → Parking & curb, use Lots to locate a facility and compare paid occupancy, staff spaces, active pickup lanes and daily estimates. Stays lists the lot and bay for each parked ticket. Garage use and connection controls now sit side by side.

- [Parking turnover](Screenshots/M17-FullLot.jpg) · Cars in surface lots and underground garages now follow modeled parking stays, staff use and timed pickups. A continuing ticket keeps its bay when other guests check out.

### Private test build 0.6.79

- [Reclaim delivery](Screenshots/M08-Handoff.jpg) · During a partial delivery, the carousel sign counts visible bags for that stand and tells travelers more are coming. Both faces keep the trim clear of the text.

- [Plane spotting](Screenshots/M19-DeckVisit.jpg) · Travelers can climb to either scope for ten seconds and return to their route on the same side of security. They carry checked luggage up and down the steps.

- [Observation deck scopes](Screenshots/M15-Scopes.jpg) · Place an observation deck facing the airfield in Arrange floor. Choose Walk inside, climb the steps and press E by either scope. Drag or use the arrows to aim. W and S change zoom from 2× to 10×. Click a scheduled aircraft for its registration, route and status. E returns to your standing position.

### Private test build 0.6.78

- [Play corner](Screenshots/M13-Play78.jpg) · Passengers and rolling cases follow the raised floor in play corners, pet relief areas and first-class suites.

- [Inside the quiet chapel](Screenshots/M15-Chapel.jpg) · Tracked passengers can stop at a chapel, nursing pod, pet relief area, play corner or first-class suite. Their ticket shows the visit, and they return to the same side of security.

### Private test build 0.6.77

- [Hear the train approach](Screenshots/M19-TrainArrival.jpg) · Rolling sound follows the train during platform walks. Door cues play at the stop, with silence on pause or inside the lift.

- [Watch boarding from the subway platform](Screenshots/M17-PlatformWalk.jpg) · In Underground view, choose Manage links and select a subway stop. Choose Walk street lobby, Walk platform A or Walk platform B. Use WASD and drag to look. Press E near a down arrow to descend or at STREET to go up. Backspace or right-click returns to the link controls.

### Private test build 0.6.76

- [Subway lift transfer](Screenshots/M04-SubwayLift.jpg) · Passengers reserve a train door before leaving the terminal, walk to the subway, ride a lift on each end and reach the next terminal on the same ticket.

- [Subway entrance hall](Screenshots/M11-SubwayHall.jpg) · The Underground tram station has clear sliding entrances, recessed lift bays, illuminated directions, seating and tactile thresholds. The four lift doors line up with the platforms below. The footprint remains 34 × 18 metres.

### Private test build 0.6.75

- [After the lift](Screenshots/M13-Lift75.jpg) · The private 0.6.75 archive includes street walks, curb queues and luggage audio. Use a copy of your city for testing.

- [Joining the terminal queue](Screenshots/M09-CurbLine.jpg) · Passengers stop short of a busy terminal curb and leave room for people walking from the pickup seats. Rolling luggage falls silent while the queue waits. The same person remains visible on the handoff frame.

- [Sky tram street access](Screenshots/M17-SkyStreet.jpg) · Follow a passenger from a terminal door to either stair or lift at the elevated tram, then from the destination station to the next curb. Blocked approaches retain an estimated transfer time.

- [Walk to the station](Screenshots/M03-Forecourt.jpg) · Follow passengers between main terminals and the Rail interchange or Airport shuttle. Clear routes use the distance around airport structures. If the planner cannot find a safe walk, including at a road crossing, the transfer still uses estimated travel time.

### Private test build 0.6.74

- [Wheel sounds on the platform](Screenshots/M19-PlatformCase.jpg) · Hear the nearest rolling suitcase at rail, shuttle, elevated tram and subway stations. Wheel sounds stop while passengers wait, carry luggage on stairs or leave the platform.

- [Luggage through the train doors](Screenshots/M07-TrainCase.jpg) · Passengers keep their ticket’s suitcase on platform walks, during boarding, on board and on exit. They lift it on stairs and leave it at bag drop.

### Private test build 0.6.73

- [Rail entrance in 0.6.73](Screenshots/M13-Entrance73.jpg) · The private package pairs the revised station walking times with curb arrivals at all 34 halls.

- [Joining the terminal entrance queue](Screenshots/M09-TransferCurb.jpg) · Arriving riders now walk the last stretch from the terminal curb through the doors. They yield to people already turning in from the benches and keep their original ticket. The inspector explains a blocked curb.

- [From the terminal door to the station](Screenshots/M03-RailEntrance.jpg) · Rail interchange and Airport shuttle travel times now include the walk from the terminal entrance to the station curb. The train reservation accounts for the correct staircase and exit. The platform walk counts once.

### Private test build 0.6.72

- [Rail interchange in 0.6.72](Screenshots/M13-Interchange72.jpg) · The 0.6.72 test package adds walking access and tracked boarding at the Rail interchange and elevated Airport shuttle.

- [Follow a passenger up the shuttle stairs](Screenshots/M17-ShuttleUp.jpg) · Ticketed riders take the covered stairs to their reserved doors. Find rider follows the passenger on both decks and through the train doors. Departing riders use a separate lane to get back to the street.

- [Walk both ends of the airport shuttle](Screenshots/M11-ShuttleStairs.jpg) · Select Walk platform A or Walk platform B on the 160 m airport shuttle. A ground crossing joins the two covered stairways at each end. Handrails and glass flank each flight.

- [Follow a rail passenger](Screenshots/M17-RailWalk.jpg) · Find rider follows a ticket through the Rail interchange entrance, along the ramp, into the car and back to the curb at the receiving end. Both the signs and the shuttle panel use platform numbers.

- [Rail interchange from the lobby](Screenshots/M11-Rail.jpg) · Enter the Rail interchange through three sliding entrances. Walk up either ramp or take the short stairs behind the benches. Rail beds stay off limits in walking mode.

### Private test build 0.6.71

- [Indianapolis shuttle in 0.6.71](Screenshots/M13-Shuttle71.jpg) · The 0.6.71 private package includes local ticket transfers, closure recovery, receipt rollover and frame context. Use a copy of your city. Layout format 31 is unchanged from 0.6.70.

- [Return to an open shuttle platform](Screenshots/M08-LocalReturn.jpg) · When a hall closes during a local shuttle or Rail interchange trip, an onboard passenger can finish at the open destination, use a replacement hall or return to the origin.

- [Board the local airport shuttle](Screenshots/M17-HallRide.jpg) · Airport shuttle and Rail interchange can now carry tracked passengers between nearby main halls. Find rider follows the ticket, and the panel counts CM and sample crossings separately.

- [Compare the same scene](Screenshots/M14-View.jpg) · The frame test flags camera and setup changes during a recording. The local log includes the starting view and build.

- [Keep the selected receipt at day change](Screenshots/M05-Receipt.jpg) · When a ticket expires, the passenger panel keeps its number and clears the flight, bag and purchase details. Choose a queue, Previous or Next to inspect another ticket. Arrivals show inbound service and the transfer itinerary includes reclaim.

### Private test build 0.6.70

**Use a copy of your city.** This build writes layout format 31. Earlier versions cannot open these saves. The test ran offline. Live acceptance is pending under M14.

A CM passenger keeps the same ticket on screen through a rebooking. When a trip leaves the current flight list, the panel labels it separately and excludes it from the count. Transfers now retain their original terminal through save and reload. Earlier saves can only show the hall they recorded.

[Perth check-in after two reloads](Screenshots/M09-Origin.jpg) · [Offline checks](Review/Offline-0.6.70.txt) · [Test plan](Milestones.md#outstanding-work)

### Private test build 0.6.69

**Use a copy of your city.** Layout format 30 is unchanged from 0.6.68. Earlier versions cannot open it. The package was checked offline. Live verification is pending under M14.

[Boarding the shuttle](Screenshots/M13-Platform69.jpg) · [Offline checks](Review/Offline-0.6.69.txt) · [Test plan](Milestones.md#outstanding-work)

- [Watch doors on linked lines](Screenshots/M17-Watch.jpg) · Open Tram ticker and choose Watch doors to frame a linked Sky tram or subway doorway. The camera favors a tracked passenger and shows their ticket. Selecting a subway from the surface list switches to the rail view.

- [Board after service returns](Screenshots/M08-Rebook.jpg) · A passenger waiting at the door now keeps the reservation if a detour works. If the last onward connection closes, the passenger waits at the original hall and retries with the same ticket when service returns.

- [Watch shuttle doors](Screenshots/M17-Alight.jpg) · Select Airport shuttle line 160 m or Rail interchange, then Tram ticker and riders > Watch doors. The camera targets the current or next boarding point. Platform A and B report sample entries and exits separately from CM journeys.

- [Shared carousels at Indianapolis](Screenshots/M19-Shared.jpg) · Two flights can share a belt even when one baggage cart is held. The sign and ticket inspector follow the active stand when a cart is canceled or reassigned.

### Private test build 0.6.68

**Use a copy of your city.** Airport Pack 0.6.68 saves layouts in format 30. Older builds cannot reopen these layouts. The package was checked offline. Live verification is pending under M14.

[IND Express at the platform](Screenshots/M13-Shuttle68.jpg) · [Offline checks](Review/Offline-0.6.68.txt) · [Test plan](Milestones.md#outstanding-work)

- [Reclaim after a service interruption](Screenshots/M08-Retry.jpg) · Passengers on cart-served flights wait for bag delivery before leaving reclaim or rechecking. Save format v30 preserves unfinished loads. Use a test city or copy because earlier builds cannot open v30 cities.

- [Fleet resource verification](Screenshots/M13-FleetAssets.jpg) · The archive check now matches registration anchors to aircraft and checks sliding door ranges, cab font cells and sign messages directly in the DLL.

- [Standalone shuttle signs and riders](Screenshots/M17-Shuttle.jpg) · The Rail interchange and Airport shuttle line 160 m run independently of runway jobs. Open Tram ticker and riders for automatic platform calls, presets, custom text and Find rider. Standalone riders are samples and stay hidden in CM-only mode.

- [Placed aircraft liveries](Screenshots/M16-Paint.jpg) · All 54 Aircraft designs get an individual registration. Select a parked plane to cycle seven finishes and set an unused number from 0001 to 9999. Special flights retain their original markings.

### Private test build 0.6.67

[Kitchen close-up](Screenshots/M13-Kitchen67.jpg) · [Offline checks](Review/Offline-0.6.67.txt) · [Test plan](Milestones.md#outstanding-work)

The 0.6.67 package used layout version 29. The new checks ran offline. Live boarding, audio, performance and city saves still need verification in CM.

- [Independent tram and subway doors](Screenshots/M17-Ready.jpg) · Ready passengers board in queue order at their assigned doors. A longer walk to another door no longer holds the whole platform. A late passenger keeps the reserved spot for the next train.

- [Reloading a 0.6.66 airport](Screenshots/M13-Writer66.jpg) · Save tests now cover the 0.6.66 writer. Each version exports its own cargo scene for review.

- [Boarding closes during check-in](Screenshots/M08-Desk.jpg) · Closed flight lists show only CM residents with seats on that aircraft. People who missed it remain in the district list with their tickets and bags.

- [Kitchen and cleaning sounds](Screenshots/M19-Kitchen.jpg) · Nearby kitchens and cleaning machines play on the listener’s floor. Changing levels cuts off the previous floor’s work sounds.

### Private test build 0.6.66

[See boarding at the far end of the tram](Screenshots/M13-Doors66.jpg). All four updates below are in the private package. The [live acceptance checklist](Milestones.md#outstanding-work) remains open.

- **M14** · Choose **Overview → Performance test** for an optional 30-second measurement. [Sydney baggage claim](Screenshots/M14-FrameTrial.jpg) is one suggested camera position. Results cover the entire game and stay local.
- **M17** · The tram and subway panels show passengers [boarding](Screenshots/M17-BoardCounts.jpg) and [getting off](Screenshots/M17-DoorCounts.jpg) at the last stop. CM tickets and sample riders have separate counts.
- **M03** · [Find an underground shopper](Screenshots/M03-FindShop.jpg). Locate passenger selects the right concourse floor and uses the traveler's position along sky tunnels and jet bridges.
- **M08** · [Boarding cutoff at security](Screenshots/M08-Checkpoint.jpg). Locate a passenger who missed boarding to see where they were when the flight closed. The next service appears when available. The traveler retains their ticket and checked bag.

### Private test build 0.6.65

[View the new counter scene](Screenshots/M13-Counter65.jpg). The packaged mod matched the offline models for all 67 storefronts and seven rolling cases. The release is private and unlinked. The [live acceptance checklist](Milestones.md#outstanding-work) remains open.

In the underground shops, [background visitors approach either side](Screenshots/M04-CounterAisles.jpg) of the counter. That leaves the center free for a passenger with luggage. Background visitors add no extra sales.

Passengers now walk to within 66 cm of the underground counter. After ordering, they [turn toward the aisle](Screenshots/M03-CounterTurn.jpg) with their case clear of the counter.

In walkthrough mode, listen for the nearest [rolling suitcase](Screenshots/M19-UndergroundCase.jpg) on your floor. The wheels go quiet when the passenger stops to order, rides a lift or escalator, or hands over the bag at check-in.

At main terminal check-in, [travelers with checked luggage](Screenshots/M07-Wheels.jpg) bring their own case to the counter. The [scale](Screenshots/M07-Scale.jpg) shows a simulated weight and resets when the case moves on. Staffed check-in desks take cases too. TSA keeps its inspection trays.

Passengers [turn to face the exit](Screenshots/M17-Turn.jpg) after stepping inside. [Between stops](Screenshots/M17-Onboard.jpg) the display skips repeated position and rotation updates while a rider stands still. With the turn included, the offline replay measured 74% fewer writes to passenger transforms. Live performance and boarding visibility still need testing.

The save replay now includes 0.6.64. [Compare the parcel and scanner](Screenshots/M13-Writer64.jpg) after a second reload. The regular and capture builds compile against an explicit list of CM assemblies.

### Private test build 0.6.64

[See the restored checkout](Screenshots/Checkpoints.md#m13--returning-to-the-same-checkout-after-two-reloads). The test covered 64 shops and 640 reloads, including pending sales. The offline transfer workload took 2–5% longer in two runs of nine pairs. All passengers arrived on the same simulated schedule. The [live test checklist](Milestones.md#outstanding-work) remains open.

### Terminal shopping in 0.6.64

Travelers visiting a terminal shop walk between the displays and approach the sales counter before paying. Upstairs shoppers can return by the same lift or stairs after dining. [View Starbucks and Coach](Screenshots/Checkpoints.md#m10--inside-the-shop).

### Terminal editing in 0.6.64

When you open a shop or move a tenant into an empty unit, the editor checks the entrance and nearby service routes. It skips undo steps that would seal off the new tenant. [See the coffee shop and retail examples](Screenshots/Checkpoints.md#m11--reopening-a-shop).

Use **Trace passenger access** in Arrange Floor to see proposed entrances in green and security exits in yellow. If an edit would cut off an existing route, the path turns red even with tracing off. Move the fixture or press R to rotate it. [See both check-in previews](Screenshots/Checkpoints.md#m15--check-in-access-while-editing).

### Freight saves in 0.6.64

The [offline migration report](Review/Freight-Reload.md) covers the 32-hall test airport saved with each release from 0.6.30 through 0.6.63. It also follows pending DHL parcels, a dispatched load and the next flight through two reloads for all seven versions with a freight register.

### Tracked riders in 0.6.63

The terminal and tram look up the pedestrian model registered for the passenger’s ticket, including child models. When CM supplies a model late, the display retries without replacing the passenger with another traveler. [See both doorway views](Screenshots/Checkpoints.md#m09--one-passenger-through-both-doors) from the offline display replay with stand-in figures.

### Subway lifts in 0.6.63

In the rail cutaway, passengers step out of a lift, cross the platform and board through their reserved door. At the destination they walk to the other lift and enter the cabin. Each pair of doors slides open as people approach. The cutaway shows the platform level. [See both crossings](Screenshots/Checkpoints.md).

### Departure calls in 0.6.62

Listen for the airline and flight number when the gate changes, boarding begins or a departure is delayed. The new gate announcement includes the bay letter. On the terminal board, the announced flight and gate turn gold against a teal row. The header keeps the announcement visible as the other pages rotate.

The spoken number omits the gate suffix and internal departure sequence. For example, **AA103G10B-56** is announced as American Airlines flight 103 at gate G10B. A hold interrupts boarding audio. When service resumes, the current group can be called again. The pack keeps short calls for unusually long labels and falls back to its previous notices if a gate is unavailable. French, Spanish and Dutch settings add a short translation after the English flight details. [Preview the Indianapolis board](Screenshots/Checkpoints.md).

### Subway platforms in 0.6.62

In the rail cutaway, **Locate passenger** and **Follow CM rider** now show the walk from the lift lobby to the boarding queue, through the train and out to the exit lobby. Arrivals walk behind the boarding row. Each waiting passenger keeps a specific door even if they miss a train. The subway walk ends outside the lift doors. [View the offline replay](Screenshots/Checkpoints.md).

### Sky tram lifts in 0.6.62

Step-free passengers call the same lifts you can ride at elevated Sky tram stops. They wait for the cabin, walk to their assigned train door and take the lift back down at their destination. **Follow CM rider** follows their ticket through the transfer. If your lift is busy, you can wait or use the opposite platform.

The simulation assigns even-numbered tickets to step-free routes, matching the terminal routing rule. It makes no assumptions about a resident’s mobility. [See the two offline lift views](Screenshots/Checkpoints.md).

### Following a CM passenger in 0.6.61

Open **CM residents**, choose a visible passenger and press **Follow selected tram or subway passenger**. Or open the line and choose **Follow CM rider**. The camera recenters as that passenger moves. The line panel shows their ticket number and current activity. Use **Stop following** to release the camera. **Find rider** still centers once.

Following covers one visible transfer leg. It ends when the passenger leaves view at the end of that leg, the service stops, or you change panels. Choose the passenger again for the next line. Sample travelers are excluded from follow mode. [See the boarding and exit sequence](Screenshots/Checkpoints.md).

### Walking an elevated tram station in 0.6.61

Select an elevated station in **Buildings → Walk station**. You start at street level facing the lift. Press **E** to call it and ride through the doors. At the top, use **WASD** to explore the platform. Press **E** at the lift for a return ride or take the stairs at the other end. Backspace or right-click exits the walk. [See both views](Screenshots/Checkpoints.md).

### Curbside arrivals in 0.6.60

At a connected terminal, each traveler keeps the same ticket if CM changes their waiting seat. When CM releases the seat, the traveler starts in front of that chair. The three seats share a path to the entrance before passengers split up for check-in. [See the curb and entrance](Screenshots/Checkpoints.md).

### Following a rider in 0.6.60

[![Passengers boarding the Sky tram while others wait at the platform](Screenshots/M13-Call.jpg)](Screenshots/Checkpoints.md)

At a Sky tram station, ticketed residents climb the stairs, turn around the glass railing and walk to the door they will use. Up to eight people can approach or wait on the two platforms. Extra travelers queue off camera at street level. If a train arrives before a traveler is ready, their ticket stays in the queue.

[![Waiting on both elevated platforms, offline simulation](Screenshots/M17-Queue.jpg)](Screenshots/Checkpoints.md)

Open a Sky tram or Subway line and press **Find rider**. The camera centers once on a visible rider. A CM ticket takes priority over a sample. Among riders of the same type the locator looks for someone crossing the door first. The line briefly shows the ticket number or **Sample rider** with their current activity. If the train is empty in CM only mode, the line tells you.

Use **CM residents → Locate passenger** to pick a specific traveler. At the train this targets the person's current position, including the platform. For the subway it opens the underground view. [Compare boarding and exit](Screenshots/Checkpoints.md).

### Baggage handling in 0.6.59

[![Returning bags on the first trailer, rendered offline](Screenshots/M13-Return.jpg)](Screenshots/Checkpoints.md)

Select a traveler waiting at customs or reclaim to see their bag tag and assigned belt. If a return cart gets held up on a dedicated service road, its bags wait too. Each belt shows up to 13 representative cases. Signs on both sides cycle through active stands every five seconds. Completed trips use replay and the daily settlement rules are unchanged.

At passenger stands, a cart’s racks now empty in step with the ticket inspector. Watch the vehicle return with bags for reclaim. A single trailer holds ten visible cases and a baggage train shows up to thirty. Larger loads use a proportional display. The manifest keeps the full tag count. [Compare the three stages](Screenshots/Checkpoints.md).

### Riding between terminals in 0.6.58

[![Sky tram doorway seen from inside the car](Screenshots/M13-Cabin.jpg)](Screenshots/Checkpoints.md)

On arrival by Sky tram, use **Locate passenger** to follow the same resident from the platform down three flights of stairs. The ticket stays active while the traveler heads to check-in or another line. The walk from the bottom of the stairs to the hall uses estimated travel time. [See the stair exit](Screenshots/M17-Descent.jpg).

If a platform closes after departure, a rider can stay aboard and leave at another open hall on the line. The passenger panel shows **Diverted** with the revised stop. Closing the origin after departure leaves the destination intact. A full suspension returns the ticket to its last confirmed hall. [See an alternate arrival](Screenshots/M08-Diversion.jpg).

Choose **CM residents → Demand → CM only** to see only ticketed residents on Sky tram and Subway services. The transport panel counts residents at the train and in its queue even when both counts are zero. The boarding and exit messages follow the visible group. Mixed mode retains sample travelers. In 0.6.70 the two standalone services use samples only. Version 0.6.71 adds ticketed transfers on these services when both ends have a terminal connection. [See the offline comparison](Screenshots/Checkpoints.md).

### Connecting terminals in 0.6.57

[![Passengers boarding next to the stairs at an elevated station](Screenshots/M13-Sky.jpg)](Screenshots/Checkpoints.md)

To try a transfer, connect a main hall with no departures to a hall with a scheduled flight in the same district. Open **CM residents → Locate passenger** to follow a ticket through an intermediate stop or a change between the Sky tram and Subway. The outdoor walk between the hall and the station entrance uses estimated travel time. CM controls which residents visit the airport.

At elevated stations, the stairs and glass lifts now connect the street and both platforms visually. In 0.6.57, the people on the stairs were local animations. CM only mode hides the local travelers while keeping tracked residents visible on newer builds. The [offline gallery](Screenshots/Checkpoints.md) also shows the daily shop statement, parcel register and rescue dispatch.

### Boarding and Underground Creator in 0.6.56

![Underground Creator](Art/Underground.png) ![Underground Creator active](Art/Underground-active.png)

Select the escalator button beside Airport Management. It turns gold in underground view. Choose **Manage links** to inspect the Subway. For a Sky tram, return to **Surface view**. Select the line and open **Tram ticker → Find tram**.

Riders wait beside the doors until others exit. Watch them cross the threshold, ride to the next platform and get off. The visible crowd is a sample with a minimum for local travelers, even on a quiet line. The daily network totals count assigned transfers separately. Platform animations do not charge fares or identify individual CM citizens.

The [milestone checklist](Milestones.md#outstanding-work) lists what still needs a live check.

### Tram destination signs in 0.6.55

Select a Sky tram or Subway line under **Transit → Tram ticker**. Automatic shows the next destination and switches to the current stop while the doors are open. Both cabs share the same message. Choose Terminal link, Baggage claim, Parking, All gates or Airport express, or type up to 48 characters and press **Apply**. Use plain English letters, numbers and punctuation. An empty message restores automatic service. Use **Find tram** to return to the train.

Each connected line keeps its own choice in the city save. Walkways have no sign. For the Rail interchange or Airport shuttle line 160 m, select **Tram ticker and riders** in the building panel. Automatic calls platforms A and B on an unlinked service. Choose a preset or type up to 48 characters, then press Apply. Clear the message to restore automatic calls. The standalone shuttle runs whenever the building is open, even without runway jobs. CM-only districts hide sample riders. The new 1.435 m track gauge runs under both end platforms.

**Local transfers in 0.6.71** · Place a different open main hall near each end of the Airport shuttle or Rail interchange. Each platform uses the nearest hall on its side within 240 m of the stop, measured to the hall origin in the same district. Automatic signs then show the two destinations. A passenger without a local departure can transfer to reach a check-in hall, including via another line. Walks between the hall and local platform are timed. The passenger appears during the platform approach. **Watch doors** points to a doorway and **Find rider** follows a visible ticket holder until they leave. Select it again to stop. Without a qualifying trip the train can still run empty.

### Freight operations in 0.6.57

Open **Operations → District office → Contracts & boarding** and select **Cargo**. Choose FedEx, UPS, DHL or Amazon Air. Place an Express parcel hub, a freight depot, a logistics hub or a 747 freight position and at least one piece of freight equipment. Schedule a freighter at a connected stand to see [the eight side-loading aircraft](Screenshots/README.md#freighter-loading). The BelugaXL loads over the cockpit.

Each open Express hub sorts four batches per day. The depot sorts six, the logistics hub twelve and the 747 position three. The ramp handles four per ULD unit, five per lift and six per baggage train. Extra copies count. For example, two Express hubs and one lift can sort eight batches but send only five, even with eight eligible departures. The contract pays for up to twelve dispatched batches per day. Check **Sort**, **Ramp** and **Flights** to find the bottleneck.

Temporary closures pause the contract when a required facility is unavailable. Waiting and sorted batches carry over. Changing carriers or contracts resets the queue. In 0.6.64, each belt cycles through its share of pending parcel numbers. Move close to a sorter and compare the printed label with the number above the belt. **SORT** means the load awaits sorting. **RAMP** means the load is sorted and awaiting dispatch. Sent loads leave the belts at daily close. A scan displays the current record and never creates a second delivery or payment. [See the two scanner states](Screenshots/Checkpoints.md#m18--parcel-scanners).

In [0.6.57](Screenshots/Checkpoints.md), open **District office → Contracts → Cargo → Parcel register** and select a load. In district 7, for example, parcel **2.03-01-001** belongs to the first load accepted on day 3 of month 2. Use **Next parcel** to inspect the rest of that load. At daily close, the oldest sorted loads are matched to completed contract departures in order. The register shows the waiting and sorted queues plus the latest day’s shipments. Older loads with no intake record are marked **Legacy**.

*Airport Pack 0.6.0 in Citystate Metropolis. The departures hall connects to international arrivals, security, two boarding piers and a raised drop-off road. [Browse in-game screenshots](Screenshots/README.md).*

## Development changes after 0.6.54

Five [airport radar sites](Screenshots/README.md#airport-radars) bring the development catalog to 333 selections. The archived 0.6.54 ZIP contains 328. Open **Roads → Airport Pack → Airfield** and search for **radar**. The original Radar array stays available alongside both Doppler towers, the ASR-11, surface movement radar and precision approach radar.

Use CM’s bulldozer on a placed airport item. Check the highlighted footprint and name, then press and release on the same piece. Release over empty ground to cancel. A complete airport preset is one placement. Removing a transit endpoint removes its line. The separate Airport Pack removal panel remains available.

## Airport Pack 0.6.54 · Runway material fix

[Test results](Review/Offline-0.6.54.txt) · [Milestones and remaining checks](Milestones.md)

**Use this build in place of 0.6.53.** Runway wear could interrupt flight updates when a city used custom hubs without the generic domestic terminal. Runways, freight equipment, cargo doors and boarding lifts now share a material set that loads independently.

The separate live walkthrough reached Indianapolis check-in with a sky tunnel to Sydney, a two-level underground mall, 64 shops and two scheduled aircraft. The new test city had no residents and recorded no initial sales. The regular package lets you build your own layout. Layout v29 and concessions v3 are unchanged.

## Airport Pack 0.6.53 · Test build

[Test results](Review/Offline-0.6.53.txt) · [Milestones and remaining checks](Milestones.md)

Use a new test city or a copy of a save. This build uses layout v29 and concessions v3. An older build such as 0.6.25 cannot reopen a layout saved by this version. CM loaded all 328 selections in the startup check. The following scenarios passed in the offline simulation.

- **Gallery dining.** Put a food vendor in an L2 gallery bay and place seats in another empty L2 unit. Keep the path from the aisle to the seat clear. Watch a diner return to the same stairs or lift after eating.
- **Specialist dispatch.** The contracts panel shows open slots. Booking the last one holds it until return or cancellation. A local factory needs an aircraft ready for inspection before you can book its test flight.
- **Trams and subways.** Edit a stop while a train is moving. Watch the countdown and the current leg. A train skips boarding at a closed stop. Keep at least two stops open for service.

## Airport Pack 0.6.52 · Offline test build

[Offline results](Review/Offline-0.6.52.txt) · [Milestones and remaining checks](Milestones.md)

**Draw a row of panels.** Choose **Interior & shops → Arrange floor**. Select glass, oak, stone or queue rails. Shift-click the first panel, point along the row and click again to finish. R pivots around the first panel. Right-click cancels. Undo removes the whole row. A red preview explains which panel or passenger route needs clearance. The upper gallery supports glass partitions.

**Watch a stand load.** Select an aircraft to see its own baggage counts during turnaround. Each gate takes a separate group of simulated travelers. CM residents with boarding passes have priority at final call. Anyone displaced keeps their original ticket and returns to the queue. When a flight closes, its manifest shows the confirmed totals.

**Follow a ticket.** Open **Passengers & airline** and select a waiting traveler. Checked bags progress from staging to cart to cargo door to hold. The ticket follows the assigned gate, final seat and departure even if another aircraft leaves first. Cabin bags skip the cart. The simulated loading clock follows the stand’s service cycle.

Use a copy of your city. Layout v29 and concessions v3 are unchanged. Reload restores the queue and reassigns unfinished simulated loads. Inbound cart animations cover fresh arrivals. CM stayed closed during testing.

## Airport Pack 0.6.51 · Offline test build

[Offline results](Review/Offline-0.6.51.txt) · [Milestones and remaining checks](Milestones.md)

**Move a shop between floors.** In any of the 32 main terminals, open **Interior & shops**, select an occupied unit and press **Move / swap**. Change floors if needed, choose another unit and press **Move here** or **Swap units**. Sales history follows each shop. Wait for shoppers to leave and pending purchases to settle. Clear loose furniture from a vacant destination first.

**Share a bench.** Ground-floor diners can turn from the counter toward the seating aisle and reserve any of the seven individual seats on a bench. A saved diner returns to the route junction with their purchase recorded.

**Recover a blocked stand.** When a ramp lane is obstructed, the crew can help another aircraft. Remove the obstruction to put the stand back in line. Maintenance at one Terminal D bay leaves the other two in service.

Use a copy of your city. Layout v29 and concessions v3 are unchanged from 0.6.50. The game stayed closed during testing.

## Airport Pack 0.6.50 · Offline test build

[Offline results](Review/Offline-0.6.50.txt) · [Milestones and remaining checks](Milestones.md)

Select an aircraft and choose **CM flight list** to see its tracked residents. Use **All flights** to return to the runway list. A list follows one departure and expires at takeoff.

When a modular runway serves several bays, tracked passengers can book the primary flight or either additional aircraft. Each plane has its own seats, baggage tags and boarding queue. Removing a bay returns its passengers to the gate with their existing tickets and sorting progress. In CM-only mode, a loaded plane stays active even if nobody else is waiting.

**Use a copy of your city.** Saving writes layout v29. Builds through 0.6.49 cannot read it. Concessions remain at v3. Tests used simulated traffic with CM closed.

## Airport Pack 0.6.49 · Offline test build

[Offline results](Review/Offline-0.6.49.txt) · [Milestones and remaining checks](Milestones.md) · [Public photo collection](https://github.com/mpetersen51/CM-Airport-Pack-Public/tree/main/Photos)

**Add stops to an existing line.** Open **Transit**, choose **Manage links** and select a subway. For a sky tram, use **Surface view**. Choose **Add stop** and click on the existing track near another terminal. The train serves active stops in both directions. Keep 48 m between platforms. Use **Stop** to cycle the platforms and **Locate** to find one. [See placement and removal controls](#connect-terminals).

**See where arrivals are booked.** At a CM door crossing or a curb transfer, the terminal first looks for a passenger flight accepting bookings. It favors working services over holds, repairs and full flights. If every service has to wait, the ticket stays in the queue. A temporary delay leaves existing tickets and bags together. Closing a service triggers reassignment within the district.

**Follow the announcement.** During a boarding, gate change or delay call, the flight information screens show the flight, destination, gate and message in the header. The five timetable rows keep cycling. Choose **Boards and PA** in the district contract controls for English, French, Spanish or Dutch. The airline call uses English. Additional spoken translations use phonetic approximations.

Use a copy of your city. Layout v28 and concessions v3 are unchanged. Older builds may ignore intermediate platforms. CM stayed closed during testing.

## Airport Pack 0.6.48 · Offline test build

[Offline results](Review/Offline-0.6.48.txt) · [Checks by milestone](Milestones.md#verification-record) · [Floor plans](FloorAtlas.svg)

**See who is at the counter.** Open **Interior & shops** and select a tenant. The live count covers the selected unit, both floors of the hall and the district. Clicking an underground store shows its count alongside the district total. Shoppers waiting for a kitchen order count toward occupancy. Once they walk away, the receipt stays on the books and their place clears.

These numbers cover tracked visits at the counter. They exclude passers-by and purchases estimated from aggregate demand. **Use a copy of your city.** Layout v28 and concessions v3 are unchanged. CM stayed closed.

## Airport Pack 0.6.47 · Offline test build

[Offline report](Review/Offline-0.6.47.txt) · [Tracker](Milestones.md) · [Floor plans](FloorAtlas.svg)

**Walk through departures.** Each of the 32 main hubs has a different arrangement of six check-in islands. The floor plans show the islands in green and baggage scanners in slate blue. The two original terminals retain their original footprints.

**Change the checkpoint.** Use **TSA lanes** on the service panel. Automatic mode responds to demand. With a manual limit, visible queues and officers use the active lanes. A downward arrow marks an open lane and an X marks a closed one. A resident already assigned to a lane can finish. A shared hall can keep more lanes open for other services.

**Refit a vacant unit.** Choose **Interior & shops → Open floor → Arrange floor**. Place furniture within the vacant bay on either level. Move it out before switching tenants. The editor protects pending sales and prevents undo from putting furniture inside an occupied unit.

**Use a copy of your city.** Layout v28 and concessions v3 are unchanged. CM stayed closed during testing.

## Airport Pack 0.6.46 · Offline test build

[Offline results and timings](Review/Offline-0.6.46.txt) · [Tracker and live checks](Milestones.md)

**Find your bags.** In any of the 32 main hubs, open **Interior & shops → Edit L2 gallery → Walk L2 / Belt 02**. The upstairs arrivals hall connects to the gates by stairs and to check-in by lift. Look up the hall and belt on the arriving passenger’s ticket. Passengers and their bags follow the same assignment. The original ground-floor claim stays open.

**Ride with shoppers.** Step-free visitors can now take the same gallery lift as you. If it’s occupied, wait for the return trip. [View both floors](FloorAtlas.svg) to find the lift and the new gate stairs.

The roof-off mesh now loads the first time you look inside a design. **Use a copy of your city.** Layout v28 and concessions v3 are unchanged. CM stayed closed during testing.

## Airport Pack 0.6.45 · Offline test build

[Offline results and timings](Review/Offline-0.6.45.txt) · [Tracker and live checks](Milestones.md)

**To reach the upper gallery**, choose **Walk inside** in any of the 32 main hubs. Go behind check-in to the lift marked **L2 / Gallery**. Walk up to the middle of its doors. The lift takes you up, turns you toward the exit and steps you onto the balcony. Approach the same doors upstairs for **L1 / Check-in**. The underground lift is separate.

**Trace passenger access** marks the lift and approach in violet on both levels. [Find it on the floor plans](FloorAtlas.svg). Upstairs shop walls now block the walking camera. This lift is for walkthroughs. Simulated shoppers who need a step-free route continue to shop on L1 or use accessible underground routes.

**Use a copy of your city.** This build keeps layout v28 and concessions v3. Builds before 0.6.44 cannot read v28. CM stayed closed throughout testing.

## Airport Pack 0.6.44 · Offline test build

**Use a copy of your city.** Saving writes layout v28. Earlier packages cannot read it. Concessions stay at v3. [Results and timings](Review/Offline-0.6.44.txt) · [Tracker and limits](Milestones.md)

- In a main terminal, open **Interior & shops → Edit L2 gallery**. New terminals have two shops and a restroom upstairs. Existing saves get three open units. Choose **Open floor** to furnish one yourself. Clear its furniture before assigning a tenant.
- Use either staircase by baggage claim and follow the railing past the transport lounge. **Arrange floor → Trace passenger access** shows the path when you point at a gallery bay. [See the 34 hall plans](FloorAtlas.svg).
- Some travelers now shop upstairs before check-in. Travelers who need step-free access stay on the main floor for this visit. Each floor shows its daily earnings and pending purchases separately.
- A boarding pass keeps its flight and cabin through a late schedule change. Queues split at the actual gate fork. Matching bag tags can catch up after a cart delay.
- A late snowstorm can trigger deicing before departure. Hangar tows free responders for other repairs. Rental shuttles serve later arrivals and busy gates take turns on the PA.
- Specialist aircraft choices persist per district. If a selected aircraft disappears, choose **Automatic** to permit a substitute.

## Airport Pack 0.6.43 · Offline test build

**Use a copy of your city.** Layout v26 and concessions v3 are unchanged. [Offline results](Review/Offline-0.6.43.txt) · [Milestones and limits](Milestones.md)

- Click the information sign near check-in to page through the current terminal directory. Directions face the gates from the curb. **Trace passenger access** now checks amenity entrances, including rotated doors.
- Tracked shoppers can ride the escalators to the underground concourse and back. Step-free trips use lifts. Reloading a temporary underground visit returns the traveler to check-in with any paid receipt.
- A depot closure pauses later ramp jobs first. Runway crews clear snow in formation. New diversions respect inspections and aircraft waiting at shared crossings.
- A full tram line can send transfers via another interchange. Each district remembers its selected specialist aircraft during the session. If that aircraft is busy, wait or choose **Automatic**.
- Empty and freight departures retain their assignments. Busy radio calls retry while current. Each departure starts its own boarding announcements.

## Airport Pack 0.6.42 · Offline test build

**Use a copy of your city.** The save formats stay at layout v26 and concessions v3. [Checks and timings](Review/Offline-0.6.42.txt) · [Tracker and limits](Milestones.md)

- New hubs include staffed check-in and secondary inspection in all 32 designs. Existing floor plans stay as saved. In **Arrange floor**, choose **Trace passenger access** and point at a bay or desk. Green marks the approach, yellow the security exit and a red X indicates blocked access.
- Passengers reserve the original lift when walking back after a gate change. Underground journeys follow the cabin doors and moving steps. Nearby shop staff work on both decks. Food counters queue orders and charge after preparation.
- Editing taxiway lengths preserves the current flight phase. Bags must match the current cart and stand. Standalone runways can handle inspections, emergency arrivals, repairs and deicing.
- In **Contracts & boarding**, leave aircraft selection on **Auto** to try other available aircraft if one is blocked. Select **Next aircraft** for a specific circuit. A presidential hangar can send the escort to meet departing and returning flights.
- The parking register distinguishes daily checkouts, removed spaces and full lots. A traffic clock restart clears old curb observations. Indoor announcements follow the selected district.

The offline suite uses simulated traffic callbacks. CM stayed closed. [See the 32 floor plans](FloorAtlas.svg).

## Airport Pack 0.6.41 · Offline test build

**Use a copy of your city.** Layout v26 saves staffed desk progress, missed curb calls, car registration and the aircraft type for newly loaded flights. Older builds cannot read it. Concessions remain at v3. [Results and timings](Review/Offline-0.6.41.txt) · [Coverage and limits](Milestones.md)

- Follow a tracked traveler from a CM vehicle transfer to the terminal door. The airport issues one ticket at admission. A delayed road arrival can show a missed final call. The garage records an admitted car on the first daily update, even if its passenger is still waiting.
- Place a staffed check-in counter or secondary inspection station with a clear approach. Eligible passengers can use these desks, hand over checked bags and resume after saving. Busy desks leave the standard lanes available.
- Hold a loaded flight overnight. Its passenger list and cabin stay together until takeoff. Departures post on the first daily update after takeoff. Aircraft selection unlocks when the cabin is released.
- Removing a runway before departure returns the passenger and sorted bag to the gate for reassignment. Removing a walking surface returns affected passengers to the screened hall. Unchanged passages preserve walking progress.

CM stayed closed. These tests use simulated traffic callbacks and local saves. CM still controls city trips, and the pack estimates curb delays.

## Airport Pack 0.6.40 · Offline test build

**Use a copy of your city.** Layout v25 stores manufacturing progress and the new staffed fixtures. Earlier builds cannot read it. Concessions stay at v3. [Test results](Review/Offline-0.6.40.txt) · [Milestones and limitations](Milestones.md)

### What to try

- **Build a main terminal.** New placements use one of [32 editable plans](FloorAtlas.svg). Existing halls keep their layouts. In the floor editor, face a staffed counter toward an open aisle. Leave both approaches clear at inspection stations. Blocked equipment loses its capacity bonus. Look for morning and afternoon maintenance crews.
- **Connect the curb.** Choose a pickup zone and check its vehicle register. Airport cars use the daily booking sheet. Rental shuttles have 16 seats per departure. The pack models these services locally and keeps them separate from observed CM vehicles.
- **Create a specialist field.** Line up a light trainer on the meadow strip or place the Island Twin inside the 960 m buoyed water runway. Select **Fly one circuit**. For island contract credit, add a pontoon and choose the Island program. For a firefighting drill, choose Emergency, open the Air rescue receiving station and rescue services, then dispatch the water bomber from the water runway. It releases water on the straight leg. City fires are unaffected.
- **Run a production line.** Add an assembly hall, paint hangar and delivery inspection hall. Keep a tug available and use the Manufacturing contract. Inspect inventory before dispatching a qualifying test flight. Other additions include an interceptor, hardened hangar and VIP hangar.
- **Watch a freight turnaround.** Schedule a freighter with an accessible stand. The BelugaXL lifts its nose before the roller bridge extends. The ATR freighter and SkyCourier use smaller side loaders. Wet runways now have irregular pools beside the tyre tracks.

[Fleet](Fleet/README.md) shows individual aircraft, including the three new specialist types. CM stayed closed for these tests.

## Airport Pack 0.6.39 · Offline test build

**Use a copy of your city.** Layout v24 records snow depth and plowing. Older versions cannot open that layout. The concession ledger remains v3. [Offline checks](Review/Offline-0.6.39.txt) · [Tracker](Milestones.md)

- **Terminals** • Ground transport exits revolve. Mall passengers can take a detour around an occupied lift. Check-in kiosks need a clear front and security portals need both sides clear. Diners can use a free gallery seat after paying.
- **Flights** • Select a placed aircraft for **Fly one circuit**. An eligible trainer or delivery aircraft needs a runway and the program desk to earn contract credit on return. Diversions turn onto final at a spare runway. Carts align with the airframe and boarding queues wait clear of moving stairs.
- **Parking & curb** • The daily register lists modeled taxi, Uber, Lyft and waiting lot trips with entry and exit times. CM car observations stay separate.

## Airport Pack 0.6.38 · Offline test build

**Use a copy of your city.** The layout stays at v23 and the concession ledger at v3. [Offline checks](Review/Offline-0.6.38.txt) · [Work remaining](Milestones.md)

- Under **Support**, place a military operations building, express parcel hub, presidential lounge, flight school, island terminal, air rescue station, regional hall or delivery inspection hall. Each satisfies one requirement in the corresponding contract. The island terminal handles land access only.
- Follow passengers through the open glass returns to gates, lifts and shops. Fixed benches, planter foliage and columns now leave the tested paths clear. The [walking survey](BuildingAccess.md) includes the eight new facilities.
- Airline changes keep the current flight’s booked details through takeoff. Additional shuttle lines share capacity on the way to a rail connection. Snowplows and aircraft deicers have separate dispatch limits.
- The [ledger](Progress.md) records the tests for each change. CM stayed closed during this build. The screenshots below are from earlier versions.

## Airport Pack 0.6.37 · Offline test build

**Use a copy of your city.** Layout v23 adds furniture on the upper level. Earlier versions cannot read the new layout. The concession ledger stays at v3. [Test report](Review/Offline-0.6.37.txt) · [Milestones](Milestones.md)

- Open **Interior & shops → Arrange floor → Edit upper arrivals lounge**. Place ten types of furnishings between the two stairs. The cyan outline follows the selected floor. Press **M** to move, **R** to rotate and **Delete** to remove an item. In walking mode click the upper transport desk for connections, parking and road delays.
- Watch both levels for the same flight board. Staff clean the lobby on shifts. Tracked travelers can stop at a reachable shop before security and share the mall lifts with the walking camera.
- Car and bus delays can make a traveler miss a flight. The 45 passenger models have individual cabin limits. Nine freight models carry no passengers.
- Classic strips now reserve crossings through turnaround. Standby strips can accept a local diversion if open, idle, clear of snow and at least as long as the original runway. A technical stop leaves passenger and specialist counts alone.
- Snow builds up in four stages. Scheduled crews clear the pavement faster if a deicing vehicle is present. Crossing ground vehicles reserve their approaches before entering the apron.
- Specialist jobs require eligible equipment and a working base at dispatch and completion. Switching the agreement during a flight invalidates the job.

The changes were tested offline. CM controls real trips and employment. The traffic replay uses simulated callbacks.

## Airport Pack 0.6.36 · Offline test build

**Use a copy of your city.** Layout v22 adds scheduled fleet numbers and route paint. Older builds cannot read it. The concession ledger stays at v3. [Offline checks](Review/Offline-0.6.36.txt) · [Milestones](Milestones.md)

- Select a **Taxiway elbow** or **Taxiway wide radius** and use **Change** to step between 90° and 30°. The start stays fixed. Reconnect the far end at the new marker.
- Change paint from a scheduled flight profile. AP registrations identify service positions. Factory lettering stays visible.
- Open a ticket during pushback to see its flight and seat. The queue holds that seat through taxiing. The flight counts at takeoff. Reloading releases tentative seats and keeps completed departure receipts.
- Connect an equipment depot to the staging side of a stand with service roads. Equipment travels on connected pavement, works the aircraft and returns before pushback. A missing connection uses local vehicles.
- For remote stand maintenance, face a compatible hangar directly toward the stand. Keep the level gap clear and within 18 m. The tug moves a grounded aircraft inside for repair. If no bay fits, repairs continue at the stand.
- In **Arrange floor**, select **More** for ten new fixtures. Press M to move a piece, R to rotate and Delete to remove it.

## Airport Pack 0.6.35 · Offline test build

**Use a copy of your city.** This package writes layout v21 and concession ledger v3. Previous builds cannot read the new airport layout. Citystate Metropolis stayed closed throughout verification.

- Select individual scheduled aircraft on a modular runway to locate or hold them. Flight receipts show the service, destination, stand and seat against actual departures. Simulated passengers are assigned at daily settlement.
- In all 32 main hubs, arrivals can use the elevated transport lounge or take the step-free exit. Independent terminals can send shoppers downstairs at the same time if their routes stay separate. Mall reports show pending sales. Unpaid orders survive terminal demolition.
- Three glazed links now have clear walking decks. The [walking survey](BuildingAccess.md) covers 90 models. The [floor atlas](FloorAtlas.svg) shows routes across 34 passenger halls.
- Remote stairs use 54 airframe-specific boarding positions. Six freighters have a moving hatch, pallet and docked loader. Freight partners can send batches through sorting and ramp facilities.
- Rescue bases prioritize incidents on approach. The board distinguishes local response and contract repairs. Airport staff reports break out observed commute modes. Closing the last site clears parking reservations.
- Boarding, delay and gate-change announcements support bilingual playback. The additional languages use approximate pronunciation from an English voice and need listening checks.

[Offline results](Review/Offline-0.6.35.txt) · [Milestones and open work](Milestones.md) · [Checkpoint log](Progress.md)

## Airport Pack 0.6.34 · Previous offline build

**Use a copy of your city.** This build writes airport layout v19 and concession ledger v3. Earlier versions cannot read the new records.

- Connect a main hall to a shopping deck and place a reachable shop. A tracked visitor can ride down, shop and return to check-in on the same ticket. Each district admits one of these optional trips at a time. The player has priority in the lift.
- At remote stands, passengers use mobile stairs. Carts, fuel trucks and crew vans dispatch during the turnaround. Link a crew depot by service roads for shared van routes. A disconnected stand uses its own local team.
- Select a curb or parking site to assign pickup and waiting areas. The office tracks parking stays and separate employee space. Taxi and rideshare demand is simulated. CM controls vehicle destinations.

[Read the offline test report](Review/Offline-0.6.34.txt) · [Check remaining work](Milestones.md)

## Airport Pack 0.6.33 · Previous offline test build

**Use a copy of your city.** This build saves layout v18. Keep the original for rollback. The tests run outside CM.

- On a modular runway, provide compatible taxi links and spare stands for up to three aircraft. The runway panel offers overnight scheduling, optional seasonal surface forecasts and an emergency landing request during approach. Select Dry, Rain or Snow to override the local simulation.
- Spare seats count after takeoff across the assigned stands. Passengers at a new modular airport may wait until its first flight departs. The primary service carries the named manifest. Additional aircraft carry aggregate traffic.
- Connect the upper underground walkway to a terminal lift or escalator. In districts with main halls, underground shops need a route to an open hall to receive trade. A standalone mall can trade from a local path. Upstairs, tracked passengers visit counters and wait for food preparation.
- Pick up placed furniture with **M**, rotate with **R**, then click to place. Add an observation deck to a side gallery. Select both endpoints for tram, subway and walkway transfers.
- The Jobs panel separates observed employee commutes from passenger entries. CM retains control of trip assignments.

[Floor plans for all 34 halls](FloorAtlas.svg) · [Milestones](Milestones.md) · [Delivery ledger](Progress.md) · [Offline checks](Review/Offline-0.6.33.txt)

## Airport Pack 0.6.32 · Previous test build

**Use a copy of your city.** Saving writes layout v16. Earlier builds cannot read the new layout. Keep your original save for rollback.

- **Passengers** can stop at an eligible shop in the left airside gallery. Their ticket shows the purchase. Shops with unsettled purchases can change tenants after daily settlement. Reported tenant costs are estimates. Up to two observed travel modes appear when CM reports an approach near the entrance. A passing vehicle cannot issue a ticket.
- **Connections** use the inbound baggage belt before recheck. Cancelled services reduce seats. Passengers with a changed gate retrace their route to a shared junction.
- **Service controls** set the interval between pushbacks. Reset to auto clears both timing overrides. Automatic modular gate agreements charge the district rate on active days. Manual exclusive leases charge only at the reserved gate.
- **Operations** now holds aircraft for blocked ramp equipment and technical repairs. Check the board for the reason. Preventive maintenance resets the cycle counter. Repair becomes due at 20 cycles. Local rescue facilities shorten the delay. Blocked arrivals divert off map after two holding circuits.
- **Terminals** have 32 floor and ceiling treatments. Entry kiosks and airside security portals each add processing capacity, up to four per type. Lift passengers wait for open doors. Lighting responds to the local hour.
- **District office** models stays of one to seven days. Parking estimates use the final observed mode for tracked travelers and a separate estimate for generated visitors. Specialist work requires a qualifying movement and the required facilities.

[Milestones](Milestones.md) · [Checkpoint history](Progress.md) · [Offline test report](Review/Offline-0.6.32.txt)

CM stayed closed. The existing gallery predates these changes. Live rendering, sound, traffic behavior, save migration and performance still need in-game verification.

## Airport Pack 0.6.31 · Offline test build

**Use a copy of your city.** The layout writer now uses version 11. The loader retains branches for older layouts. Earlier releases cannot load a layout saved by 0.6.31. The shop ledger also advances to version 2.

- **CM residents** shows a recent car, bus or rail observation when the traffic slot, home, household, building date and terminal match. This is a transient observation. CM controls the actual trip.
- **Flight board** shows numbered services and distinct Terminal D gates. Check the service order for the tracked manifest and temporary runway inspections. The seat limits are simulation assumptions. Daily aggregate traffic still uses the separate capacity model.
- **Ground operations** shares a crew per district. Open GSE facilities add crews. A local deicing truck speeds up snowy turns. Inspections wait for a clear runway and end automatically.
- **District office → Contracts & boarding** sets the retail share for future sales. Eligible presidential and emergency circuits must finish before they count. Set the board language here. Spoken calls remain in English.
- **Arrange floor** adds a first-class suite and charging counter. Press Delete over a placed item to remove it. Undo restores up to 24 floor edits per hall during this session.
- **Transfers** distributes connecting demand across open lines that meet at a terminal. Each leg still has its own shuttle. Inter-floor routing checks both landings and supports lift-only searches.

See the [checkpoint log](Progress.md) for open requirements and the [offline report](Review/Offline-0.6.31.txt) for verification. No live city has been run for this build.

## Airport Pack 0.6.30 · Operations and terminal interiors

**Offline test package. Back up the city before saving.** This version reads layouts 1–9 and writes version 9. Older builds cannot read a version 9 save. CM was kept closed during validation. See [the complete scope and remaining work](Milestones.md).

- Open **Operations → District office** for 12 months of district statements. Select a month to review passenger and bag totals, recorded landings and departures, late service days, gate leases, fuel, retail, parking, payroll and maintenance. Fees and costs are gameplay values. Parking estimates use a fraction of daily departures and the modeled parking capacity. Linked CM jobs are charged at $42 each per service day. Satisfaction and stars estimate the effects of delays, cancellations and slow traffic.
- **City budget** defaults to the existing concession credit. Selecting **Income and expenses** posts the rest of that district’s net result at the next daily close, including losses. Retail income is counted once. Rates and contracts in effect at settlement apply to that day.
- **Contracts & boarding** offers eight specialist contracts. Each needs the listed open assets in that district and observed departures. A job represents a service payment against a departure. It does not generate a dedicated mission or a new aircraft model. The four freight brands identify contracts with the same rates. English, French, Spanish and Dutch choices change boarding-group text on terminal displays. Spoken calls are English. The 48 boarding clips cover two groups for 24 airlines. Two short tower cues play near control towers. The clips use synthetic Windows voices generated locally.
- Open **Flights → Passengers & airline → Flight controls**. Select a destination, TSA lanes, surface conditions or maintenance. Modular routes can use an exclusive preferred stand and an assigned main hall. A disconnected assignment suspends the service until reconnected or reset. Simulated wind can reverse a route with two suitable ends at a cycle boundary. Variable wind changes every three simulated days. Arrival slots use elapsed simulation minutes. Canceling a slot defers the next arrival while preserving the queue.
- Shared modular taxi segments are reserved before pushback or approach. An arrival waits offscreen during a conflict. Rain and snow extend stand service. Supported aircraft use their modeled wheel positions for touchdown smoke and wet spray. Surface settings are manual.
- **Buildings → main terminal → Interior & shops → Arrange floor** moves an existing bay or adds furniture in side galleries. Point at the floor, rotate with **R**, click to place and right-click to leave. Cyan marks valid footprints. Use **Remove last item** to undo the last addition or return a moved bay to its original position. The main aisles and checkpoint routes are protected. New kiosks and security portals are furnishings. Existing staffed checkpoints do the processing.
- The resident register follows a tagged case from the check-in belt through sorting to its assigned aircraft bay. Boarding requires a matching load for checked bags. The terminal shows moving trays and sliding glass doors. CM curb traffic samples count observations of cars, buses and trains near entrances. They measure congestion and never issue passenger tickets.

### Boarding and passenger recovery in 0.6.29

The previous test build introduced M01 and M02.

- **M01** limits a stand to one new resident per second of aircraft service time. A bridge must also have room at its entrance. Photo holds pause boarding and bridge movement. Release resumes the stop. Rebuilding the same occupied stand preserves its boarding clock. A change of stand, bay or aircraft returns an interrupted crossing to the gate.
- **M02** adds **Buildings → select a main terminal → CM residents → Next waiting**. Check this list even when the terminal has no runway or is closed. It shows the reason for a wait and keeps the ticket and bag tag when service changes. Existing tickets stay on a held service. New or displaced passengers prefer an open service in the same hall, then the shorter line. Connecting the hall resumes waiting trips automatically.

For the current status of gate walks, see [M03](Progress.md).

### CM resident journeys

Keep a backup of your version 8 layout when trying the new controls.

Open **Flights**, choose a runway and select **Passengers & airline**. Select a stage count to inspect a ticket, its bag tag, service day, assigned airline and gate, and any purchase. Queued tickets keep their IDs across service days and saves. Completed tickets remain available until the next service day. In a connected main terminal, choose **See inside terminal** and click a sampled passenger or carousel bag close to the camera.

- **Airline** cycles through the terminal’s check-in operators. **Gate** cycles through compatible modular stands. If a choice would prevent another runway from operating, service falls back to an available stand. Classic routing keeps automatic stand selection.
- **Flights** cycles through automatic frequency, 75%, 100% and 125%. Frequency affects capacity and the interval between aircraft from the next service day. **Reset to auto** returns all three settings to automatic.
- **Operations** controls check-in, TSA, customs and baggage staffing across the network. Waiting passengers carry over. Departure and reclaim backlogs add up to five simulated minutes per day, capped at 45. Delays recover by up to eight minutes per day. The additional time is spent on the ground.
- Checked bags use the passenger’s ticket number. The register assigns existing concession receipts to completed trips once. A customer contributes a single airport fee through the shop till.

### Following a CM resident

Open **Passengers & airline → CM residents** to follow a named ticket, inspect its CM home and household at entry, and locate the traveler. On a standalone main hall, choose **CM residents** directly. The roster covers the 32 main halls and the domestic and international halls. Existing tickets wait for an eligible service when a connection is missing. A runway without a compatible aircraft stand cannot board residents.

- **Mixed** combines resident tickets with daily simulated demand. **CM only** stops new simulated trips in this district. Previously issued tickets can still finish. The daily register marks simulated travelers with **Sim**.
- **Door only** accepts observed inward CM pedestrian crossings at the departures entrance. **Door + curb** also registers three waiting seats if there’s a nearby surface street in front of the hall. The seats use CM’s bench activity. CM chooses whether residents visit. A seat visitor gets a separate curb label, and the mod starts the walk to the entrance after the seat is vacated. Road proximity alone never issues a ticket.
- CM owns the original commute. Airport Pack validates the CM traffic slot against its home household and records the name and model at handoff. From there the mod moves an airport representation along the terminal route. It can show up to 40 compatible resident models at a time per nearby building. The register continues off camera. A household can have one active ticket at a time. This tracks CM’s household representative, so it cannot distinguish different family members using the same record.
- Check-in, screening, bag handling and gate waits use the same ticket. Held flights pause boarding. Connected modular gates use routes through hall joins and sky tunnels. The aircraft waits for residents to finish crossing the bridge. Other compatible stands board at the gate. Classic layouts still use a direct handoff. Moving or replacing a gate can restart the walk.
- Boarded tickets enter the daily totals once. The roster keeps completed tickets through that service day. A save preserves checkpoint progress. Aircraft cycles restart on load, so anyone still on a bridge returns to the gate.
- The offline tests use simulated CM records and the shipped terminal geometry. Live CM routing, resident turnout, frame rate and visual handoff still need an in-game check.

For focused offline tests run `dotnet run --project Tests -c Release --no-restore -- --service-only` from the project directory.

## Airport Pack 0.6.26 · Main terminals

Choose from 32 new main terminals and place multiple halls in a district. Select **Interior & shops** to change any of eight bays, view sales or connect a raised glass walkway. The halls are game-scale adaptations with shared check-in, screening and baggage facilities.

[Building guide](Main-Terminals.md) · [Terminal photos and floor plans](Review/Terminal-Architecture-32/README.md) · [Offline test report](Review/Terminal-QA-0.6.26.md)

Use a copy of your city. Version 0.6.26 introduced format 6 for layouts containing these hubs.

## Airport Pack 0.6.25 · Terminal elevators

Walk into the elevator marked **Check-in + TSA** on the upper shopping concourse. It brings you to the main floor between check-in and screening. Turn around and enter the same car below **Underground Concourse** to return. The doors close while the camera switches between the underground and surface views.

For custom layouts, the lift is on the arrivals side of either TSA terminal, 13 m right and 6 m toward the curb from the building center when facing the gates. Keep the upper 8 m square under that point free and place an upper walkway directly beside it in the same district. The elevator appears automatically when walking. It leaves existing shops, stations, tunnels and garages in place. Opening or closing the terminal takes effect on the next walk.

## Airport Pack 0.6.24 · Main terminal floor

Under **Roads → Airport Pack → Terminals**, choose **Domestic Terminal • TSA** or **International Terminal • TSA & CBP**. Both use a 72 × 48 m footprint with side connections for additional halls. Select a placed terminal and choose **Walk inside** at check-in or **Walk arrivals** at baggage claim. Use WASD to move, drag or use the arrow keys to look around, and press Backspace or right-click to return. While walking on the upper underground concourse, **M** transfers you to check-in at the nearest open TSA terminal in the same district.

Each hall has six airline islands, twelve numbered counters, three standard screening lanes and a TSA PreCheck lane. Passengers stop at the desks and document readers. Arriving passengers walk around the moving baggage carousel. The international hall adds passport control and bag recheck capacity. The equipment is scenery. Carrier codes are assigned by stand for atmosphere, while aircraft and movements come from the simulation.

## Airport Pack 0.6.23 · Escalator atrium

Walk between the two underground concourses beneath a vaulted ceiling with suspended ring lights. The landings have wider openings, signs facing both ways and a compass rose overlooking the lower level. Existing two-level escalators use the new hall when loaded. The green marker still indicates the boarding lane.

## Airport Pack 0.6.22 · Concourse elevators

The two-level elevator has new lobbies, center-opening doors and a light that travels with the cabin. Walk up to the entrance, stand near the middle of the cab and watch the floor display. The opposite doors open on arrival. The buttons are visual details and the ride remains automatic. Existing two-level layouts use the new model when loaded.

## Airport Pack 0.6.21 · Optional city roads

Select **Regional airfield**, **City gateway**, **International hub** or **Terminal D** after placement and choose **City access**. The yellow marker sits at the public entrance beyond the parking spaces. Leave it alone to run an isolated airport. To connect, confirm the quoted price for a 72 m two-way city street or draw a surface street yourself using **Roads**. For an end-on connection, aim straight at the marker and stop about 4 m short. A cross street can also meet the driveway along its near sidewalk. Use dry, level land.

A cyan marker means the street meets the entrance. Extend it to a developed neighborhood or the map boundary. A cyan line shows a verified CM route. **Outside arrivals** requires an inbound driving path from a road end facing out of the map within 24 m of its edge. **City route** checks up to twelve nearby streets serving built lots. An isolated stub earns no route bonus. These routes contribute to simulated airport demand. The game owns the public street and the mod does not inject commuter vehicles. The private driveway and drop-off lanes are model geometry. If you move, upgrade or remove the airport, edit the old public street with **Roads**.

## Concourse walkthrough and concessions (development build)

Open **Transit → Paths & shops**. Finish placement with **Done**, then click a shop in plan view. During a walk, click a storefront to open the same report. Drag to look around. Right-click or press Backspace to close a report, then again to leave walk mode.

Each airport shares one daily shopping budget among stores with a walkway in that district. Passenger traffic, store category and opening a new outlet affect transaction counts. Prices and demand are simulated. The airport earns a player-adjustable share of gross sales (12% by default), credited to the city budget once per game day. An idle airport generates no sales. The report shows transactions, gross sales, average sale, the airport's share and total district income. Removing a store retires its individual records. The airport keeps the revenue it has already received.

Use **Lower −14 m / Go upper** to change the floor you are editing. Each floor has its own walkways, shops and sales records. An elevator occupies one square on both floors. An escalator pair occupies two consecutive squares on both floors. Rotate with **R**. Place the lower walkway at the green end and the upper walkway at the gold end, on opposite sides. The connection opens when both paths are in place. Erasing any part removes the whole connection. **Undo** restores both levels.

Select **Walk here** and click a walkway. Step onto the left escalator or walk to the center of a lift, wait for the opposite doors to open, then walk straight out. Return to the underground editor with **Backspace**. **Surface view** restores the city view and normal sound. Leaving the tool also restores the camera and audio.

In **Buildings**, select **Walk inside** to explore an airport building at eye level. The camera starts on a verified floor and follows the placed model, including open passenger galleries at the same height. This uses the existing interiors. It does not add access to every room or story. Towers start in the control cab. **WASD** moves, **Shift** speeds up, and arrow keys or dragging turn the camera.

Single-level saves remain readable. Once you save an upper floor or a vertical link, the city requires this development build or a newer build that supports concourse format 2. Keep a copy before updating.

## Airport Pack 0.6.20

Build a straight walkway and add shops to one side. At intervals along the opposite wall, the creator fits seats, planters and framed travel artwork. The seats move out of the way if you build an entrance there. In walk mode, overhead signs point toward the next two types of destination along a connected path.

Look for pastry cases and wood floors in cafés, illuminated display shelves in boutiques, and new finishes above each storefront. [See eight offline views](Screenshots/README.md#underground-shops) of the concourse.

## Airport Pack 0.6.19

Open **Underground Creator → Paths & shops** and draw a walkway inside an airport district. Pick from [64 shops and ten airport selections](Vendors.md). You can mix selections in the same concourse. Shops and lounges turn toward a neighboring path. Use **R** to orient vertical links.

Choose **Walk here** and click a walkway. Move with **WASD**, hold **Shift** to walk faster and look with the arrow keys or a left drag. Take the left escalator up, cross the landing and ride the other side back down. Right-click or press **Backspace** to return to the editor. The original one-tile escalators in older layouts retain their viewing landing. Replace them with new two-tile escalators to reach another floor. Use the separate **Travelator** tool to link buildings.

These test builds have had offline checks only. Save a copy of your city before using new shop tiles. Versions before 0.6.19 cannot read the new tile IDs.

## Airport Pack 0.6.18

**Airport placement and rotation** keep the preview visible while you use the catalog. The three complete layouts turn around the center of the footprint. Press **R** for a quarter turn or use **Turn 15°** and **Turn 90°**. The angle appears beside the placement message.

The preview starts at the center of the screen if the pointer is over the catalog and terrain is visible there. It follows the pointer over terrain, including distant ground at airport zoom levels. Only a click on the map places the design. Use **Free** to turn off snapping.

## Airport Pack 0.6.17

**Ground clearance** now checks the grass and tree meshes around airport surfaces, including rotated edges, runway turns and connecting halls. Vegetation stays hidden while covered by any piece. Moving or deleting the last piece restores the original plants if CM still owns their slots.

When you click to place or move a surface asset, the builder checks terrain heights between the preview samples. A small ridge can raise the final placement slightly above the preview. Existing saved elevations are preserved. Move and place an older slab again to resurvey it. Only confirming **Level land and build** edits the terrain.

## Airport Pack 0.6.16

**Surface placement** works without a road or a pre-painted district. Choose **Roads → Airport Pack → Airports → City gateway**, click **Free** to turn off snapping, then move the pointer over the map. **Grid** turns snapping back on and cycles through spacings. Rotate with **R** or the turn buttons.

- A cyan outline means you can build. The active airport district grows to cover the rotated footprint when you click. Moving or removing an asset leaves its district tiles available for reuse.
- With **Level land** off, surface assets sit above the highest sampled ground or water level. Retaining walls extend supported pavement edges toward the ground. Very steep slopes can leave gaps or put adjacent pieces at different heights.
- Amber means you can review an optional permanent terrain change. Red keeps the preview visible and explains the conflict, such as crossing a map edge or another airport district.

Roads still matter for CM passenger routes and workplace access. Underground links and walkways use their own district and clearance rules.

## Airport Pack 0.6.15

**Fly one circuit** starts Air Force One from its placed position on an open runway. The jet lines up, accelerates, flies a banked circuit, lands and taxis back. Place it near a threshold facing down the strip for an immediate roll. If it faces out over the end, it turns first. The button also works on short and crossing runways using scaled distances.

A manual flight takes priority over scheduled traffic on that runway. An active scheduled aircraft away from the stand temporarily disappears and resumes when the runway is released. A closed strip or a second special flight on the same runway blocks dispatch with a message. Manual circuits run independently of traffic ticks, including while city traffic is paused. Use **Return to parking now** to stop a circuit.

## Airport Pack 0.6.14

**Underground concourses**

Open the train icon in a painted airport district and choose **Paths & shops → Walkway**. Click a start and an end to lay a path. Press **R** to switch the bend. Click the same square twice for a single tile. Add a coffee shop, bookshop, duty-free store, lounge, garden or lift beside a path. Rooms face an adjoining path automatically. When several sides are available, **R** changes the preferred entrance. Use **Erase** for individual tiles and **Undo** for edits in the current session. [Preview the concourse and shops](Screenshots/README.md#underground-concourse).

The two concourse levels use 8 m tiles and support branches and junctions without requiring a second terminal. Escalators and elevators carry the walking camera between floors. Concourse visitors use the pack’s local simulation. Native city passenger connections use the separate transfer tools. Keep each floor clear of transfer tunnels at the same depth.

Cities from before the concourse feature load with an empty plan.

## Airport Pack 0.6.13

**Connected terminal buildings**

Select a regional terminal, choose **Expand building**, pick a side and add **Baggage claim hall**. Expand that hall on the same side with **Panorama lounge**. Each addition leaves room for a 6 m glass passage. Open **See inside** to view the doorways. [See the row and the interior](Screenshots/README.md#connected-terminal-buildings).

Existing parallel buildings can also join automatically. Keep the side walls within 12 m, the bases within 20 cm of the same height and the side entrances roughly aligned. Keep the passage clear and inside one airport district. Touching walls get a shared doorway. Closing, moving or removing a neighbor restores the wall. Connected wings join the stand’s passenger network.

Side connections work on the three starter terminals, the three vaulted halls, both gate concourses, executive aviation, baggage claim, lounge, both TSA and both customs halls, recheck, passport control, coach station, rental cars, operations, air medical, flight school and airport police.

## Airport Pack 0.6.12

**Curved runway connections**

End a straight parallel taxiway within 24 m of a runway end. Leave 0.75 to 32 m between pavement edges. The pieces must be in the same district and within 35 cm of the same height. Allow room for the bend along the straight approach. Short end sections can borrow space from joined straight sections. A free end between two qualifying strips can serve both.

The yellow line follows the aircraft turn. The white runway edge opens at the junction and the taxiway has a holding mark before the turn. The same geometry is rebuilt when a city loads or the layout changes. Existing nearby exits take priority. Modular flights still require a compatible connected stand and normal service conditions. [See both layouts](Screenshots/README.md#runway-turns).

## Airport Pack 0.6.11

**Helipads**

Open **Airfield** and search for **helipad** to see the original rescue pad and 20 new landing sites. Search for **White House** or **Marine One** to find the South Lawn with its presidential seal. The other sites include hospital roofs, urban towers, piers, rescue bases and training pads.

Each new site starts with a parked helicopter. Select it and press **Fly one circuit** to leave the pad, fly the local loop and land at the same height. **Return to parking now** ends the circuit early. Leave clear space around the departure path. Each open pad contributes five support points.

[Helipad photos](Screenshots/README.md#helipads) · [Asset names and IDs](Helipads.csv) · [Modder notes](Helipads.md)

## Airport Pack 0.6.10

**Flight controls**

Watch the flaps extend before departure and move farther down on final approach. After touchdown, equipped aircraft raise their spoilers and deploy reverse thrust. Concorde uses elevons and hinged exhaust buckets. The Vision Jet has a V-tail, and the helicopters tilt their main rotors in flight. The timing follows the simulated flight phase and runway distance. Deflections and hardware are visual approximations. [See the offline close-ups](Screenshots/README.md#flight-controls).

**Build a working custom airport**

1. Paint a district on level land. Place the 960 m runway, then turn a 32 m taxiway 90° and bring its end up to the long edge of the runway near the midpoint. Wait for **Runway snap**. Leave the grid on for snapping. **Free** disables it.
2. Add a taxiway intersection, a second 32 m taxiway and a jet stand, end to end. Turn the stand so its green pin meets the taxiway. Green marks aircraft connections, cyan marks passenger connections and white marks joined pins. An intersection needs a junction piece. Crossing two straight taxiways does not connect them.
3. Rotate the glass jet bridge 90° to connect the cyan end of the stand to a Regional terminal. On the default axes the centers of those seven pieces are at 0, 34, 60, 86, 126, 161.5 and 183.5 m along the same perpendicular line. This terminal includes screening. Larger halls may need a separate TSA module. Equipped passenger gates can join the hall directly. The 747-8F freight position can operate independently.
4. Open **Buildings** and select the runway. Green traces the arrival and yellow shows the departure. The daily schedule starts once the route, aircraft size and facilities are valid. **Hold at stand** parks the model for photos. **Release flight** resumes its cycle. One flight reserves one stand per runway. The three bays of Terminal D share one reservation.
5. For city access, place an ordinary surface road along the terminal curb and connect it to the street facing a coach station, parking garage or rental center in the same district. A verified CM sidewalk or driving path draws in cyan and boosts airport access. Citystate supplies the street paths. Airport Pack handles aircraft movement and local passenger counts. These routes do not create city traffic agents or provide aircraft separation. Leave room for wings and avoid blocking the pavement.

New standalone runways use **Modular**. Existing layouts load in **Classic** and can switch per runway. The three airport presets keep Classic routing. Back up a save before upgrading. The new layout file stores routing and photo holds and requires this version to reopen.

**Supersonic aircraft** · Select [British Airways Concorde](Fleet/concorde.png) or the [Boom Overture concept](Fleet/overture.png) on a heavy runway with a vacant heavy or Code F stand. Both have four working exhaust outlets. Concorde has twin nose wheels, eight main wheels and a two-wheel tail bumper. Its nose is modeled in a fixed ground pose. Overture's gear is illustrative.

## Airport Pack 0.6.8

[View the tower, jet bridge and Marine One close-ups](Screenshots/README.md#airport-pack-068)

- Five control tower interiors pair distinct floor patterns with staffed consoles, moving radar tracks and routes for controller rounds. Each tower keeps the same layout across placements.
- Glass jet bridges have side posts, open passages through the rotating ends and aligned floors. Boarding groups clear the bridge before it retracts.
- Marine One has six detailed wheels with separate nose and main tire profiles, inset hubs, brake lines and linked struts.

## Airport Pack 0.6.7

[See Marine One’s flags and the engine vapor previews](Screenshots/README.md#airport-pack-067)

Dispatch a helicopter or watch a runway departure to see exhaust vapor. Look behind the engine outlets as power rises. Vapor fades at shutdown and stays off on static aircraft and during gate service. The simulation uses 142 outlets across 63 aircraft plus the two outlets on the helipad rescue helicopter. Each active aircraft uses a single dynamic mesh within 1,265 m of the camera.

Marine One’s two flags follow the engine covers with the stars facing forward. Marine One and Air Force One share a single-layer flag pattern with 50 five-point stars and 13 stripes.

## Airport Pack 0.6.6

[Six views of Marine One](Screenshots/README.md#airport-pack-066) · [Photo references](References.md#marine-one)

Marine One now has a dedicated VH-92A Patriot model. Look for the raised tail rotor, starboard stabilizer, paired wheels and lettering along the side fairings. The existing `marine1` selection and flight controls carry over. The images show the exported mesh under Blender lighting. This version has been tested offline only.

## Airport Pack 0.6.5

[Close-ups of all ten helicopters and the tram](Screenshots/README.md#airport-pack-065)

The helicopters have new cabin profiles, transparent windshields, instrument panels, seats and door hardware. The two-car tram uses separate glass panes in the cab, passenger windows and sliding doors. Look through the windows to see the seats, lighting strips and handrails. These previews use offline Blender lighting. The build and mesh tests passed, and the game has not been run for this update.

## Airport Pack 0.6.4

[All 14 model renders and both panel previews](Screenshots/README.md#airport-pack-064) · [Ten helicopters](Screenshots/Fleet-064.jpg) · [Tram and Air Force One](Screenshots/Detail-064.jpg)

**Special flights.** Open **Build → Special flights** or use **Roads → Airport Pack**. Place a helicopter or Air Force One inside an airport district. Open **Flights**, select its row and choose **Fly one circuit**. Use **Locate** to follow its position or **Return to parking now** to end the trip. The aircraft parks at the original placement when the flight finishes or the save reloads.

- All ten helicopters, including Marine One, lift vertically, circle and land. Leave space around the rotor and along the flight path.
- Air Force One can start on the runway. For an apron departure with pushback and taxiing, park at least 105 m beside an available heavy runway in the same district and within 2 m of its elevation. Without a suitable runway, a standalone prop uses its own heading for a scripted takeoff. Keep a flat, unobstructed strip of about 1 km ahead of the jet. These routes have no obstacle detection.

**Tram.** The two-car shuttle has a sloping windshield, wipers, a destination display, paired lamps, roof vents, a flexible gangway and paired sliding doors that open during station stops.

**Dashboard.** Use **Buildings** to filter and manage placements, **Operations** for staffing and airport jobs, and **Flights** for runway status and dispatch. **Build** searches the catalog in the same panel.

The release build, asset checks and offline simulation tests passed. The images above are Blender renders and sample panel layouts. This version still needs in-game verification.

## Rescue helicopter and jet exhausts in 0.6.3

| Rescue flight | 747-8 exhaust |
|---|---|
| [![Rescue helicopter flying over Chicago](Screenshots/Chicago-063-Flight.jpg)](Screenshots/Chicago-063-Flight.jpg) | [![Bypass duct and core nozzle](Screenshots/Chicago-063-Outflow.jpg)](Screenshots/Chicago-063-Outflow.jpg) |

[Six in-game close-ups](Screenshots/README.md#airport-pack-063) show the new cockpit, landing skids, tail fan, jet inlets and exhausts. The rescue helicopter spins up on the pad, lifts, banks into its circuit and settles back onto the skids. Its proportions draw on [Airbus H145 drawings](https://www.airbus.com/sites/default/files/2025-01/3061-s-00-rev1_2.pdf#page=6).

Look behind an active jet for a rotating turbine stage inside the core, a recessed bypass duct and a tapered exhaust plug. The geometry follows the [two airflow paths in a turbofan](https://www.grc.nasa.gov/www/k-12/VirtualAero/BottleRocket/airplane/turbfan.html). Fuel service panels under the wings of supported jets are visual details. The pack does not simulate fuel flow or consumption.

## Engines, landing gear and sound in 0.6.2

| 747-8 engine | Main landing gear |
|---|---|
| ![Swept fan blades and spinner](Screenshots/Chicago-062-Engine.jpg) | ![Twin wheels and brake assemblies](Screenshots/Chicago-062-Wheels.jpg) |

*In-game close-ups of the 747-8 taxiing in the Chicago review city.* [Wider view](Screenshots/Chicago-062-Taxi.jpg). Compare the exported models in Blender with these views of the [747-8 intake](Screenshots/Model-062-Engine.jpg), [main wheels](Screenshots/Model-062-Wheels.jpg), [Learjet](Screenshots/Model-062-Learjet.jpg) and [Skyhawk](Screenshots/Model-062-Skyhawk.jpg).

Follow a flight to see the fans or propellers turn. Jet intakes have a rounded lip, a recessed fan, swept blades and a marked spinner. Propeller aircraft have new cowling details. Seven wheel designs cover the fleet, with tread grooves, bolt circles, valves and painted alignment marks. Fan speeds are limited for readability at game frame rates.

Listen near an active runway for a steady engine tone, a separate departure pass and alternating landing effects. Inside passenger halls, distant engines recede behind voices and rolling luggage. A nearby flight at a connected stand can trigger a gate chime. Vehicles and trains quiet down when they stop. The sound mix follows the camera and the nearest active aircraft. These are original effects made with Sound. A live test verified wheel rotation and signal from the turbine and airfield channels on a taxiing 747-8. The full mix still needs a listening check.

## Inside the airport in 0.6.1

![Passengers in the departures hall](Screenshots/Inside-061-Concourse.jpg)

[See the live flight board at passenger height](Screenshots/Inside-061-Live-departures.jpg). These are unedited frames from the Chicago demo.

Follow a passenger through the departures hall to see the terrazzo floor, check-in kiosks, queue lanes, planted charging tables and hanging gate signs. Digital screens cycle through the district’s runways in groups of five. They show the aircraft type, reserved stand and current movement. A dash means there is no assigned stand. Stand codes use placement numbers and can change when you edit the layout.

Follow a runway flight through touchdown and takeoff. The wheels turn with ground travel. Retractable undercarriages fold during climb and deploy on approach. The Skyhawk, Archer, SR22, Caravan, DA40, Twin Otter and SkyCourier retain their fixed gear. Working service vehicles and the responding fire truck roll on separate wheels. Parked catalog pieces remain still.

Move the camera closer to hear the apron, passenger hall and trains. Moving propeller aircraft also turn their blades. The nearest active aircraft supplies the engine sound, with separate loops for piston aircraft, turboprops, light jets and airliners. These sounds are original effects made with Sound. The engine pitch and volume are approximate. The game package contains no trailer music.

## Manage a working airport

![Airport overview with map, aircraft and departures](Screenshots/Management.jpg)

Open the **airplane** above the lower-right toolbar. The **train** beside it goes straight to the Underground Creator. Open **Roads → Airport Pack** for the full asset catalog.

- **Overview** shows a north-up map of the selected district. Gold planes follow the flight models. Click one to move the camera to it, or click a point on the map to frame the area. Aircraft outside the map stay at the edge until they return.
- **Departures** shows four runway assignments per page. Watch the status change from approach through taxi, pushback and climb. Select a row to locate the aircraft or its runway. **All flights** opens the full list and links to runway settings. The board reports flight phases. It does not predict departure times.
- **Rename** sets a title up to 50 characters for the current district. Save an empty title to restore Airport Pack. **Next airport** switches districts. Use **−** and **+** or drag **Resize** horizontally. Click the percentage to reset. The city save stores district names and the shared panel size.
- Click a terminal in the world to inspect its building controls. Click an elevated link to inspect its service. Use **Transit** to pick underground links, **Buildings** to manage individual facilities and **Operations → Airport jobs** to assign workplaces.
- **See inside** lifts the roofs on supported halls in this district. Choose **Restore roofs** to return to the normal view. For one building, select it in **Buildings** and use **See inside terminal**.
- Watch for travellers walking along the concourse, paired entrance doors, carousel luggage, boarding passengers and apron staff. At equipped gates, the jetway retracts, the aircraft pushes back with its tug and the stand resets for the next service cycle.
- **Airfield → Helipad** places a marked 26 m pad and a rescue helicopter with an animated main rotor and tail fan. Leave clear airspace for the local flight loop. The helicopter does not respond to city emergency calls.
- In Classic mode each active runway tries to reserve a nearby matching gate or compatible free stand. Leave an open corridor between runway, parallel taxiway and stand. The flight follows a curved approach to the stand, waits, pushes back, taxis out and takes off. Without a suitable stand the runway uses its shorter turnaround loop. Placed aircraft displays, parking props and scenery stay in place.

## Towers and parking

[Compare the five tower designs](Towers.png) and [ten garages](Garages.png). See the [building contact sheet](Buildings.png) for more model previews. The sheets are offline renders. The images below are from Citystate.

| Control tower | Parking and transit |
|---|---|
| ![Tower campus](Screenshots/TowerCampus.jpg) | ![Parking hub](Screenshots/ParkingHub.jpg) |
| ![Tulip tower base](Screenshots/TowerTulip.jpg) | ![Underground garage](Screenshots/UndergroundParking.jpg) |

Place any of five above-ground garages from **Connections**. In **Transit**, the five garage thumbnails build underground parking. Select a design, press **R** to rotate and click a clear, level site. To connect either kind to the terminal, choose **Subway** and place one entrance near each building. Keep other passenger facilities farther from the entrance than the intended garage. Check the selected building name before placing each stop.

## Hotel and service buildings

![Aeris hotel and its two panoramic lifts](Screenshots/Aeris.jpg)

At the hotel and annex, look through the windows to see furnished guest rooms. Two glazed lifts stop at different floors, room lights change in groups and porters move carts along the curb. Travellers pass through the lobby. The lights and lifts run on local timers and do not measure room bookings.

At the cargo and equipment buildings, watch the shutters rise before the dollies roll forward. The inspection barrier pivots, the guarded gate slides apart and trays move through the TSA scanner. [Check activity for each design](Activity.md).

## Connect terminals

![In-game Underground Creator with nine routes and a selected line](Screenshots/Underground.jpg)

The 6 × 5 km review city has 1,114 placements across four main terminal campuses, cargo aprons and an interchange. In the test, eight runways reserved separate stands and nine links carried 1,650 simulated transfers. [See the terminal network](Screenshots/Network.jpg).

Click the **train icon** on the main game screen in a painted district. You can also open **Roads → Airport Pack → Underground Creator** or use the flight board. Each route builds its own two entrances and the spans between them. Selecting a link component or underground garage in the catalog opens its construction tool.

**Transit** opens an isolated cutaway. Choose **Manage links** to inspect transfer lines. The clickable route map is available in **Surface view**. Select a line on the map or click a service in the cutaway. Cycle **Both levels** to isolate the subway or walkway. **Find train** or **Find travellers** moves the camera to the current service. Select **Surface view** to return to the city.

![Open subway station and track](Screenshots/BelowGrade.jpg)

1. Choose **Subway** for an underground train, **Travelator** for a moving walk or **Sky tram** for elevated rail.
2. Click level ground within 240 m of a terminal, concourse, garage or interchange. Check the name in the panel. Select a second spot near a different building, 48–2,000 m from the first. The route stays in one district. Leave both entrance footprints and any elevated alignment clear of other structures.
3. Click to build when the preview is green. Right-click cancels a draft. Repeat for each branch off a main terminal. Each link runs independently so use adjacent entrances for interchange.
4. Use **Previous** and **Next** to select a line. The center button frames the link. On a sky tram or subway, use **Add stop** and click along the existing track near a different hub. Leave 48 m between stations. Build intermediate platforms in any order.
5. Cycle **Stop** to select a platform, **Locate** to find it and **Link** to choose its terminal. The train calls in both directions at distinct, open hubs with runway service. It skips closed stops and turns back at the last working platform. **Peak** shows the busiest segment against its daily capacity. A passenger who stays on the same train counts once toward ridership.
6. **Remove stop** removes an intermediate platform. **Remove line** on either end dismantles the entire line after confirmation. Moving walks keep two stops and separate **Locate A** and **Locate B** buttons.

A white marker follows the service on the surface map. A yellow line marks the selection, cyan marks other open lines and gray marks inactive routes. Open a runway and two different passenger facilities for service. The flight board counts connecting passengers served by each link in the airport simulation. Trains run 8 m below or above grade. Walkways use a separate level 14 m below grade. This version builds straight spans. Check intersecting routes at the same depth yourself. Underground mode filters the camera to the cutaway and interface. Closing the panel restores the previous view. City terrain and native commuter paths stay unchanged.

The Chicago-scale demo is a staged test city with separate saves. It leaves your city layout up to you. Version 0.6 reads the previous two layout formats and writes version 3, so keep a backup before upgrading.

| [Lift the terminal roof](Screenshots/OpenHall.jpg) | [Watch a pushback](Screenshots/GateClose.jpg) |
|---|---|
| ![Exposed upper hall](Screenshots/OpenHall.jpg) | ![Jet bridges retracted during gate service](Screenshots/GateClose.jpg) |

## Airport staff in 0.6.0

The pack selects resident rigs with close-fitting clothes for staff. The 0.6.0 photos were taken before the final fit adjustment. Baggage handlers and controllers now use the cargo handler’s base model. Check-in and screening staff use the operations supervisor’s base model. It adjusts the shirt under each jacket on a private copy of the character mesh. Reflective tape and pockets follow the vest profile as the wearer moves. [See all 18 portraits](Screenshots/README.md#staff-portraits).

![Marshaller with reflective sleeves and wands](Screenshots/Marshal.jpg)

Open **Roads → Airport Pack → Ramp** and search **Staff** to place any of 18 employees. Search **Marshaller and wing walkers** for the three-person team. Staff also appear at facilities such as the vehicle gate, inspection booths, hangars and passenger counters.

| Work area | Staff you can place | Airport effect |
|---|---|---|
| Ground handling | Aircraft marshaller, wing walker, baggage handler, fuel operator, catering crew | Ramp support |
| Passenger services | Check-in agent, cabin crew | Passenger access |
| Flights | Airline pilot, air traffic controller, operations supervisor | Airside capacity |
| Inspection | TSA screener, customs officer | Screening or border processing |
| Safety and maintenance | Airside security officer, airport police officer, aircraft rescue firefighter, airport paramedic, aircraft mechanic | Operational support |
| Freight | Cargo handler | Cargo capacity |

The pack reads Citystate’s resident models and animations at runtime. The uniforms add fitted vests, reflective tape, caps, headsets, radios and role-specific equipment. The marshaller signals with two wands. Travellers use a selection of adult Citystate models. The game’s character files stay in the player’s installation. The menu thumbnails and offline 3D viewer use simplified figures, which also serve as a fallback if a compatible resident model is unavailable.

Placed staff contribute to the airport simulation. Citystate employment is handled separately under [Airport jobs](#airport-jobs).

## Rescue and maintenance

![Open rescue bays and aircraft maintenance hangar](Screenshots/Bays.jpg)

The crash response base combines open and closed stalls with a working shutter and moving rescue truck. Slide the camera down to see the equipment racks, overhead trusses and lighting. The regional and widebody hangars have sliding doors and maintenance floors. In [0.6.57](Screenshots/Checkpoints.md), an emergency calls the nearest available rescue crew in the district. Aircraft on approach take priority over inspections and repairs. The smaller Rescue vehicle bay, the Crash response base and Terminal D show a green light only when the shutter is clear. One moving truck represents each station’s active crews. Its animation ends on the apron.

## Ground handling and airfield

![A Boeing 747 at D1 with two passenger bridges, a catering lift, fuel truck and baggage train](Screenshots/Turnaround.jpg)

The [ground fleet](Gallery.md#ramp) has new cab profiles, curved glass, recessed lights and detailed wheels. Look for the rescue truck’s wide cab and roof monitor, the tanker’s catwalk and hose reels, and the catering truck’s lifting deck. Occupied gates dispatch service vehicles on local routes. You can also build crossing runways, fence a district and link Citystate workplaces to airport roles. The [visual catalog](Gallery.md) includes in-game staff portraits and individual model previews.

| [Ground handling](Gallery.md#ramp) | [Airfield and gates](Gallery.md#airfield) | [Security](Gallery.md#tsa--border) and staff |
|---|---|---|
| [![Fuel tanker](Gallery/tank.png)](Gallery.md#ramp) | [![Crossing runways](Gallery/x60.png)](Gallery.md#runways) | [![Guarded gate](Gallery/securegate.png)](Gallery.md#airfield) |
| [![Apron bus](Gallery/shuttle.png)](Gallery.md#ramp) | [![Boarding pier](Gallery/a320bay.png)](Gallery.md#expansion) | [![Airport crew](Screenshots/Crew.jpg)](Gallery.md#ramp) |

[Browse the ramp and aircraft photos](Screenshots/README.md).

**Test status** · This is an experimental build. Citystate loaded 0.6.0 and the test city verified 243 distinct buttons, switching to Tolls & Customs and back, and attaching terminal expansions. The demo loaded 18 of 18 staff rigs and seven passenger car models. The test sampled all eight flight circuits at half-second intervals and checked for nine phases and finite positions. That check cannot detect collisions. The demo also measures service vehicle movement at an A320 gate. The train and airplane shortcuts open the Underground Creator and Airport Management. Offline tests cover geometry, scheduling, service routes and worker allocation. The test city had no employers. Staffing in a populated city, automatic fencing, crossing traffic, lift clearances and the final four staff model substitutions still need playtesting.

## Roads menu

The **Airport Pack** tab uses the existing road designer. The left column groups assets by function, with a count for each category. **Search** looks across the entire library. Try `747`, `Learjet`, `LAX` or `ATC`. **Clear** returns to the selected category. Use **Back** or **Next** for more thumbnails. Click a design for a larger preview, rotate it or change the snap grid, and click on the map to build. Use the **District**, **Operations** and **Flights** buttons for the planning tools.

![Airport Pack inside Roads](Screenshots/Menu-Aircraft.jpg)

| Shelf | Designs | Shelf | Designs |
|---|---:|---|---:|
| [Airports](Gallery.md#airports) | 3 | [Connections](Gallery.md#connections) | 30 |
| [Runways](Gallery.md#runways) | 18 | [TSA & Border](Gallery.md#tsa--border) | 13 |
| [Terminals](Gallery.md#terminals) | 58 | [Support](Gallery.md#support) | 31 |
| [Gates](Gallery.md#gates) | 15 | [Ramp](Gallery.md#ramp) | 41 |
| [Airfield](Gallery.md#airfield) | 43 | [Aircraft](Gallery.md#aircraft) | 54 |
| [Expansion](Gallery.md#expansion) | 8 | [Special flights](Gallery.md#special-flights) | 14 |

Choose any section of the [visual catalog](Gallery.md) to see its designs, operating effects and available upgrades.

The tab does not require Toll and Customs. Menu integration was tested with Toll and Customs 1.26.0 and Metropolis Expanded installed. The fallback layout without Metropolis Expanded has not been tested in this build.

## Optional district planning

1. Open **District 1**. Click two opposite corners on the map. Land is marked in 32 m squares. Add more rectangles for an irregular outline. Only the overlay changes at this step.
2. Choose **Build in district**. Placing a surface asset adds unclaimed tiles beneath it to the active district. Use **Erase land** to remove empty parts. **New airport** starts another district and **Next district** switches between them.
3. Start small with a site about 560 × 256 m. Reserve at least 1664 × 512 m for the international preset, with the long axis parallel to the runway. Include extra space to expand.
4. Under **Buildings** you can move, rotate, duplicate, close, remove or upgrade a module. Occupied land cannot be erased. Each preset moves as one unit. To control every stand and building individually, use the modular pieces.

![District controls](Screenshots/District.jpg)

## Runways, taxiways and fencing

- **Runways** includes two purpose-built crossing pairs. Each uses two 1,560 m strips at 60° or 90°. Reserve about 1,664 m square, with more room for rotation. A pair shares one schedule. Modular stand routes can use either strip. Runway-only loops alternate strips. Separately placed overlapping runways do not merge.
- Use **Runway entry 45 m strip** over a straight section of the 45 m wide runway, facing the taxiway. Leave the thresholds clear. Use the T junction, wide bend, rapid exit and holding point to connect the apron. Rapid exits are arrival only and require a connected return entry. In Modular mode the planner follows the sampled bends and joined centerlines.
- **District → Fence boundary** places up to 256 panels at a time around the painted district. Repeat for a large airport. Check corners, roads, gate access and any skipped wet or sloping sections. Use **Airfield** to fill gaps with 16 m and 32 m panels, a corner or a guarded gate. Remove or move affected panels before extending a boundary. Existing panels remain when you paint more land.
- A fence crossing the route of an Airport Pack service run or traveller group keeps it at its starting point. The guarded gate also blocks these routes. These checks do not rewrite Citystate pedestrian or road paths. Keep public paths outside the secure perimeter.

| Guarded gate and perimeter fence | Taxiway pieces shown separately |
|---|---|
| ![Guarded airside gate](Screenshots/Security.jpg) | ![Taxiway turn, exit and junction](Screenshots/TaxiwayPieces.jpg) |

## Airport jobs

Build road-connected offices, shops or industry inside your district. Under **Flights → Airport jobs**, select **Link district workplaces**. The lot center determines district membership. The panel counts actual positions and workers at completed lots.

| Workplace | Airport role | Effect when staffed |
|---|---|---|
| Office | Operations and screening | Helps runway operations, TSA and border processing |
| Retail | Passenger services | Improves passenger access |
| Industry | Cargo and maintenance | Improves ramp support |

Citystate supplies jobs, hires residents and manages commuting. The mod assigns those existing workers to airport roles up to the modules’ staffing needs. It adds no job slots to the city and does not change household destinations. Each worker can contribute to one runway per day. Use **Refresh** to check vacancies and **Unlink district workplaces** to turn off the assignment. Operating bonuses update on the next city day.

## Grow a terminal in stages

1. Start with **Terminals → Regional terminal** or **Expansion → Grand departures hall**. Leave space on both sides. The raised road goes on the entrance side and the gates face the runway.
2. Open **Buildings**, select the building and choose **Expand**. Pick a side and a design. Left and right are relative to a person facing the entrance. Move onto the map to see the preview. Click to add one independent piece or right-click to cancel.
3. From the regional terminal, add a flying club hangar or a grand hall. For the three-arch hub, attach **International arrivals hall** to one side of Grand departures and **Security atrium** to the other. Each span adds 56 metres. Select the original hall again to build off its other side.
4. On the airside, attach a boarding pier or extend the **Skybridge concourse** as many times as needed. Finish with an A320, 747, A380 or 777 stand. Widebody stands are 96 m across. Leave one 56 m bay free between piers to give widebody stands 112 m between centerlines.
5. On the curbside, attach one **Departures viaduct** to each grand hall. Choose an outside viaduct and add the matching access ramp on its free side. The ramps and their vehicles are airport scenery. They do not route city traffic.

Expand keeps the original module, angle and district. The new piece must clear the terrain at the existing floor height. Red outlines indicate a blocked fit. Expand checks other Airport Pack footprints except apron paving. Check for city buildings and roads yourself. Moving or removing a module later leaves its neighbors where they are. The three complete layouts remain single pieces.

![Expand an existing hall](Screenshots/Expand.jpg)

## Cars and parking

The ten garages, rental rows, raised departures road, Terminal D and three complete layouts have 695 passenger-car positions between them. They use Citystate passenger cars when compatible models are available. The mod places them as scenery. Citystate keeps control of traffic and passenger movement. The offline previews and any placements without compatible game models use custom fallback cars.

![Native Citystate passenger cars outside the departures hall](Screenshots/Curb.jpg)

The apron bus, crew van, escort car, customs interceptor and specialist ground vehicles are custom Airport Pack models.

## Ramp equipment

Open **Roads → Airport Pack → Ramp**. Search for `cargo pull`, `food truck`, `fuel truck`, `lavatory`, `potable water` or `deicer`. The baggage train includes three covered trailers. A separate tug and single trailer are available for staging. The high loader has a roller deck, the catering truck has an elevated box and transfer platform, and the deicer has an elevated operator cab and extended nozzle.

The vehicle bodies and equipment use original geometry based on [equipment references](References.md#ground-equipment-studies). The ramp equipment contributes to local operating stats. Occupied gates and complete layouts dispatch local service vehicles when a runway has traffic. The 747-8, A380 and 777 passenger gates include fuel, catering, baggage, crew, water and lavatory runs. At the A320, four trucks serve the aircraft. Catering lifts rise at the stop and lower before departure. Manually placed equipment stays parked. Leave space for the extended deicer and keep the service lanes clear. Vehicles use local routes without general obstacle avoidance. Traveller groups move as a unit.

| Fuel tanker | Aircraft rescue and firefighting |
|---|---|
| ![Tanker with hose reels](Screenshots/Fuel.jpg) | ![Six-wheel crash tender](Screenshots/Tender.jpg) |

| Deicing | Catering | Baggage |
|---|---|---|
| ![Deicer](Screenshots/Deicer.jpg) | ![Catering lift](Screenshots/Kitchen.jpg) | ![Baggage train](Screenshots/Bags.jpg) |
| **Loaders** | **Apron bus** | **Water and lavatory trucks** |
| ![Loaders](Screenshots/Loaders.jpg) | ![Apron bus](Screenshots/ApronBus.jpg) | ![Water and waste trucks](Screenshots/Waste.jpg) |

[See the complete ground fleet](Gallery.md#ramp) · [In-game equipment lineup](Screenshots/Equipment.jpg)

## Build a field

![Regional terminal with a flying club hangar and a small apron](Screenshots/Club.jpg)

- **Terminals → Custom airport letters** places a freestanding airport sign. Open **Buildings**, select the sign, type up to 50 characters and choose **Apply**. The default is LAX. Pick one of five colors and rotate the sign to face the approach. The first open sign also names the district on the flight board.
- Combine 16 m or 32 m bays, corner pieces, T junctions, a lobby and a skywalk. For a vacant gate use an empty stand in **Gates** and choose your own aircraft, bridge, crew and ramp equipment. An airport shuttle line includes two platforms and a working people mover when the airport has traffic.
- **Airports** offers a regional airfield, city gateway and international hub. For a custom layout start with **Runways** and place a runway on clear, flat, dry terrain.
- For a private airport, put the executive flight center near the runway. Add a hangar, field tower, apron tiles and aircraft. Search for `Learjet` to find both variants.
- For a large terminal choose **Terminals → Terminal D**. Its three stands include a 747-8 Intercontinental at D1, an A380 at D2 and a 777 at D3. The terminal has an ATC complex, screening, international arrivals, recheck, baggage claim and a curb. Add taxiways and a runway separately. Individual widebody stands are also available under **Gates**, and the 747-8F stand is under **Support**.
- Left-click to place. Use **R** or the turn buttons to rotate. **Free** turns off snapping. **Grid** cycles through 1, 4, 8, 16 and 32 metre spacing. Right-click to cancel, then again to close.
- **Buildings** lets you select by map or cycle through parts, locate a part, close or reopen it, confirm removal and preview available upgrades. Click the map to accept a preview. Check the larger footprint first.
- Leveling is off by default. **Level land** asks before flattening, which can permanently change the saved terrain. Use empty land. The tool does not reserve lots or prevent every overlap with buildings and roads. Removing a building does not undo grading.

The hotel, airport sign and D1 close-ups below show earlier versions of the pack.

![Hotel and rail terminal](Screenshots/Hotel.jpg)
![Custom airport letters](Screenshots/Landmark.jpg)
![Boeing 747 at D1](Screenshots/D1.jpg)

## Operations

Connected stands, taxiways and passenger modules serve the runway assigned through the network. Shared halls split capacity. Other support services and Classic layouts use the closest eligible runway in the district. A terminal supplies demand. Gates increase capacity. TSA screens departures. Customs clears international arrivals. Connections and recheck send transfer passengers back through screening. Adjust TSA and customs staffing from 50% to 150%. An optional read-only check for open customs crossings in Toll and Customs can increase freight. Live cross-mod interaction with an active crossing still needs testing.

**Flights** lists each runway in the selected district. Choose a flight to manage its runway. After a city day with traffic, the board shows approach, landing, turnaround, takeoff and climb. Aircraft movement frequency changes with demand, runway support and ground handling. The shuttle, baggage vehicles, apron equipment and radar use local animations. They do not navigate freely through the city.

| Operations readout | Contributions |
|---|---|
| Hall, Boarding, Seats | Terminal demand and capacity, gates and assigned fleet |
| TSA, Border, Recheck | Departures, customs inspection and transfer processing |
| Airside | Towers, navigation aids and taxiways increase runway capacity and movement frequency |
| [Ramp](Gallery.md#ramp) | Turnaround support from stands, vehicles, fuel and baggage handling |
| Access | Rail, parking, hotel and wayfinding increase passenger demand |
| [Support](Gallery.md#support) | Emergency response, security and maintenance improve operating availability |
| Freight | Cargo aircraft, equipment and logistics facilities increase daily tonnage |

The counters and staffing buttons in **Operations** cover the network. The **Flights** board is local to the active airport.

Use **Runway flight** in the runway’s building controls to cycle aircraft by runway tier. The automatic choices are the Skyhawk, A320 and 787. The stand route includes taxi in and out. Ordinary aircraft and vehicle props stay parked. Use **Special flights** for dispatchable models. Individual jet bridges carry walking passengers. Retraction is part of the equipped gate cycle. Schedules use airport-local counters. CM paths serve curb access. Passenger totals, ATC and aircraft movements remain local to the pack. Runway compatibility is a gameplay setting.

![Earlier flight board](Screenshots/Board.jpg)

## Gallery

[In-game captures](Screenshots/README.md) are from staged scenes in a temporary test city. The camera tool places the models and sets the sun. The 0.6.0 captures show the running airport. Earlier captures include paused flights. The approach pictures use a posed aircraft. The camera tool is excluded from the release. [Offline mesh previews](Fleet/) show independent scales. [Early concept images and prompts](Art/Prompts.md) are separate design studies.

![Regional aircraft](Screenshots/BusinessRamp.jpg)
![Runway approach](Screenshots/Approach.jpg)

## Copyright & Permissions

**© 2026 Icey. All rights reserved.**

Please share the [Airport Pack showcase](https://github.com/mpetersen51/CM-Airport-Pack-Public). Do not redistribute, re-upload, repackage or distribute modified versions of my original code, models, textures or artwork without my prior written permission. Third-party materials remain subject to their own licenses.

## About TROA INC

The Realms of Asgard, Inc. (TROA INC) is a mental health organization and gaming community. I started TROA in 2016, and we became a nonprofit in 2024. Our work focuses on suicide prevention, peer support, mental health advocacy and support for veterans. Learn more about me and our mission to **#StopTheStigma**.

[TheRealmsOfAsgard.com](https://therealmsofasgard.com)  •  [Join our Discord](https://discord.gg/troainc)
