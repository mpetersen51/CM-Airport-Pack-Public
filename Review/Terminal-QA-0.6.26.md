# Airport Pack 0.6.26 · Offline terminal review

**Result** — Release build and offline checks passed. Citystate Metropolis was never launched. No installation or city save was changed.

[Terminal gallery](Terminal-Architecture-32/README.md) · [Building guide](../Main-Terminals.md)

## Changes from the initial build

- Each of the 32 halls now has signed vestibules for departures, ground transportation, gates and arrivals. Their thresholds follow the curved glass line. Passenger routes now reach those thresholds. These are indoor endpoints. They do not implement travel through the external glazing into the city.
- Moved columns clear of the Buffalo shops, shortened the partition beside the Paris shop and routed trusses over doorways. Corrected obstructions on approaches in Buffalo, Los Angeles, Washington Dulles, Paris, Incheon and Abu Dhabi.
- Connected halls retain the shading of the original curved surfaces. Tunnel lamps now follow the raised deck. The interior editor clears its selected hall when the tool cancels.

## Coverage

| Offline check | Result |
|---|---|
| 32 terminal designs | Distinct roof profiles, geometry bounds, capacities, airlines and matching packaged thumbnails passed |
| 192 passenger routes | Walked the six paths per hall using body clearance on the generated floor and furniture |
| 256 furnished bays | Checked entry and interior clearance against the default room layouts and tested for intruding shell vertices |
| 5,120 pair placements | All 32 × 32 ordered combinations at 12, 18, 24, 96 and 97 metres gave the expected connection or rejection |
| 96 connected walks | Crossed the cut doors and raised or short passages in both directions at 6, 24 and 96 metres, with rotated placements and a small elevation change |
| 2,048 vendor assignments | Every vendor in every hall tested for replacement, daily settlement, closure and saved sales. All 64 shop fronts tested separately for entry |
| Other assets | 107 tower positions and paths, 65 aircraft models, 20 helipads and the full C# regression suite passed |
| Review materials | Decoded 181 image files, checked both gallery scripts with simulated navigation and verified the contents of both ZIP files against their sources |

## Limits

These are compact game-scale adaptations with a shared operations layout and eight editable bays per hall. The gallery uses offline lighting and stand-in passengers. The tests do not measure live frame rates, game lighting, player input or native traffic. Online reference destinations were not opened during offline checks. The release build reported one MSB3277 warning about different System.IO.Compression versions in the game and framework references. Layouts containing the new hubs use save format 6. Keep a copy of older layouts before upgrading.
