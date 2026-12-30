# Aircraft and airport references

## Main terminal floor

- The [TSA checkpoint guide](https://www.tsa.gov/sites/default/files/checkpoint-requirements-and-planning-guide.pdf), [innovation checkpoint overview](https://www.tsa.gov/sites/default/files/las-innovation-checkpoint-factsheet.pdf) and [Buffalo’s PreCheck page](https://www.buffaloairport.com/traveler-info/in-the-terminal/traveler-info/tsa-precheck) informed the queue, document station, screening and repacking sequence. The [Delta LAX checkpoint photograph](https://news.delta.com/media/image/49516) informed the molded white trays, liners and metal worktops.
- [Delta’s LAX terminal](https://news.delta.com/deltas-new-terminal-3-lax-featuring-show-stopping-delta-sky-club-now-open) informed the digital check-in ribbon. [SITA bag-drop equipment](https://www.sita.aero/globalassets/docs/brochures/sita-smart-path-bag-drop-brochure.pdf) informed the kiosk readers and tag printers.
- [Atlanta terminal maps](https://www.atl.com/maps/) informed the split between domestic and international halls. Carrier names were drawn from [Detroit Metro](https://www.metroairport.com/gates-and-terminals/) and [LAX Terminal B](https://www.flylax.com/terminals/terminal-b). Counter and stand assignments are fictional.
- [Seattle’s bags-first arrivals hall](https://www.portseattle.org/blog/bags-first-international-arrivals-sea) inspired the international route and [its public art](https://www.portseattle.org/blog/dialogue-between-art-and-science) inspired an original suspended flock of folded aircraft.

## White House South Lawn

The three supplied images of the circular presidential seal guided the artwork, lawn, flagpole, centred path and paired stairs. The model compresses the grounds and includes a partial South Portico backdrop. It depicts the requested design without claiming to reproduce the current site. A [2009 White House photograph by Samantha Appleton](https://commons.wikimedia.org/wiki/File:P060209SA-0335_(3648432330).jpg) shows a different setup using individual wheel pads.

## Supersonic aircraft

- [British Airways Concorde](https://www.britishairways.com/content/information/about-ba/history-and-heritage/celebrating-concorde) lists a 62.1 m length, 25.5 m span, 11.3 m height and four Olympus 593 engines. [Heritage Concorde](https://www.heritageconcorde.com/mainlandinggear) illustrates the bogies and additional tail bumper. See the [nose and visor positions](https://www.heritageconcorde.com/nose-and-visor-operations) and [G-BOAC nose gear photo](https://www.jetphotos.com/photo/266074). The model has a fixed lowered nose and a simplified tail graphic.
- [Overture](https://boomsupersonic.com/overture) is Boom's proposed airliner. Its [four-engine design](https://boomsupersonic.com/news/its-about-time-for-a-bold-new-era-of-supersonic-flight) and [published dimensions](https://boomsupersonic.com/wp-content/uploads/2025/12/Boom-Fact-Sheet.pdf) inform the model. The struts, wheels, section shapes and livery are artistic estimates. Both aircraft use Airport Pack's shared animated engine stages.

Every mesh is generated from project code. Dimensions are in metres. The external references informed dimensions, silhouettes and layouts. Sections between measurements, small details, paint schemes, terminal layouts and operational capacities are artistic or gameplay choices. The helicopters and airport tram have separate glazing. Many other vehicles use painted windows for a city-building camera.

## Marine One

The model represents the Sikorsky VH-92A Patriot. The [Air National Guard profile photograph](https://www.dvidshub.net/image/10011404/marine-helicopter-squadron-one-supports-presidential-visit-syracuse-hancock-field-air-national-guard-base) guided the cabin proportions, rising tail, engine housings, double pinstripe and white titles on the side fairings. The [head-on view](https://www.dvidshub.net/image/10010890/vh-92a-patriot-taxis-hancock-field) helped locate the cockpit panes, intake lips and paired wheels. The [rear view](https://www.dvidshub.net/image/10010897/marine-guides-vh-92a-patriot-into-parking-position-hancock-field) shows how the single horizontal stabilizer and tail rotor sit on the starboard side.

The [flight photograph over Joint Base Anacostia-Bolling](https://www.dvidshub.net/image/10061208/presidential-helicopter-marine-one-flies-over-joint-base-anacostia-bolling) and [Marine Corps flight test at the White House](https://www.dvidshub.net/image/4944218/vh-92a-tests-flight-over-white-house) informed the airborne view. [Sikorsky describes the S-92 lineage](https://lockheedmartin.com/en-us/news/features/2026/sikorsky-the-marine-one-legacy-lives-on.html). The [S-92A drawing on page 13](https://www.lockheedmartin.com/content/dam/lockheed-martin/rms/documents/s-92/9244-24_S92-VIP_Brochure_2024_1.pdf#page=13) gives a 17.17 m main rotor diameter for scale. The VH-92A contours, interior and small fittings are visual estimates. The seal is simplified. No reference photos are embedded in the mesh.

## Business aviation

[The Learjet 45 Pilot's Manual, Figure 1-1](https://www.hangar45.net/wp-content/uploads/2023/12/Learjet-45-Pilot-Manual-PM126A-2005.pdf#page=19) shows the profile, plan and front views used to estimate the nose, fuselage stations, cabin window spacing, fin, main gear, rear pylons and nacelles. The projected main gear track is 2.85 m and the tailplane spans 5.23 m.

[Bombardier's Learjet 75 fact sheet](https://bombardier.com/en/media/2496/download) gives the overall 17.7 m length, 15.5 m span and 4.3 m height. The 75 adapts the 45 body stations, with longer wings, different tips, revised tail height and a different finish. The precise 75 cross sections are estimates. Both are original static models, without a cabin interior, articulated surfaces or retractable gear.

| Model | Length | Span | Height | Mesh | Citystate |
|---|---:|---:|---:|---|---|
| Learjet 45 | 17.78 | 14.58 | 4.40 | [GLB](Fleet/lj45.png) | [View](Screenshots/Fleet-lj45.jpg) |
| Learjet 75 | 17.70 | 15.50 | 4.30 | [GLB](Fleet/lj75.png) | [View](Screenshots/Fleet-lj75.jpg) |

See learjet.mjs for the station and wing tables. The export includes navigation lights beyond the nominal wingspan. Other business jets share a procedural base and have less individual detail.

## General aviation

generalAviation.mjs stores individual body stations, window positions, wing chords and landing gear positions for seven aircraft. The planform, propeller details and body sections are approximations.

| Model | Reference and modeling choices | In game |
|---|---|---|
| Skyhawk | [Cessna](https://cessna.txtav.com/en/piston/cessna-skyhawk) and [172S handbook, Figure 1-1](https://wayman.edu/files/C172S-G1000-POH.pdf) for the strut-braced high wing and tail proportions | [View](Screenshots/Fleet-172.jpg) |
| Grand Caravan EX | [Textron product card](https://cessna.txtav.com/-/media/cessna/files/product-cards/turboprop/grand_caravan_ex_product_card.pdf) for the longer cabin, 15.88 m span and optional cargo pod | [View](Screenshots/Fleet-208.jpg) |
| Archer | [Piper Archer LX](https://www.piper.com/wp-content/uploads/2026/01/2026_Archer_LX_Brochure.pdf) for the low wing and two-blade propeller | [View](Screenshots/Fleet-pa28.jpg) |
| SR22 | [Cirrus SR22 specifications](https://cirrusaircraft.com/wp-content/uploads/2024/01/International_SR22_PriceList_2026.pdf) for dimensions, with a curved canopy and wheel fairings | [View](Screenshots/Fleet-sr22.jpg) |
| DA40 NG | [Diamond DA40](https://www.diamondaircraft.com/en/private-owners/aircraft/da40/tech-specs/) for the NG span, low tail height and three-blade propeller | [View](Screenshots/Fleet-da40.jpg) |
| DA62 | [Diamond DA62](https://www.diamondaircraft.com/en/private-owners/aircraft/da62/tech-specs/) for the 14.55 m span, twin nacelles and paired three-blade propellers | [View](Screenshots/Fleet-da62.jpg) |
| Vision Jet | [Cirrus Vision Jet](https://cirrusaircraft.com/aircraft/vision-jet/) for dimensions, the dorsal engine and V-tail | [View](Screenshots/Fleet-sf50.jpg) |

## Airliners

The [747-8](https://www.boeing.com/content/dam/boeing/v2/airports/acaps/747-8_Rev_E.pdf), [787](https://www.boeing.com/content/dam/boeing/v2/airports/acaps/787_Rev_P.pdf), [737 MAX](https://www.boeing.com/content/dam/boeing/v2/airports/acaps/737MAX_RevK.pdf) and [777](https://www.boeing.com/content/dam/boeing/v2/airports/acaps/777-200LR-300ER-F_Rev_G.pdf) airport planning manuals informed Boeing proportions. [Airbus planning drawings](https://www.aircraft.airbus.com/en/customer-care/fleet-wide-care/airport-operations-and-aircraft-characteristics/aircraft-characteristics) informed the Airbus families. The airliner generator uses station tables and scaled variants. Only selected types have individually traced profiles.

## Airport planning

The terminal studies draw on [Indianapolis](https://www.hok.com/projects/view/indianapolis-international-airport-colonel-h-weir-cook-terminal/), [Chicago O'Hare](https://www.flychicago.com/SiteCollectionDocuments/O%27Hare%2F/ArchivedPDFs/Map/T1.pdf) and [Denver](https://www.flydenver.com/about-den/facilities/). [Denver's international passenger guide](https://www.flydenver.com/international-travelers/) informed the customs and recheck sequence. [FAA lighting guidance](https://www.faa.gov/air_traffic/publications/aim_html/chap2_section_1.html) and [tower design guidance](https://www.faa.gov/documentLibrary/media/Order/6480.7D.pdf) informed the visual details. All layouts and dimensions are for a game.

## Architecture update

The new canopy combines a ribbon skylight with timber soffits and branching supports, informed by [ZGF's Portland terminal design](https://www.zgf.com/work/5683-port-of-portland-pdx-airport-main-terminal-expansion). The offset tower cabs draw on [HNTB's San Francisco work](https://www.hntb.com/projects/san-francisco-international/). The hotel and ground transport modules take cues from the close arrangement of [Denver's airport hotel and transit center](https://www.flydenver.com/at-the-airport/services-and-amenities/the-westin-hotel-at-den/) and the daylighting at [Changi's rail terminal](https://www.som.com/projects/changi-international-airport-rail-terminal/). The hangar references include [Dallas Love Field](https://swinerton.com/project/signature-hangar-dallas-love-field/). The architecture is original. The model code is in architecture.mjs and modules.mjs.

## Ground equipment studies

Ground fleet source contains original meshes drawn in metres. The following manufacturer references guided the silhouettes and equipment layouts. Dimensions and equipment positions are adapted to this pack. No manufacturer mesh, livery or texture is included.

- [TLD JET-16](https://www.tld-group.com/products/baggage-tractors/jet-16/) and [TMX-150](https://www.tld-group.com/products/conventional-aircraft-tractors/tmx-150/) informed the baggage tractor and pushback silhouettes.
- [TLD LSP-900](https://www.aerospecialties.com/product/tld-lsp-900-lavatory-service-vehicle/) and [WSP-900](https://www.tld-group.com/products/lavatory-and-water-trucks/wsp-900/) informed separate waste and water trucks, front platforms and service lines.
- [Esterer 20 m³ refueler](https://www.esterer.de/tankwagen/20-m3-refueler-on-6x2-or-6x4) informed the three-axle rigid refueler.
- [Mallaghan CT8000](https://mallaghangse.com/products/aircraft-cleaning-and-catering-trucks/ct-8000-cct-8000) informed the raised catering body and bridge.
- [Vestergaard Elephant BETA](https://vestergaardcompany.com/product/aircraft-deicing/the-elephant-beta/) informed the high cab and nozzle arrangement.
- [TREPEL CHAMP](https://trepel.com/wp-content/uploads/2024/06/trepel-brochure.pdf#page=18) and [TLD NBL-E](https://www.tld-group.com/products/belt-loaders/nbl-e/) informed the roller loader and baggage conveyor.

## Airfield and ground fleet 0.3.0

The runway entries, holding bars and intersection markings use the [FAA airport marking guide](https://www.faa.gov/air_traffic/publications/aim_html/chap2_section_3.html) as a visual reference. The custom taxiway and crossing designs are scaled for city building. They are unsuitable for planning a real airport.

The [Atego distribution truck product sheet](https://www.mercedes-benz-trucks.com/content/dam/brandhub/markets/gb/files/product-sheets/Atego-distribution-product-sheet.pdf.coredownload.pdf#page=5) informed cab proportions, glazing and the nose profile. The low apron bus draws on the [COBUS 3000](https://www.cobus-industries.com/produkte/cobus-3000/). These are original interpretations, without copied manufacturer meshes or badges.

## Vehicle shapes and materials in 0.3.1

The [Rosenbauer PANTHER](https://www.rosenbauer.com/en/products/vehicles/arff-vehicles/panther-electric) and [manufacturer brochure](https://www.rosenbauer.com/Sharepoint/VehiclesPANTHER/Documents/PA146E_PANTHER6x6electric_Brochure_EN_US.pdf#page=1) informed the crash tender’s broad glazed cab, large tyres and roof monitor. The [Esterer refueler range](https://www.esterer.de/) guided the cylindrical tank, ladder, safety rails and equipment bay. These studies build on the earlier ground equipment references.

Coachwork generates the new windscreens, cab profiles, lights, mirrors, grilles, rims and tyres. Ground fleet builds the chassis, tanks and operational equipment. They use original geometry and generic paint.

Parking looks up passenger car bodies and wheels in the player’s running game using the names listed under Vehicle in the installed Citystate Metropolis Modding/Docs/Content.md. The mod uses shared meshes and materials for display. It does not copy them into the download or add parked vehicles to the traffic simulation. The gallery and offline viewer use the pack’s own fallback cars.

## Residents and uniforms in 0.4.0

AirportPerson and AirportUniform adapt the resident animation and garment fitting code from the author’s Tolls & Customs project. Population uses adult Citystate models for passengers and staff. The marshaller uses the Doug rig for the two-handed signalling pose. The uniform patterns, protective equipment, identification badges and marshalling wands are made for Airport Pack. Neither mod needs to load the other for this feature. Simplified figures are generated for offline use.

The pushback tractor and baggage tug use the TLD references above. Both now have recessed front panels, tow pins, wipers, mirrors and hazard markings fitted to the bumper.


## Airport scale and terminal transfers

The [Chicago Department of Aviation facility data](https://www.flychicago.com/business/CDA/factsfigures/Pages/facility.aspx) gives O’Hare’s area as over 7,200 acres and lists eight active runways. The review city uses a 6 × 5 km site with six parallel runways and two diagonal strips. Four large passenger campuses share a central interchange. The layout and distances are original.

[O’Hare’s Airport Transit System](https://www.flychicago.com/ohare/ServicesAmenities/services/Pages/transitupdate.aspx) connects terminals 1, 2, 3 and 5 with the Multi-Modal Facility. [Denver’s underground train](https://www.flydenver.com/at-the-airport/) connects the main terminal with three concourses. Both informed the two-click terminal links and the choice of an interchange for rail, rental cars and buses. The game’s service radius, passenger limits, levels and dwell times are tuning choices for this mod.


O’Hare’s [underground walkway between concourses](https://www.flychicago.com/ohare/ServicesAmenities/services/Pages/children.aspx) also informed the pedestrian option. The moving walks, elevator shafts and wayfinding are original geometry.

## Helipad and terminal motion

The rescue helicopter uses the [Airbus H145 technical data](https://www.airbus.com/en/products-services/helicopters/civil-helicopters/h145/h145-technical-information) as a size reference for its 10.8 m main rotor. Heliport geometry includes the skids, cabin, engine housings, tail fan and main rotor. It is an original rescue aircraft model with a local flight circuit.

Terminal interiors generate check-in desks, seating, signs, baggage belts, paired doors and passenger paths. Life animates the components in the game. Airport residents are visual actors on those paths. An actor does not represent an individual Citystate trip. The management counters report the separate passenger simulation.

## Five control towers

The tower generator creates new geometry. The design references were the [Sydney control tower by Tony Masters Design](https://tonymastersdesign.com/selected-projects/control-tower-sydney-airport/) for its spiral and equipment pods, the [Heathrow mast documented by DSSR](https://dssr.co.uk/projects/air-traffic-control-tower-heathrow-airport/) for the stayed shaft, [3DReid’s Edinburgh tower](https://www.3dreid.com/project/edinburgh-airport-atc/) for the diamond pattern, [AECOM’s Istanbul tower](https://aecom.com/wp-content/uploads/documents/brochures/AECOM_Aviation-terminal-design.pdf#page=64) for the tulip profile and [HNTB’s San Francisco project](https://www.hntb.com/projects/san-francisco-international/) for the vertical glass ribbon. The dimensions, control rooms, lighting and surrounding buildings are designs for the pack.

### Supersonic detail study

The [G-BOAC nose leg](https://www.jetphotos.com/photo/266074) and [G-BOAG undercarriage](https://www.jetphotos.com/photo/8072445) informed the gear code, diagonal actuator and spray guards. The intake and rear casing take cues from Heritage Concorde’s [main gear images](https://www.heritageconcorde.com/mainlandinggear) and [variable exhaust description](https://www.heritageconcorde.com/variable-exhaust-nozzles). The exhaust buckets are fixed. Boom’s [banking view](https://boomsupersonic.com/assets/img/overture-view-banking-painted.webp) informed the white engine nacelles, intake cones and contrasting belly. The livery is an interpretation.

Concorde’s two one-shot effects combine original Sound-generated jet audio and the pack’s turbine, flyby, braking and reverse-thrust effects. They simulate runway sound and have no archival Concorde audio.
