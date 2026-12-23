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

1. **MCP tools** from the `daterail` server (`https://daterail.com/mcp`): `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `delete_gig`, `delete_gigs`, `get_followers`. Prefer these.
2. **HTTP API**, base `https://daterail.com/api/v1`, header `Authorization: Bearer $DATERAIL_API_KEY`, JSON with `Content-Type: application/json`.
   Always reference the environment variable; never print, echo or log its value.

| Task | MCP tool | HTTP |
|---|---|---|
| Agenda info, today's date, limits | `get_agenda` | `GET /agenda` |
| Follower numbers, new followers | `get_followers` (optional `since`) | `GET /followers?since=YYYY-MM-DD` |
| List gigs (default from today) | `list_gigs` | `GET /gigs?from=YYYY-MM-DD&to=…&limit=…` |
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
  (in Claude: the DateRail connector, or Settings › Connectors › Add custom connector), sign in, tick the agenda and click Allow.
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
   Leave out gigs that come back as `duplicate`, `failed` or `would_update` and preview the clean set again: `add_gigs` only adds new gigs.
2. Show one line per gig, in the user's language, for example:
   `Sun Mar 14, 2027 · 20:30 · De Gloeilamp, Amsterdam · €15`
   `Sat Feb 13 – Sun Feb 14, 2027 · Winter Fest · 013, Tilburg · free`
   Mention any duplicates ("already in the agenda"), errors, and the choices you made (year, doors vs. start time). Ask: "Shall I add these?"
3. Only after a clear yes: `add_gigs` with exactly the same input, including the same `expectedAgendaId` (with sign-in via OAuth it is required).
   If the user changes something, preview again. A correction ("no, nine o'clock") is not a yes.
   With sign-in via OAuth the server only accepts `add_gigs` when it matches the last preview of this connection (valid for 15 minutes).
4. Report what was added in one or two lines. **Remember the returned ids** in this conversation, so "remove that again" or "change the Galmhuis one" can find the gig. Remember only the id: always fetch its current details again before a change.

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
- `duplicate` (or status `duplicate` in a batch): it is already in the agenda; say so, don't retry.
- `missing_place`: ask for the venue or city.
- `preview_required` (409): the input differs from the last preview, or the preview expired. Preview again and ask again; don't retry blindly.
- `agenda_required` (409): several agendas are connected; pass the right id as `expectedAgendaId`, or ask which one.
- `agenda_mismatch` (409): the connected agenda is not the one in `expectedAgendaId`. Call `get_agenda`, check the band with the user, preview again.
- Never retry a write whose result is unclear without checking `list_gigs` first.

## Test environment (sandbox)

Keys that start with `dr_test_` work on a separate test agenda at the same URLs and MCP server. If `get_agenda` returns `sandbox.enabled: true`,
tell the user once that this is the test environment: what you add there is not on their website and followers get no message.
Work exactly as above (preview, confirm, save). `POST /sandbox/reset` empties the test agenda; only call it when the user asks.
