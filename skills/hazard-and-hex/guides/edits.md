# Edits

Read to change a saved map.

## Make the change

Find the map with `list_maps`; if a name matches more than one map, ask which, and say which map each result is about. Start from `read_map`. Every write carries the `baseRevision` you read and a new `operationId`. If the server refuses a write as stale, read the map again, redo the change on what you read, and send it with a new `operationId`. Reuse an `operationId` only to retry the identical write. Give each map change a `doing` (`put_encounter_plan` takes none): a few plain words, at most 48 characters, on what it makes for this ask, such as "Carving a secret tunnel into the warren". The DM's editor shows it while you work.

- `put_features` replaces whole features by ID, keeping each one's `kind`. To change one field, send the whole feature. Resend a wall with its vertices' ids (`{"id":"v1","point":[9,2]}`), so its doors keep their place. Regions keep their order; new ones go on top.
- `reorder_regions` restacks one level's regions: name the level and every region on it once, lowest first.
- `replace_base` replaces one level's `baseTerrain`.
- `delete_features` deletes a batch at once. An Encounter Guide note about a deleted feature keeps its words and loses its link, and an area loses that span; the answer lists each in `saved.booklet.recheck`. Delete a callout whose `subject` is a deleted feature in the same batch; anything else that depends on one makes it refuse, naming it. Delete a wall's opening in the same batch too, or resend it changed in one `put_features` save that deletes with `deleteFeatureIds`. For an area's last span, first replace the area's `spans` with `bounds`, or remove the area, in one `put_encounter_plan` call with `draftHash` `"saved"`; then delete.
- `set_map_description` updates `scene`, `brief`, `intent`, `places`, `routes` or `light`; fields you leave out stay as they are. Send `routes` with a rewritten `places`.
For night scenes or changes to lights, read `lighting`.

## Grow the map

When the DM asks for something that needs more room, grow the same map to the next sweet spot (`layout`) with `resize_map`. Its answer lists the edges that moved, the new ground and the sheets. Then extend or trim what it lists at the old edge, dress the new ground or leave it plain, fix the names and notes that moved, save the Encounter Guide again if it went stale, and run `check_map`.

For a small patch to the saved Encounter Guide, read `repairs`.

## Keep the words current

A change keeps a current Encounter Guide current. Its answer lists, in `saved.booklet.recheck`, each Encounter Guide area whose floor holds a feature the change added, changed, moved or removed, each part that names one, every line that still mentions a deleted feature by its name or kind, a rewritten brief, intent or scene, and changed places or routes; and in `saved.booklet.findings`, any span with nothing left to show. A change nothing more specific covers gets one general line; markers, callouts and light get none. The list points at where to look; it can't tell whether the words still hold. These are your own steps, never questions for the DM. In the same turn:

1. After a small change, leave `intent`, `brief`, `places` and `routes` as they are: no DM reads them once the map has an Encounter Guide. If the save's answer lists `scene`, rewrite it with `set_map_description`. After a bigger change (new rooms, levels or fights), update all five where the change outdates them.
2. Fix the callouts: drop one whose reason the edit removed, and repair any `note` that now names nothing.
3. Reread each part the recheck list names, and fix what no longer holds; when nothing in the Encounter Guide needs to change, don't save it. Fix a few lines in one `put_encounter_plan` call with `draftHash` `"saved"` and `changes`, each path starting at `plan`, as `saved.booklet.patch` shows after a delete: `{"draftHash":"saved","changes":[{"paths":[["plan","areas",4,"features",3]],"remove":true}]}` removes a note. `"remove"` takes a whole note, rule or link, never a single field; `"value"` in its place rewrites what the path names. Never resend the whole Encounter Guide for a few lines. A new level needs its own areas: read guide `booklet` and rewrite the Encounter Guide for every level. The drawing redraws what the map shows by itself; the Encounter Guide's words change only when you write them.
4. Read the save's `check`, which each save's answer carries once the map has an Encounter Guide; when the save's answer has no `check`, run `check_map`.
5. Redraw the map with `render_blueprint` (`tips: false`, top-down) and look at the change; look at a DM-only change with Tips on. A hidden way (a secret door, a hidden stair or passage) shows on no map, Tips or not: check that the Encounter Guide tells of it instead.

## Tell the DM

Reply as in the skill's hand-over: a few plain sentences and at most one question. Say what changed, with the map's link, then ask about one concrete, fun idea that would make the map stronger, and change nothing until they say yes. For a DM-only change, tell the DM to open the map in Hazard & Hex and turn on Tips to see it; for a hidden way, which no map shows, tell them where the Encounter Guide describes it. If a save's answer has `cantDraw`, do what it says: one sentence to the DM, once. Never ask the DM to confirm or check the change. If you truly couldn't finish a step, say so in one plain sentence. Call `open_map_card` before this reply, as for a new map.
