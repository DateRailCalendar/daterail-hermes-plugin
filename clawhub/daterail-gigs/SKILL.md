---
name: daterail-gigs
description: Add, change, list or remove gigs (concerts, shows, events) in a DateRail agenda from plain chat text, like "zet 14 maart Paradiso Amsterdam 20:30 erbij", a pasted mail from a booking agent, or "maak Vera uitverkocht". Use whenever the user wants something in, out of, or changed in their DateRail agenda, or asks what is in it.
homepage: https://daterail.com/developers
metadata:
  openclaw:
    homepage: https://daterail.com/developers
    primaryEnv: DATERAIL_API_KEY
    envVars:
      - name: DATERAIL_API_KEY
        required: false
        description: DateRail API key (dr_… or test key dr_test_…), created in DateRail under Optredens › API en AI-assistenten. Used by the DateRail MCP server header and the HTTP API fallback. Never paste it into the chat.
---

# DateRail gigs

DateRail (https://daterail.com) is a hosted gig agenda that bands and venues show on their website.
This skill turns what the user says into structured gigs, shows them for confirmation, and saves them through the DateRail API.

## How to reach DateRail

Use the first that works:

1. **MCP tools** from the `daterail` server (`https://daterail.com/mcp`): `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `delete_gig`, `delete_gigs`. Prefer these.
2. **HTTP API**, base `https://daterail.com/api/v1`, header `Authorization: Bearer $DATERAIL_API_KEY`, JSON with `Content-Type: application/json`.
   Always reference the environment variable; never print, echo or log its value.

| Task | MCP tool | HTTP |
|---|---|---|
| Agenda info, today's date, limits | `get_agenda` | `GET /agenda` |
| List gigs (default from today) | `list_gigs` | `GET /gigs?from=YYYY-MM-DD&to=…&limit=…` |
| Preview new gigs (saves nothing) | `preview_gigs` | `POST /gigs` with `{"gigs":[…],"dryRun":true}` |
| Add gigs (max 50 per call) | `add_gigs` | `POST /gigs` with `{"gigs":[…]}` |
| Preview a change | `update_gig` with `dryRun: true` | `PATCH /gigs/{id}` with the changed fields and `"dryRun":true` |
| Change a gig (only the fields you send) | `update_gig` | `PATCH /gigs/{id}` |
| Delete one gig | `delete_gig` | `DELETE /gigs/{id}` |
| Delete several gigs (max 50) | `delete_gigs` | `POST /gigs/delete` with `{"ids":["m1","m2"]}` (`"dryRun":true` to check) |

`dryRun` may go in the JSON body or as `?dryRun=true`. A change preview returns `before` and `gig` (old and new). Ids look like `m123`.

If nothing works, explain the one-time setup and stop: the user creates a key in the DateRail app under
**Optredens › API en AI-assistenten** and puts it in the assistant's MCP settings or in the `DATERAIL_API_KEY`
environment variable (Hermes: `~/.hermes/.env`, OpenClaw: `~/.openclaw/.env`; see https://daterail.com/developers). **Never ask the user to paste the API key into the chat.**
If they paste one anyway, do not repeat it, and tell them to revoke it in the app and make a new one, because it is now in the chat history.

## Turning text into gigs

Call `get_agenda` once per conversation to learn the agenda name, timezone and **today's date**. Then for each gig:

- `date`: `YYYY-MM-DD`. Resolve "14 maart", "vr 8 jan", "eind januari, de 30e", "next Saturday" against today, choosing the next upcoming date. If the user also gave a weekday, check it matches; if not, ask.
- `time`: the **start time** (`aanvang`, `begin`, `show`) as `HH:MM`, 24h. "half negen 's avonds" is 20:30, "21u" is 21:00, "8pm" is 20:00. Put the doors time in `notes` ("Deuren 19:30"). Leave `time` out if none is given.
- `venue` and `city` separately ("Paradiso Amsterdam" → venue Paradiso, city Amsterdam). Use the **main venue name** in `venue` and put a hall or room ("kleine zaal", "Oude Zaal") in `notes`; that keeps duplicate detection working. Never invent a city the user did not imply; ask if unsure.
- Festival or named event: its name in `title`, the location in `venue`/`city`. Multi-day: `endDate` is the last day ("13 en 14 februari" → date 13th, endDate 14th).
- `price` as written ("€17,50"). Free entry ("gratis", "free", "vrije toegang"): `status: "free"` and no price, unless another status applies (optie, uitverkocht); then use that status and put "gratis" in `price`.
- `ticketUrl` for a ticket link; `infoUrl` for another link.
- `status`: `tentative` for "optie", "onder voorbehoud", "nog niet bevestigd"; `soldout` for "uitverkocht"; `cancelled` for "afgelast"; `postponed` only when it is postponed **without** a new date. Otherwise leave it out (confirmed).
- `notes`: only extra facts (doors time, hall, support act). Do not repeat the status there ("optie", "onder voorbehoud"); the status already says it, and a stale note would contradict a later change.
- A missing time is fine: leave `time` out and don't ask, unless the user wants it.
- One message with several gigs becomes one call with several objects.

## Adding: preview, confirm, save

1. `preview_gigs` with `{ "gigs": [...] }`. Nothing is saved.
2. Show one line per gig, in the user's language, for example:
   `zo 14 mrt 2027 · 20:30 · Paradiso, Amsterdam · €15`
   `za 13 – zo 14 feb 2027 · Winterfeest · 013, Tilburg · gratis`
   Mention any duplicates ("staat er al in"), errors, and the choices you made (year, doors vs. start time). Ask: "Zal ik deze toevoegen?"
3. Only after a clear yes: `add_gigs` with exactly the same input. If the user changes something, preview again.
4. Report what was added in one or two lines. **Remember the returned ids** in this conversation, so "haal dat weer weg" or "pas die van Vera aan" can use them.

## Changing or removing

- Find gigs with `list_gigs` (or use ids you remember). For past gigs pass an earlier `from`. If several match, ask which one.
- Change: `update_gig` with the id, only the changed fields and `dryRun: true`; the preview returns `changes` (`field`, `from`, `to`); show them for all gigs at once, one line per gig (`za 16 jan, Vera, Groningen: optie → bevestigd`), and ask once. Then send the same changes without `dryRun`. To make an option definite, send `status: "confirmed"` explicitly. To clear a field, send it as `""`. "Verplaatst naar 19 februari" is a new `date`, status unchanged.
- Remove: check the ids with `delete_gigs` and `dryRun: true`, list every gig that will go in date order (date and venue), and ask for one explicit yes for that list. Then use `delete_gigs` with all ids in one call (or `delete_gig` for one). Never delete gigs the user did not clearly mean.

## Limits and errors

Errors look like `{ "error": { "code", "message", "field" } }`. Fix what you can (for example a date format), otherwise tell the user plainly what is missing.

- Free plan: 20 requests per minute per key and 100 changes per day; Pro: 60 and 2000. Previews count toward the per-minute limit, not the daily one. Use the batch calls above instead of one call per gig.
- `rate_limited` (429): wait the `retryAfter` seconds from the error (also in the `Retry-After` header), tell the user you are waiting, then continue where you left off.
- `quota_exceeded`: the daily limit is reached; tell the user and stop.
- `unauthorized`: key missing, wrong or revoked; point to the setup above. `insufficient_scope`: the key is read-only.
- `duplicate` (or status `duplicate` in a batch): it is already in the agenda; say so, don't retry.
- `missing_place`: ask for the venue or city.

## Test environment (sandbox)

Keys that start with `dr_test_` work on a separate test agenda at the same URLs and MCP server. If `get_agenda` returns `sandbox.enabled: true`,
tell the user once that this is the test environment: what you add there is not on their website and followers get no message.
Work exactly as above (preview, confirm, save). `POST /sandbox/reset` empties the test agenda; only call it when the user asks.
