# Secrets

Read when anything is DM-only: hidden ways, traps, sealed places.

## What players see

The map players see (`render_blueprint` with `tips: false`) shows the whole physical site; the DM covers unexplored parts at the table or in a virtual tabletop. Markers, callouts, `intent`, `brief`, `places`, `routes` and the Encounter Guide never reach it. Tips, on unless you send `tips: false`, lay the DM's marks over it: area numbers, markers, padlocks and other DM-only things. Hidden ways show on no map, Tips or not: no secret door, hidden stair or passage is drawn. The Encounter Guide tells the DM where each one is. A feature saved with `visibility: "dm"` stays hidden until discovered:

- DM-only stairs, ramps, ladders, bridges and holes are hidden, with the DM-only things standing on them, on one level or between levels; a stair's public hole stays. A hidden hole or link between levels takes everything that uses it, public things too.
- A locked opening shows closed. A DM-only doorway draws as wall. A DM-only void or walk-through hazard region draws as the ground around it.
- Any other DM-only room or passage stays whole, as itself; only its hidden ways in vanish.
- A DM-only object shows only where the winning region at its position is DM-only and not a tunnel mouth.
- A DM-only spiral stair is hidden, but its landing platform stays; every public landing must still stand when the DM-only features are gone.

Public hazards stay visible; their mechanics stay in the Encounter Guide.

## Hidden ways in

A hidden way in follows the rule for every way in (guide `details`): it ends on the map or opens onto the outside drawn on it, though the passage between needn't show. Save a hidden tunnel mouth as its own small DM-only ground or liquid region with `secretEntrance: true`, beside the chamber and later in region order than the rock or ground players should see there. What players see leaves it out, with the DM-only walls, fences, platforms and objects reaching into it, the DM-only areas more than half inside the mouths on its level taken together, and what stands on them.

Run a hidden passage between rooms through a wall one square thick: set the two rooms' walls one square (5 ft) apart along it, and players see that gap as solid masonry. A wider gap closed by walls on every side draws as an empty walled box, which players read as a secret room, with Tips on or off. Widen a neighbouring room to close it up, or keep the passage outside the building's walls.

A hidden hatch is DM-only; its trigger and how it's found go in the Encounter Guide. Put the reason for a secret, and how it is found, in its area's secret features and rules.

## Tell the DM where it is

Save each hidden door, stair, hole, trapdoor or tunnel mouth on the map as a DM-only feature where it is, so the players' map leaves it out and the site's checks count it. The map never draws it, so the Encounter Guide is where the DM finds it: give each hidden way a secret feature (`secret: true`) in the area it opens from, with `subject` naming it, saying where it is, where it leads and how it's found ("Behind the tapestry; DC 15 Perception finds the seam. Opens onto the passage to {area:vault}."). A stair and the hole it climbs through are one way: one feature naming either is enough. A DM-only thing standing in a hidden way (a crate in a tunnel mouth, a lantern on a hidden stair) shows on no map either: tell of it in the way's feature. `check_map` lists a hidden way the Guide leaves out as must-fix `PLAN_HIDDEN_ROUTE`. Mark a trap's trigger with a `trap` marker where it is.

`check_map` reports, in `secretAccessFindings`, where a kept DM-only area meets the players' ground with nothing saved there; save the wall, door or opening, or a marked mouth.

## Traps

A private trap trigger is a `trap` marker; a secret feature gives its clue and the Encounter Guide finishes the trap with a rule. Label the marker with the words of that feature's `lead` ("Covered pit"), so its tooltip on the map shows the clue and the rule. A trap may take one of the two to five callouts in `details`; the others stay in the Guide. A visible walk-through hazard is a region with a treatment (`terrain`), not a trap marker; its mechanics go in its area's rules.

## A place sealed on purpose

When a place has no walking way in by design (a sealed vault, a perch reached by flying or climbing, a ledge across a jump), waive the access check, but not for the way the party arrives. Its hint gives the exact annotation: a private point annotation inside it, with its `support`, `accessException: {scopeHash}` and the real reason in `text`, which Tips show as a callout. A ship or island at sea needs no waiver when nothing walks in from the map's edge; a wreck reached by swimming from a walkable shore needs none when the check proves the whole route, over `deep_water` with `traversal: "difficult"` and up onto the wreck; otherwise it takes the reason "reached by swimming". A place only a secret way reaches needs no waiver: its note never holds the map back. After you change the place's extent or its ways in, renew the waiver from the new `interiorAccess` entry.
