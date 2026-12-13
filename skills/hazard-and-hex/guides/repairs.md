# Repairing a refused save

Read when a save is refused or you patch a saved Encounter Guide.

If a save is refused, each error's `message` and `detail` name the field and how to fix it. A sentence is said once: an error whose `message` or `detail.allowed` reads `Same as errors[N].` says what error N says there, and keeps its own facts and fix. Send only the fix: the same tool with the refusal's `draft.draftHash` as `draftHash` and `changes` in place of the payload, each path an error's `path` as a list: `{"draftHash":"…","changes":[{"paths":[["regions",5,"environment","traversal"]],"value":"blocked"}]}`. Use `"remove": true` in place of `value` to delete a field or list item, and send an error's `detail.fix` as it is; when it carries `detail.changes` instead, that is a list in the same shape as `changes`, sent as it is. Every path names the draft as you read it: values apply first, removes last, so no index shifts between changes. Set each place once; to add several items to a list, put the first at the list's length as you read it and each next one at one more. With no `draft`, resend the whole payload. Fix the feature; never leave it out to get the save through.

To edit the saved Encounter Guide, not a refused one, call `put_encounter_plan` with `draftHash` `"saved"` and `changes`, each path starting at `plan`.

