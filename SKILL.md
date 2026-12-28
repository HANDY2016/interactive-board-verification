# Interactive Board Verification

## Inventory every tappable thing

- List every interactive element before you build or edit a board, dashboard or Space. Cover count cards, stat numbers, tabs, filters, row actions, login and open buttons, copy buttons, archive and dispatch controls, and external links.

- Give each count a defined scope. Write down exactly which records sit behind the number, so the expanded or jumped-to view can be checked against it.

- Treat a number with no expansion and no section it jumps to, a button with no visible effect and a link that opens nowhere as defects, even when the page renders and the build reports success.

## Make counts expand in place

- Expand a tapped count in place, directly under or over the card the user tapped, unless that count is a navigation stat for a section further down the board. Never make the user hunt by scrolling for the records the number stands for.

- Show the full records behind the number in the expansion or the section it jumps to, with the detail fields the user asked for on each record. A count of nine opens nine named items, not a summary of them.

- Reconcile every count against its expanded list or the section it jumps to before delivery. Fix any mismatch between the number shown and the items listed, and say plainly when a record is missing a detail field instead of leaving it silently blank.

## Make buttons and links do something visible

- Wire every button to a visible result in the same view, such as an opened panel, a changed state, a confirmation or a copied value with feedback. A tap that changes nothing the user can see has failed, whatever the code did.

- Open external and login links on the surface the user is actually using, and keep a copyable plain link beside any button whose opening depends on the client, browser or device. The fallback lets the user proceed when the tap is swallowed.

- Keep destructive, archiving and dispatch actions reversible or confirmed, and show the new state immediately after the action so the user can see it took.

## Place sections and queues where the user expects them

- Name the exact section and its neighbours before moving or adding one. When the user points at a screenshot or says a part belongs at the top, restate which titled section moves and what sits directly above and below it, and confirm that reading before a large edit. Preserve the established top order and its jump stats unless the user explicitly moves them, and never put a new section at the very top by default.

- Give a long board a floating back-to-top control and section anchors. Verify every top-stat jump lands on the section its label promises, with the records that stat counts.

- Keep a do-now or recommended queue threshold-based, never slot-based. Only items that are genuinely urgent or high value enter it, completing them never auto-promotes the next backlog items to refill a fixed number, and zero recommendations is a valid state to display plainly. An always-full queue reads as endless work and destroys the signal the queue exists to give.

- Keep the backlog separate from the recommendation queue and order it for how the user will work it. Group items that share one account, company or system so a single login session clears the group, put larger groups first when batching matters, and keep scores visible inside that grouping instead of letting score order scatter one session across the list.

- Subdivide a category once it grows past the size the user agreed is scannable, rather than letting one long list bury new records. Mark a distinguishing attribute such as origin or type as a tag on each record inside its category instead of splitting the board into parallel columns, unless the user asks for separate columns.

## Verify by tapping, not by building

- Exercise every element in your inventory after each build and after each edit, not only the element you just changed. Edits routinely break neighbouring handlers, counts and links.

- Read the saved artifact and its declared actions back with the artifact tools, and check that each handler exists, points at real data and returns the records its label promises.

- Test with the data the board really holds, including an empty category and a category with many records. Empty states say so in words instead of showing a dead number.

- Name the exact element you could not test in the user's own client, such as a phone tap or a desktop browser handoff. Ask the user to tap that one element to accept it, and do not call it fixed before they confirm.

## Apply exclusion rules to the visible board

- Apply a new exclusion or filter rule to the records already on the board as well as to new intake, scans and write paths. Blocking only new arrivals leaves excluded items in front of the user and reads as the rule being ignored.

- Check every user-visible view after applying the rule, including pending lists, rankings and top items, counts, recommendations and the latest scan results. Confirm each view holds no excluded record, and name any deliberate exception that stays and why.

- Before explaining an apparent breach, check whether the offending records predate the rule or arrived after it. Do not claim the new intake failed, or admit that it did, until the records' source and timing establish which happened.

## Never replace a board with a partial dataset

- Read the board's current state and record its total and per-category record counts before any whole-table or whole-file write, including scheduled snapshots and delegated updates.

- Merge new values into the full existing set. Records checked in this run are an update subset, never the new whole, and records not checked this run keep their last known values with that staleness shown rather than disappearing.

- Stop and ask the user before writing when the new count is lower than the old count, unless the user explicitly ordered those deletions. A drop caused by a partial check is data loss, not a refresh.

- Re-read the board after writing and verify the counts and record keys match the expected set before reporting done. State the before and after counts in the report, and put this guard and the count report in the brief whenever the write is delegated.

## Reconcile a summary board against every source

- Before seeding, refreshing or calling a summary or overview board complete, inventory every source that can hold its items. Check the main chat and side chats, saved memory, tracked items and goals, scheduled jobs, and the other boards or ledgers the summary draws from. Any one source, including the old board and the tracking list, is a subset until the others agree.

- Build the candidate list from those sources and dedupe by a stable key for each item. Keep recurring obligations as separate items per channel, platform or cadence when the user acts on them separately, instead of collapsing them into one line that hides which ones are still open.

- Include display-only deadlines and commitments the user wants shown even when they asked for no reminder and no tracking. Absence from the tracking list is not an exclusion, and only an explicit do-not-show instruction keeps such an item off the board.

- Check each item's status and values against the latest source before writing, not against the snapshot being migrated. Work already finished elsewhere must not stay marked as needing the user, and a changed limit, date or rule must replace the old wording everywhere it appears on the board.

- Report the coverage with the result. Name the sources checked, give the before and after item counts, and list what was added or corrected. Do not call the board complete while a source remains unchecked. Name that source and what it might still hold instead.

## Propagate every change to every mirror in the same turn

- Treat creating, completing, cancelling or rescheduling a task, changing a schedule or time, changing a record status such as registered, archived or verified, and changing a rule, limit or threshold as sync triggers. Update every mirror in the same turn the change happens. A daily or weekly reconciliation is a backstop that catches misses, never the primary update path, and a change reported as done while a mirror still shows the old state is not done.

- Inventory the mirrors before you report the change. Check the summary or overview board, the detail board the record lives on, tracked items and goals, the scheduled job definition itself, and any registry, ledger or memory note that restates the same fact. Search each mirror for the old value or old wording, including cancelled items that must disappear rather than linger as stale advice.

- Verify a newly added record is findable where the user will look for it in the same turn. Search the detail board by the record name and check any new or today section the board carries. A record integrated in the backend but invisible on the board, or present only under a category the user would not open, is not done, and correct totals do not prove the user can find it.

- Search the copies a visible page check never sees. Board copy such as footers, legends, subtitles, empty states and help text, published feed or dynamic posts and idea cards, scheduled job prompt bodies, helper scripts and their constants, seed and fallback data, guards and scan lists, and any draft, proposal or profile copy that restates a time, limit, count or rule are all mirrors. Grep for the old value across those places before presenting a draft that restates the fact and before reporting a change done, since a stale copy in a job body will instruct the next run and a stale seed revives the old state on reset.

- Render times, counts, limits and rules from the stored source wherever they appear. When that source cannot be read, fail closed and report it rather than falling back to a hardcoded old value. When a value must stay hardcoded, list that spot as a mirror to update with every change.

- Check the next occurrence whenever you reschedule a recurring job. Moving a job later on a day it already ran creates a second run that day, and moving it earlier can skip the occurrence the user expected. Read back the next run time after the change and state any same-day duplicate or skipped occurrence before the user confirms. Then arrange the chosen skip, temporary disable with a dated re-enable, or one-off catch-up in the same turn instead of leaving the side effect for the user to spot.

- Keep one source of truth per kind of fact and let other boards mirror it. Do not hand-maintain the same list, ranking or threshold in several places. When a recommendation or ranking is shown to the user, read it from the board that owns the score at that moment, and name any deliberate deviation from that order with its reason instead of quietly reordering.

- List an obligation separately in every view where the user looks for it, even when its execution is merged into another job or routine. Merged execution is not merged display, and an item present in one section but absent from the routines or schedule section still reads as missing.

- Verify the write semantics of any partial update action before you rely on it. An action described as updating only the sections passed may still clear the sections left out. Test it or read the saved state back and confirm untouched sections kept their records and counts, and pass the full set whenever the semantics are unproven.

- Prefer code enforcement over remembered discipline where the board allows it. Add server-side guards that reject a write carrying a superseded limit or threshold, or a shrinking record set, and a mechanical diff between sources that names missing or mismatched items. A rule that depends on the agent remembering it in every chat will be missed in one of them.

- Report the propagation with before and after counts for each mirror you touched, and name any mirror you could not update in the same turn and when it will be fixed. Do not leave a known stale mirror for the next scheduled reconciliation to catch without saying so.

## Deliver with an acceptance path

- Tell the user which specific numbers and buttons to tap first, and what each one should show. Keep the list short enough to run in under a minute.

- Report what you verified yourself, what still needs the user's tap and what fallback to use if a tap does nothing.

- When the user reports a dead tap, reproduce that exact element first and fix it before redelivering. A second dead tap on the same board costs more trust than the first.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Prefer fewer, larger tap targets over many small ones when a board is mainly used on a phone. A count the user cannot reliably tap reads as a dead count.
