---
name: daterail-gigs
description: Add, change, list or remove gigs (concerts, shows, events) in a DateRail agenda from plain chat text, like "add March 14, De Gloeilamp Amsterdam, 8:30pm", a pasted email from a booking agent, or "mark the Galmhuis show as sold out". Works in any language the user writes in. Use whenever the user wants something in, out of, or changed in their DateRail agenda, or asks what is in it.
homepage: https://daterail.com/developers
metadata:
  openclaw:
    homepage: https://daterail.com/developers
    primaryEnv: DATERAIL_API_KEY
    envVars:
      - name: DATERAIL_API_KEY
        required: false
        description: DateRail API key (dr_… or test key dr_test_…), created in DateRail under Shows › API and AI assistants. Used by the DateRail MCP server header and the HTTP API fallback. Never paste it into the chat.
---

# DateRail gigs

DateRail (https://daterail.com) is a hosted gig agenda that bands and venues show on their website.
This skill turns what the user says into structured gigs, shows them for confirmation, and saves them through the DateRail API.

## How to reach DateRail

Use the first that works:

1. **MCP tools** from the `daterail` server (`https://daterail.com/mcp`): `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `update_gigs`, `update_series_date`, `delete_gig`, `delete_gigs`, `get_followers`, `get_stats`, `get_schedule_conflicts`, `get_changes`, `undo_changes`, `start_import`, `end_import`, `list_imports`, `undo_import`. Prefer these.
2. **HTTP API**, base `https://daterail.com/api/v1`, header `Authorization: Bearer $DATERAIL_API_KEY`, JSON with `Content-Type: application/json`.
   Always reference the environment variable; never print, echo or log its value.

| Task | MCP tool | HTTP |
|---|---|---|
| Agenda info, today's date, limits | `get_agenda` | `GET /agenda` |
| Follower numbers, new followers | `get_followers` (optional `since`) | `GET /followers?since=YYYY-MM-DD` |
| List gigs (default from today) | `list_gigs` | `GET /gigs?from=YYYY-MM-DD&to=…&limit=…&offset=…`, or `?query=…` to search |
| Preview new gigs (saves nothing) | `preview_gigs` | `POST /gigs` with `{"gigs":[…],"dryRun":true}` |
| Add gigs (max 50 per call) | `add_gigs` | `POST /gigs` with `{"gigs":[…]}` |
| Preview a change | `update_gig` with `dryRun: true` | `PATCH /gigs/{id}` with the changed fields and `"dryRun":true` |
| Change a gig (only the fields you send) | `update_gig` | `PATCH /gigs/{id}` |
| Delete one gig | `delete_gig` with `id` | `DELETE /gigs/{id}` |
| Delete one gig by its `externalId` | `delete_gig` with `externalId` | `DELETE /gigs/by-external-id/{externalId}` |
| Delete several gigs (max 50) | `delete_gigs` | `POST /gigs/delete` with `{"ids":["m1","m2"]}` and/or `{"externalIds":["show-1"]}` (`"dryRun":true` to check) |

`dryRun` may go in the JSON body or as `?dryRun=true`. A change preview returns `before` and `gig` (old and new). Ids look like `m123`.
Deleting by `externalId` is idempotent: if no gig has it (anymore), the answer is `deleted: false` (or the value is in `notFoundExternalIds`), not an error. Unknown `ids` come back in `notFound`.

If nothing works, explain the one-time setup and stop. There are two ways:

- **Sign in with DateRail** (Claude, ChatGPT and other apps that support MCP with OAuth): connect `https://daterail.com/mcp` as a connector
  (in Claude: the DateRail connector, or [Customize › Connectors](https://claude.ai/customize/connectors) › Add custom connector;
  on Team and Enterprise plans an admin adds it first), sign in, tick the agenda and click Allow.
  They can tick several agendas, also from a second DateRail account; each stays revocable on its own.
- **API key** (Claude Code, Codex, Hermes, OpenClaw, scripts): the user creates a key in the DateRail app under
  **Shows › API and AI assistants** and puts it in the assistant's MCP settings or in the `DATERAIL_API_KEY`
  environment variable (Hermes: `~/.hermes/.env`, OpenClaw: `~/.openclaw/.env`; see https://daterail.com/developers).

**Never ask the user to paste the API key or a password into the chat.**
If they paste one anyway, do not repeat it, and tell them to revoke it in the app and make a new one, because it is now in the chat history.

## Turning text into gigs

Call `get_agenda` once per conversation to learn the agenda's `id`, name, timezone and **today's date**.
If `get_agenda` returns a list in `agendas`, this connection covers several agendas: use the one the user names, and pass its `id` as `expectedAgendaId` in **every** call. Switching ("now for The Lantern Moths") just means using that agenda's id from then on; no reconnecting. If it is not clear which agenda they mean, ask; never guess. Name the agenda in every preview and confirmation.
If the user names a band or venue that is not connected at all, stop before sending gig data: say which agendas are connected and ask them to reconnect DateRail and tick every agenda they want to use, also from another DateRail account. Never silently put gigs in another band's agenda.
Then for each gig:

- `date`: `YYYY-MM-DD`. Resolve "March 14", "Fri Jan 8", "end of January, the 30th", "next Saturday" against today, choosing the next upcoming date. If the user also gave a weekday, check it matches; if not, ask.
- `time`: the **start time** ("start", "show", "showtime", "on stage") as `HH:MM`, 24h. "half past eight in the evening" is 20:30, "9pm" is 21:00, "21h" is 21:00. Put the doors time in `notes` ("Doors 19:30"). Leave `time` out if none is given.
- `venue` and `city` separately ("De Gloeilamp Amsterdam" → venue De Gloeilamp, city Amsterdam). Use the **main venue name** in `venue` and put a hall or room ("small hall", "Upstairs") in `notes`; that keeps duplicate detection working. Never invent a city the user did not imply; ask if unsure.
- Festival or named event: its name in `title`, the location in `venue`/`city`. Multi-day: `endDate` is the last day ("February 13 and 14" → date 13th, endDate 14th).
- `price` as written ("€17.50", "$25"). Free entry ("free", "free admission", "no cover"): `status: "free"` and no price, unless another status applies (on hold, sold out); then use that status and put "free" in `price`.
- `ticketUrl` for a ticket link; `infoUrl` for another link.
- `status`: `tentative` for "on hold", "hold", "option", "TBC", "not confirmed yet"; `soldout` for "sold out"; `cancelled` for "cancelled", "called off"; `postponed` only when it is postponed **without** a new date. Otherwise leave it out (confirmed).
- `notes`: only extra facts (doors time, hall, support act). Do not repeat the status there ("on hold", "TBC"); the status already says it, and a stale note would contradict a later change.
- `details` and `detailsLabel`: longer practical info that visitors expand under the gig, such as jam session rules, a diversion, limited parking or a bad weather plan. Use it when the user gives more than one short line. Plain text, blank lines between paragraphs, `- ` lists, `**bold**`, `[text](https://…)`; at most 1500 characters. `detailsLabel` is the heading ("Jam session rules"); leave it out for "Good to know". Everyone can read it, so no private phone numbers or codes. Something urgent ("road closed") also goes briefly in `notes`.
- `amounts`: a list of what there is on this date and what one share gets, for a harvest garden, a vegetable box or workshop materials: `[{"name":"Lettuce","amount":1,"unit":"head/heads","state":"limited","place":"bed 4"}]`. `state` is `limited` or `gone`; only `name` is required. It replaces the whole list. If the reply has `amountsWaiting`, the owner must approve the new list first (they get an email): tell the user it is not online yet.
- A missing time is fine: leave `time` out and don't ask, unless the user wants it.
- One message with several gigs becomes one call with several objects.

## Adding: preview, confirm, save

1. `preview_gigs` with `{ "expectedAgendaId": "<agenda.id from get_agenda>", "gigs": [...] }`. Nothing is saved.
   A gig that is `duplicate` (or `would_update`) has a `conflict`: the new gig, the existing gig, `existingId` and the reason. Show both and ask what to do, then preview the whole list again with the choice on that gig, as `onConflict` plus `conflictId` (the `existingId`):
   `create_anyway` (a different gig, add it too), `merge` (only fill in what is still empty), `update_existing` (the new values win; empty ones clear nothing) or `skip`.
   Never pick for the user, and never change a correct date, time, venue or city to get around a conflict. A different start time is simply a second gig; if the result has `sameDay`, mention what else is on that day.
   If the result has `scheduleConflicts`, a musician already plays with another project around that date. Always say so, with the level (`impossible`, `possible` or `fits`), and let the user decide; it blocks nothing. With `self: false` only that this member is booked is known: never guess where or with whom.
   Fix or leave out gigs that come back as `failed`.
2. Show one line per gig, in the user's language, for example:
   `Sun Mar 14, 2027 · 20:30 · De Gloeilamp, Amsterdam · €15`
   `Sat Feb 13 – Sun Feb 14, 2027 · Winter Fest · 013, Tilburg · free`
   Mention any duplicates ("already in the agenda"), errors, and the choices you made (year, doors vs. start time). Ask: "Shall I add these?"
3. Only after a clear yes: `add_gigs` with exactly the same input, including the same `expectedAgendaId` (with sign-in via OAuth it is required).
   If the user changes something, preview again. A correction ("no, nine o'clock") is not a yes.
   After the yes, call `add_gigs` with only `expectedAgendaId` and the `previewId` from the preview (valid for 60 minutes): DateRail saves exactly what was shown. With sign-in via OAuth the server only saves what was previewed.
4. Report what was added in one or two lines. **Remember the returned ids** in this conversation, so "remove that again" or "change the Galmhuis one" can find the gig. Remember only the id: always fetch its current details again before a change.

## Large imports, old gigs and undo

- More than 50 gigs: agree on the limits first (which agenda, at most how many, past gigs only, only new ones, private gigs hidden, how long) and get one explicit yes. Then `start_import` with those limits, and `add_gigs` with `{ "sessionId": "ses_…", "gigs": [...] }` per batch of up to 50, without a preview per batch. DateRail enforces the limits; never widen them without asking. Report per batch what was created, skipped and failed, and close with `end_import`.
- Old gigs: set `importMode: "historical"` in the preview (a session with `onlyPast` does this by itself). Only gigs before today are accepted, and followers and webhooks hear nothing.
- Undo: every batch returns an `importId`. Call `undo_import` with that id (or the `sessionId` for the whole import) and `dryRun: true`, say how many gigs will be removed and restored, get a yes, then call it without `dryRun`. Gigs changed after the import are listed in `kept` and stay. `list_imports` shows recent imports.
- Over REST: `POST /imports` (start), `GET /imports`, `POST /imports/{id}/undo`, `POST /imports/{sessionId}/end`.

## History, statistics and sources

- `get_agenda` returns `api`: the version, `features` and recent changes. If something listed there is missing from your tools, your tool definitions are outdated: ask the user to refresh the connection.
- "What changed?" or "who changed this?": `get_changes` (optionally one `gigId`), kept for 60 days. To fix a mistake: `undo_changes` with the `changeIds` and `dryRun: true`, show it, get a yes, then without `dryRun`.
- Own fields and labels: `get_agenda` lists them in `agenda.fields` (key, label, type, and for a label its `options`). Fill them with `extra`, e.g. `{"extra":{"lineup":"Quartet"}}`; only the keys you send change and `""` empties one. New fields are made by the owner in DateRail, so if one is missing, say so instead of putting it in the title.
- Fixed series ("every first Tuesday"): one gig with `repeat` (`weekly`, `2weekly`, `monthly`, `monthly-weekday`, `daily` or an iCal rule such as `FREQ=MONTHLY;BYDAY=1TU`) and `repeatUntil`. `date` is the first date. Show `seriesDates` from the preview, and ask for the end date if there is none.
- One evening of a series: `update_series_date` (`skip`, `cancel`, `move`, `keep`, `add`, `undo`), never `update_gig`, which changes the whole series.
- Every gig has a `version`. Send the `version` you showed the user along with a change or deletion. On `gig_changed` nothing was saved: show `current`, say that it was changed in the meantime, and preview again.
- "My agenda", "all my gigs": `list_gigs` returns the whole schedule, including the bands and projects linked to the agenda (`linkedAgendas` in `get_agenda`; through REST add `includeLinkedProjects=true`). Name the `agenda` with each gig and offer in one sentence to show only one (`onlyAgendaId`). Change a gig only with its own `agenda.id` as `expectedAgendaId`; `editable: false` means this connection can only read it. Hidden and private gigs are there for the personal planning of the user: never publish or share them without asking. Add a new gig to the agenda of the band that plays; ask when that is not clear. `possibleDuplicateOf`: ask, never assume.
- Finding a gig: `list_gigs` with `query` (words from title, venue, city, tour, notes) searches all dates; `status` and `visibility` filter, `offset` pages.
- The same or different changes on several gigs: `update_gigs` with `updates` (max 50, each with an `id`), first with `dryRun: true`, one yes for the whole list. The `importId` in the answer undoes the batch with `undo_import`.
- Totals ("how many gigs in 2019", countries, cities, venues): `get_stats`, not a full `list_gigs`. Read its `note`: private and hidden gigs are included.
- "Am I booked twice?": `get_schedule_conflicts` lists upcoming double bookings between linked bands, with travel time.
- If you looked something up, add `source` to the gig: `url`, `name`, `checkedOn`, `confidence`, and `fields` for a source per field. Only the owner sees it. Never invent a source.
- Fields the owner filled in by hand stay when you send a known `externalId` again; they come back in `kept`.
- Over REST: `GET /changes`, `POST /changes/undo`, `GET /stats`.

## Always work from the current gig

Every gig the server returns has an explicit `status` and `visibility` (`public`, `private` or `hidden`), also when it is confirmed and public. Use only those values: never fill in a status or visibility from memory, from an earlier turn or by guessing. Before every change or removal, fetch the gig again with `list_gigs` (with `from`/`to` around its date), even if you saw it earlier in the conversation; someone may have changed it in DateRail since. In every preview and confirmation show the full current details: date, time, venue, city, status and visibility, then what changes.

## Changing or removing

- Find gigs with `list_gigs`, also when you remember the id: always the fresh result, never details from memory. For past gigs pass an earlier `from`. If several match, ask which one.
- Change: `update_gig` with the id, only the changed fields and `dryRun: true`; the preview returns `before` (the full current gig), `gig` (the full gig after the change), `changes` (`field`, `from`, `to`) and `readable`. Show for all gigs at once, per gig the full current details with status and visibility and then the changes (`Sat Jan 16 · Galmhuis, Groningen · on hold · public: on hold → confirmed`), and ask once. Then send the same changes without `dryRun`. To make an option definite, send `status: "confirmed"` explicitly. To clear a field, send it as `""`. "Moved to February 19" is a new `date`, status unchanged.
- Remove: check the ids with `delete_gigs` and `dryRun: true`, list every gig that will go in date order (date and venue), and ask for one explicit yes for that list. Then use `delete_gigs` with all ids in one call (or `delete_gig` for one). If the user or their app works with their own `externalId`s, you may pass those instead of looking up the ids. A gig that turns out to be already gone is not a problem; say so in one line. Never delete gigs the user did not clearly mean.

## Followers

For "how many followers do we have?" or "any new followers?" call `get_followers`. It returns `followers` (the total), `newFollowers` (today, last 7 and last 30 days), `lastNewFollowerOn` and, with `since`, the number per day from that date. Answer in one or two lines and name the agenda.
These are numbers and days only. Who follows, their email address or where they live is not available here; if the user asks, say so and point to **Followers** in the DateRail app. Never guess who a new follower is.
DateRail does not send a message to this chat when someone follows: the numbers are from the moment of asking.
If the tool is missing, the connection has an older tool list: ask the user to refresh or reconnect DateRail.

## Limits and errors

Errors look like `{ "error": { "code", "message", "field" } }`. Fix what you can (for example a date format), otherwise tell the user plainly what is missing.

- Free plan: 20 requests per minute per key and 30 changes per month (up to 5 unused ones carry over to the next month), and at most 25 upcoming gigs in the agenda. Pro: 60 requests per minute, no monthly limit and no gig limit. Previews count toward the per-minute limit, not the monthly one. Use the batch calls above instead of one call per gig.
- `rate_limited` (429): wait the `retryAfter` seconds from the error (also in the `Retry-After` header), tell the user you are waiting, then continue where you left off.
- `quota_exceeded`: the monthly allowance is used up; tell the user when it resets (`error.resetsAt`) and that Pro has no limit, and stop.
- `gig_limit`: the Free plan holds at most 25 upcoming gigs; nothing was added. Tell the user, existing gigs stay; adding works again once one has passed, or with Pro.
- `pro_required`: this needs Pro (writing through the REST API, webhooks, Zapier, Make, n8n); tell the user.
- `unauthorized`: key missing, wrong or revoked; point to the setup above. `insufficient_scope`: the key is read-only.
- `duplicate` (or status `duplicate` in a batch): it seems to be in the agenda already; show `conflict` and let the user choose (see above). Don't retry without a choice.
- `conflict_changed`: the existing gig is no longer a match; preview again. `conflict_ambiguous`: several gigs match; ask which one and pass its id as `conflictId`.
- `missing_place`: ask for the venue or city.
- `preview_required` (409): the input differs from the last preview, or the preview expired. Preview again and ask again; don't retry blindly.
- `agenda_required` (409): several agendas are connected; pass the right id as `expectedAgendaId`, or ask which one.
- `agenda_mismatch` (409): the connected agenda is not the one in `expectedAgendaId`. Call `get_agenda`, check the band with the user, preview again.
- `preview_changed` (409): the agenda changed since the preview, nothing was saved; `changed` lists what is different. `preview_expired`: preview again.
- Every error also has `retryable`, `newPreviewRequired` and `actions` (what you can do), and `gigIds` when existing gigs are involved.
- Result unclear after a timeout? Repeat `add_gigs` with the same `previewId` (or the same `sessionId` and gigs): nothing is saved twice, and `replayed: true` means it had already worked. For any other write check `list_gigs` first.

## Test environment (sandbox)

Keys that start with `dr_test_` work on a separate test agenda at the same URLs and MCP server. If `get_agenda` returns `sandbox.enabled: true`,
tell the user once that this is the test environment: what you add there is not on their website and followers get no message.
Work exactly as above (preview, confirm, save). `POST /sandbox/reset` empties the test agenda; only call it when the user asks.
