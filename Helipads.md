# Airport Pack 0.6.11 helipads

[Helipads.csv](Helipads.csv) lists the 20 new placeable assets in the Airfield category. Use AssetId for Airport Pack lookups and DisplayName for labels. Keep the lowercase spelling and the underscore. The existing automatic rescue pad has ID `heli` and is separate from this set.

Each GLB contains one static helipad and its surrounding structure. The filename uses the asset ID. The node and mesh use the display name. The files use metres, glTF Y up and vertex colours in COLOR_0. The local origin is at ground level directly below the centre of the pad. Place a separate helicopter at (0, AircraftHeightMetres, 0) facing +X. That value includes clearance for the markings. The White House South Lawn uses `pad_south`, with `marine1` at 0.105 m.

Airport Pack supplies the aircraft, animated parts, lighting behaviour and dispatch logic at runtime. The asset IDs are local to Airport Pack. They are not standalone workshop IDs or registered CM building prefabs.
