# Encounter Guide

Read to change a saved map's Encounter Guide. The Encounter Guide is the map's private `plan`: the pages the DM runs the table from.

## Limits

Write under each limit, not up to it. The server counts every character, `{area:<id>}` tokens and brackets included, and refuses a save one character over; aim for about three-quarters.

| Field | Limit | Aim |
|---|---:|---:|
| `opening` | 400 | 300 |
| Area `title` | 40 | 30 |
| Area `senses` | 90 | 70 |
| Feature `lead`, `text` | 40, 200 | 30, 150 |
| Rule `when`, `then` | 60, 300 | 45, 220 |
| Each link | 120 | 90 |
| Creature `name`, `count` | 40 | 30 |
| Creature `look`, `breaks` | 120 | 90 |
| Creature `wants`, `fights` | 200 | 150 |
| Creature `stats` | 600 | 450 |
| Blows word, example, item line | 24, 160, 160 | 20, 120, 120 |

Counts: up to 24 areas and 16 creatures; each area up to 8 features, 5 rules and 3 links; Blows up to 8 words in each list, 3 examples and 10 items.

A page fills before the fields do. An area's page fits about 1,300 characters of features, rules and links beside a creature card without `stats`: four features and two rules at the aims above fill it. Each further card first listed in that area costs about a feature and a rule, so two cards leave room for three features and one rule. List a card with `stats` after a card without; at the aims, one area's page holds three cards without `stats`, or one without and one with. A card with `stats` can take half the page, so the first area to list that creature fits about two features and no rules. Split a bigger place into two areas.

## A place with no fight

Every map gets an Encounter Guide in the same turn. A place with no fight gets a short one: an `opening` that says what the place is, and one area or a few, each with a title, senses and some features. It has no creatures, rules or `combat`. Of the sections below, it needs only "Save it", "Voice", "Areas" and "Fit the page".

## Save it

Write it last, once the map is built; its answer carries the map's `check`, the same as `check_map` gives (from 300 objects it doesn't: run `check_map`). `put_encounter_plan` saves the whole Encounter Guide, replacing any saved one: `format: "booklet-2"`, `opening`, `areas` (each with its `levelId`), and optional `creatures`, `art` and `combat`. The server checks every limit, the main ones in the table above; fix what it says. This example fits its page; adapt its fiction and bounds:

```json
{"format":"booklet-2","opening":"A windy ford on the north road, held by toll guards who take a cut of every crossing. The party has to get across. The party can pay, talk their way past, or shove a guard into the cold water.","areas":[{"id":"ford","levelId":"level-1","title":"Toll ford","senses":"Cold wind, rushing water, wet wool and woodsmoke.","bounds":{"type":"rect","x":1,"y":1,"width":10,"height":8},"features":[{"lead":"Toll hut","text":"Two stools and a cash box holding 14 silver. Its ledger lists who has paid this month."},{"lead":"The ford","text":"Knee-deep and fast over slick stones; difficult terrain. The far bank is 30 ft away."},{"lead":"Rope rail","text":"Strung across the ford on two posts. Frayed through near the far bank.","secret":true},{"lead":"Brazier","text":"Burning by the hut door. A guard warms his hands here and turns his back to the road."}],"rules":[{"when":"If someone is shoved into the ford,","then":"DC 12 Strength save or fall prone in the water and get swept 10 ft downstream. Take 1d4 cold damage per party level, once. Standing up costs half your movement."},{"when":"If someone leans on the rope rail,","then":"it snaps: DC 12 Dex save or fall into the ford, as above. Anyone can cut it with an action."}],"creatures":["guards"]}],"creatures":[{"id":"guards","name":"Toll guard","look":"Patched wool coat, a spear and a tin whistle on a string.","count":"1 per PC","wants":"Two silver a head, or a story good enough to laugh at.","fights":"Holds the ford with spears and tries to shove foes into the water. One blows the whistle on the first blow.","breaks":"Yields when half of them drop, or when paid double."}],"combat":{"words":{"verbs":["strike","shove"],"locations":["arm","shoulder"],"effects":["cloth tears","water splashes"]},"examples":["You [strike] its [arm]; [cloth tears]."],"items":[{"name":"Spear","owner":{"kind":"creature","id":"guards"},"lines":["The spear cuts your sleeve and grazes your arm."]}]}}
```

## Voice

The DM glances, then talks. Write lines usable in seconds, and rewrite a confusing rule until the DM can use it at a glance. Use plain, vivid words any DM knows, and name a thing by what it looks like or does: "the rope that raises the sail", not "halyard". Match this map's mood; make it grim only when the request is. Add hooks, travel or campaign setup only when the DM asks.

Put in the Encounter Guide only what the drawing can't show. Use an adjective such as "ancient" or "eerie" only when it states a fact. Write every line fresh for this map; never copy text from Rotblack Sludge or any published adventure.

Calibrate:

- Senses: "As you enter, an eerie sense of foreboding fills the chamber." → "Cold enough to see your breath. Water ticking somewhere below."
- Feature: "There is a large table with interesting things on it." → `lead: "Trestle table"`, `text: "The stew is still warm."`
- Link: "The guards in the other room might hear loud noises." → In the receiving guard-room: "The guards here become alert when MAKE NOISE in {area:entry} fires."

## Areas

Save up to 24 areas in walking order from the main entrance, secrets included, taking stairs to other levels as the party would; outdoors usually needs one to three. Each has `id`, `title`, `senses` and one locator: `spans`, a list of the region and platform IDs it covers (water and chasms included; no two areas share one), or `bounds: {type: "rect", x, y, width, height}` in frame squares (bounds may overlap another area's region). Bounds cover only their own area, never the road or room beside it, so the area's number lands inside it.

The Encounter Guide numbers areas in order. To refer to another area, write `{area:<id>}` in prose; it prints as "room 4", or "area 4" outdoors. Use it in prose only, never in titles, names, leads, triggers, counts or bracket slots.

| Field | What to write |
|---|---|
| `opening` | Up to three plain sentences, as a DM would pitch the fight to a friend: what the place is, what the party is there to do, and what makes it fun. The last usually starts "The party can": the toys, the big choice, the prize worth grabbing. Leave out how the fight starts, unless that is the fun, and what winning or losing means. A place with no fight just says what it is. |
| Area `title` | The name the DM would say. Use an article only when the name needs it. |
| Area `senses` | Two to twelve words, every phrase a smell, sound, temperature, air or light. Fragments are fine. Visible objects, tracks, history, measurements and evidence go in features. |
| `features` | One object in the bold `lead`, one useful fact in `text`. Count inventory, size and cover as facts. `secret: true` marks a fact the players haven't found yet (it prints in italics). Actions and consequences go in rules. |
| `rules` | This place's special instructions, toys first. `when` opens the rule's sentence and ends on a comma, such as "If someone is shoved into the hearth," or "If someone pulls the chain,"; `then` carries on from it with the effect, its number and how it ends or resets. Name each roll's test and difficulty or formula, and both outcomes. For damage, say when it lands (on entry, at the start or end of a turn), how often it repeats, how long it lasts and how to escape it; an effect that lasts after leaving gets its own line. A zone hurts once a turn unless the rule says otherwise. Enemy behaviour goes on the creature card. Timers, arrivals and scripted beats appear only when the request asked for them. |
| `links` | An area that an effect from elsewhere reaches names that rule in a link; the sending area's link is optional. One sentence each. |
| Area `creatures` | The IDs of this plan's creatures present here, no repeats. List every creature in an area; its card prints with the first area that lists it. |

A save over any limit is refused with every long field and list named, plus each page that would still run over once those are cut to their limits, so one edit fixes them all.

## Make it complete

Usually save an object named by an Encounter Guide rule at least about two-thirds of a square across in plan, so the DM can find it at a glance.

Finish what you start. Every trap needs a trigger, an effect and a way to discover it: the clue and how it's found go in secret features, the trigger and effect in rules. Keep each mechanic in one rule, in the area where it sits; a toy's rule sits where the toy is. When a toy or an event changes the ground (a bridge falls, water rises), the affected area's rules say how and when, and any other affected area links to that rule. A find is a secret feature naming the container and the item, with the container as its `subject`, plus a rule for using it; ordinary contents need no search roll. The container's tooltip on the map then says what's inside. A find meant to be grabbed and used during the fight is a named item from guide `loot`, used up when used and put where it makes a choice: a potion of climbing in the lookout's boot, never a permanent magic item. A hidden room that was hard to find, or the boss's hoard, may hold plain treasure or a chest of loot. If something can't be finished within the limits, make it smaller.

## Creatures and numbers

Up to 16 cards, each with `name` (plain), `look` (one sentence), `count`, `wants` (a desire or a bargain), `fights` (its tactics here) and `breaks` (when it flees, yields or changes sides).

Leave `stats` out by default, and use a plain name for borrowed stats. Given a system and party level, add stats only for a named or unusual creature the DM won't find as-is in that system's book, or one whose attack numbers or effects differ from the stock creature. Say when a description uses unchanged stock mechanics. Basic guards, bandits, rats and ordinary undead get none unless the DM asks. The `stats` field's note gives the format.

Use only the game system, party size and level the DM supplied, in this request, a brief they wrote or a roster they gave. Without them, write counts as formulas ("1 per PC") and toy damage per party level (`fights` has the dice and DCs). A fixed count needs a DM source; your own prose or the number of markers isn't one. Keep any roster or lone threat the DM fixed. Placed enemies agree with the count formulas. Keep `count` to the formula and how it rounds, 40 characters at most ("1 per PC", "1 per 2 PCs, round up"). Check the game's rules for anything you cite, and label a deliberate house rule. Give heights only where they change a choice: shots, climbs, falls, shoving someone off a balcony. Check every damage figure and difficulty in features, rules and cards against these rules.

## Fit the page

Budget before you write. An area page's main column holds `encounterPlan.bookletLines.areaMainLines` body lines, its heading included (44 at `half-letter`, 42 at `a5`), of roughly 42 characters (45 at `a5`); a creature card that doesn't fit beside the area counts against it. Aim each area at about 80% of its budget. Saving rejects opening, area/cards, key or Blows overflow at either page size: cut a line or two more than `overBy` from the parts its `detail.lines` lists, top first. The key's refusal has its own rule: shorten every too-wide title, not only those listed, and in two columns cut at least `detail.cutLines`. Keep complete hazards, creature motives/breaks and Blows coverage; from the rest, cut repeats, decorative inventory and secondary detail, longest parts first. Cards continue below their area if needed. To fit, cut words: each area, each creature listing and Blows stay whole.

## Blows

Blows is the Encounter Guide's inside back cover, saved as `combat` exactly when there are creatures.

- `combat.words`: `verbs`, `locations` and `effects` for these enemies' bodies and this fight. Skeletons have no blood, an ooze no jaw. The drawn template is "You [verb] its [location] + [effect]". Shared words fit every creature's body and gear, or name the target.
- `combat.examples`: one to three sentences with the slot words in square brackets: "You [crack] its [ribcage] and [bones scatter] across the floor." Square brackets appear only here.
- `combat.items`: one item per weapon or ability, owned by its creature. Speak the resolved hit or effect to its target: "The goblin's spear skips off your shield and bites into your thigh." Add party weapons or spells, with `owner: {kind: "party"}`, only for a party the DM described fighting these enemies, and describe the named weapon or spell landing. Prefer fewer, better lines, vivid and physical in this fight's mood. Use "its" for monsters and the creature's pronoun for people; leave a PC's pronoun to the player.

All Blows text, including abilities, shared words and examples, describes resolved effects. Death, collapse, retreat, falling, movement, disarming and broken gear come only on a resolved result. When enemy attacks plus party items come to more than ten, remove authored attacks until they fit, keeping one item for every weapon you keep.

Coverage includes conditional weapons, grapples, smoke and operated hazards.

## Before you save

After the last cut, check the plan and fix what fails:

1. Every saved field matches its row in the Areas table and stays at or under its aim in the Limits table.
2. Secrets and finds: the clue the players can notice, and the action or test that reveals it, written separately; use and consequences in rules.
3. Damage and effects: the test, both outcomes, timing, how often it repeats, how long it lasts and the escape; what lasts after leaving.
4. Events, if any: before/after alarm, after retreat/surrender, which simultaneous trigger wins, and responses timed from alarm.
5. Remote effects: each receiving area links to the source rule.
6. Attacks: each card/rule weapon or ability needs its own same-named Blows item.
7. Blows lines: a standing hit; movement, disarming and broken gear only on a resolved result, in the words and examples too.
8. Shared words fit every creature's body and gear, or name the target.
9. Write DM notes, never read-aloud ("you see", "as you enter"); use `{area:<id>}` for other areas, never typed "room 3". `check_map` flags both.

`check_map`'s advice on the opening, senses and plain words is optional; act on it only while you're changing those parts anyway.
