# DateRail for Hermes Agent and OpenClaw

Keep your [DateRail](https://daterail.com) gig agenda up to date from a chat. Say
"zet 14 maart Paradiso Amsterdam 20:30 erbij, kaartjes €15" or "make Vera sold out",
and the agent turns it into a proper gig, shows it to you first and only saves it after you say yes.
It can also list what is coming up, change gigs and remove them (always after an explicit yes).

This is an [Agent Plugins v1](https://agent-plugins.org) package with two parts:

- **MCP server** `daterail` at `https://daterail.com/mcp` (Streamable HTTP), tools
  `get_agenda`, `list_gigs`, `preview_gigs`, `add_gigs`, `update_gig`, `delete_gig`, `delete_gigs`;
- **skill** `daterail-gigs`: how to turn chat text into gigs (dates, start vs. doors time, venue and city, status, price)
  and the preview → confirm → save flow.

## What it does on your machine

- It makes HTTPS requests to `daterail.com` only, with your DateRail API key in the `Authorization` header.
- The key comes from the environment variable `DATERAIL_API_KEY` (in `~/.hermes/.env` or `~/.openclaw/.env`). It is not stored by the plugin and never belongs in the chat.
- No shell commands, no background processes, no files outside the agent's own plugin and skill folders, no telemetry.

## 1. Create a key

In DateRail open **Optredens › API en AI-assistenten** and create a key named after the agent, so you can revoke it on its own.
Choose **Mag: testomgeving** to try it first: that key starts with `dr_test_` and works on a separate test agenda that is never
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

(While this repository is private, this only works for accounts with access to it; use the daterail.com route below.)

or, without GitHub, straight from daterail.com:

```bash
mkdir -p ~/.hermes/plugins/daterail/skills/daterail-gigs
cd ~/.hermes/plugins/daterail
curl -fsSO https://daterail.com/developers/daterail-plugin/plugin.json
curl -fsSO https://daterail.com/developers/daterail-plugin/mcp.json
curl -fso skills/daterail-gigs/SKILL.md https://daterail.com/developers/daterail-skill/SKILL.md
hermes plugins enable daterail
```

Start a new session (or type `/reload mcp`). Check that it is there with `hermes plugins list` (daterail: enabled).
In a session the tools are called `mcp__daterail__get_agenda` and so on, the skill `daterail:daterail-gigs`.

Prefer not to install a plugin? The same in two commands:

```bash
hermes mcp add daterail --url https://daterail.com/mcp     # answer yes to "needs authentication" and paste the key at that prompt
hermes skills install https://daterail.com/developers/daterail-skill/SKILL.md
hermes mcp test daterail                                    # should list 7 tools
```

## 2b. OpenClaw

```bash
echo 'DATERAIL_API_KEY=dr_…' >> ~/.openclaw/.env      # then restart the Gateway
openclaw mcp set daterail '{"url":"https://daterail.com/mcp","transport":"streamable-http","headers":{"Authorization":"Bearer ${DATERAIL_API_KEY}"}}'
openclaw mcp probe daterail                            # should report 7 tools
mkdir -p ~/.openclaw/skills/daterail-gigs
curl -fso ~/.openclaw/skills/daterail-gigs/SKILL.md https://daterail.com/developers/daterail-skill/SKILL.md
```

Keep the single quotes, so OpenClaw stores `${DATERAIL_API_KEY}` as a reference instead of the key itself.
Or install everything as one bundle from a checkout: `openclaw plugins install ./daterail-hermes-plugin --force --accept-capabilities` (OpenClaw asks for `--force` for any folder outside ClawHub). Use one of the two ways, not both.

## 3. Using it

Just talk to the agent, in Dutch or English, in the terminal, the desktop app or a messaging channel connected to Hermes:

| You say | What happens |
|---|---|
| "Wat staat er in mijn DateRail-agenda?" / "What's on in April?" | Lists upcoming gigs (or that month). |
| "Zet 14 maart Paradiso Amsterdam 20:30 erbij, kaartjes €15" | Shows `zo 14 mrt 2027 · 20:30 · Paradiso, Amsterdam · €15` and asks "Zal ik deze toevoegen?". Saved only after your yes. |
| A pasted mail from a booking agent with several dates | One preview with all gigs, one yes, saved in one go. |
| "Maak Vera uitverkocht" / "Verplaatst naar 19 februari" | Shows the change (`optie → bevestigd`, old → new date) and asks first. |
| "Haal 1 mei weg" | Lists exactly which gigs will be removed and waits for an explicit yes. |

What you add appears on your website, in the feeds and for your followers, just like gigs added in DateRail itself.
With a `dr_test_` key everything goes to the separate test agenda instead, and the agent says so once.

If the agent says it cannot reach DateRail: check that `DATERAIL_API_KEY` is in `~/.hermes/.env` (or `~/.openclaw/.env`), that the key
was not revoked, and start a new session. Never paste the key into the chat; if that happened, revoke it in DateRail and make a new one.

API, limits and errors: https://daterail.com/developers

License: MIT-0.
