# DateRail for Hermes Agent and OpenClaw

Keep your [DateRail](https://daterail.com) gig agenda up to date from a chat. Say
"add March 14, De Gloeilamp Amsterdam, 8:30pm, tickets €15" or "mark the Galmhuis show as sold out",
and the agent turns it into a proper gig, shows it to you first and only saves it after you say yes.
It can also list what is coming up, change gigs, remove them (always after an explicit yes) and tell you how many followers you have.

This is an [Agent Plugins v1](https://agent-plugins.org) package with two parts:

- **MCP server** `daterail` at `https://daterail.com/mcp` (Streamable HTTP), 18 tools:
  `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `update_gigs`, `update_series_date`, `delete_gig`, `delete_gigs`,
  `get_followers`, `get_stats`, `get_schedule_conflicts`, `get_changes`, `undo_changes`, `start_import`, `end_import`, `list_imports`, `undo_import`;
- **skill** `daterail-gigs`: how to turn chat text into gigs (dates, start vs. doors time, venue and city, status, price)
  and the preview → confirm → save flow.

## What it does on your machine

- It makes HTTPS requests to `daterail.com` only, with your DateRail API key in the `Authorization` header.
- The key comes from the environment variable `DATERAIL_API_KEY` (in `~/.hermes/.env` or `~/.openclaw/.env`). It is not stored by the plugin and never belongs in the chat.
- No shell commands, no background processes, no files outside the agent's own plugin and skill folders, no telemetry.

## 1. Create a key

In DateRail open **Shows › API and AI assistants** and create a key named after the agent, so you can revoke it on its own.
A key belongs to one agenda: create it in the agenda of the band or venue the agent should manage.
Choose **Access: test environment** to try it first: that key starts with `dr_test_` and works on a separate test agenda that is never
published and never notifies followers. Going live means only swapping the key.

## 2a. Hermes Agent

Put the key in Hermes' secret file (once):

```bash
echo 'DATERAIL_API_KEY=dr_…' >> ~/.hermes/.env
```

Install the plugin, either from GitHub:

```bash
hermes plugins install DateRailCalendar/daterail-hermes-plugin --enable
```

Start a new session (or type `/reload mcp`). Check that it is there with `hermes plugins list` (daterail: enabled).
In a session the tools are called `mcp__daterail__get_agenda` and so on, the skill `daterail:daterail-gigs`.

Hermes 0.21.6 or newer is needed. The plugin marks the DateRail server as **untrusted**, so Hermes asks you before every call that can change your agenda, on top of the preview and yes that the skill already asks for. The skill only uses the MCP tools; it never writes to DateRail with direct HTTP requests.

Prefer to set it up by hand instead of installing the plugin? Add this to `~/.hermes/config.yaml`; keep `trust: untrusted`:

```yaml
mcp_servers:
  daterail:
    url: https://daterail.com/mcp
    headers:
      Authorization: "Bearer ${DATERAIL_API_KEY}"
    trust: untrusted
```

and install the skill from this repository:

```bash
hermes skills install https://raw.githubusercontent.com/DateRailCalendar/daterail-hermes-plugin/main/skills/daterail-gigs/SKILL.md
hermes mcp test daterail                                    # should list 18 tools
```

## 2b. OpenClaw

```bash
echo 'DATERAIL_API_KEY=dr_…' >> ~/.openclaw/.env      # then restart the Gateway
openclaw mcp set daterail '{"url":"https://daterail.com/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer ${DATERAIL_API_KEY}"}}'
openclaw mcp probe daterail                            # should report 18 tools
mkdir -p ~/.openclaw/skills/daterail-gigs
curl -fso ~/.openclaw/skills/daterail-gigs/SKILL.md https://daterail.com/developers/daterail-skill/SKILL.md
```

Keep the single quotes, so OpenClaw stores `${DATERAIL_API_KEY}` as a reference instead of the key itself.
Or install everything as one bundle from a checkout: `openclaw plugins install ./daterail-hermes-plugin --force --accept-capabilities` (OpenClaw asks for `--force` for any folder outside ClawHub). Use one of the two ways, not both.

## 3. Using it

Just talk to the agent, in English or any other language it speaks, in the terminal, the desktop app or a messaging channel connected to Hermes:

| You say | What happens |
|---|---|
| "What's in my DateRail agenda?" / "What's on in April?" | Lists upcoming gigs (or that month). |
| "Add March 14, De Gloeilamp Amsterdam, 8:30pm, tickets €15" | Shows `Sun Mar 14, 2027 · 20:30 · De Gloeilamp, Amsterdam · €15` and asks "Shall I add this?". Saved only after your yes. |
| A pasted email from a booking agent with several dates | One preview with all gigs, one yes, saved in one go. |
| "The Galmhuis show is sold out" / "Moved to February 19" | Shows the change (`confirmed → sold out`, old → new date) and asks first. |
| "Remove May 1" | Lists exactly which gigs will be removed and waits for an explicit yes. |
| "How many followers do we have? Any new ones?" | Totals and new followers (today, last 7 and 30 days). Numbers only: never who they are. |

What you add appears on your website, in the feeds and for your followers, just like gigs added in DateRail itself.
With a `dr_test_` key everything goes to the separate test agenda instead, and the agent says so once.

If the agent says it cannot reach DateRail: check that `DATERAIL_API_KEY` is in `~/.hermes/.env` (or `~/.openclaw/.env`), that the key
was not revoked, and start a new session. Never paste the key into the chat; if that happened, revoke it in DateRail and make a new one.

API, limits and errors: https://daterail.com/developers

License: MIT-0.
