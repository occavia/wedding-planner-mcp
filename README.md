<p align="center">
  <img src="assets/logo.png" width="96" alt="Occavia logo">
</p>

<h1 align="center">Occavia Wedding Planner — MCP server</h1>

<p align="center">
  Free wedding planning tools for AI assistants: an editable seating plan, budget split, checklist, invitation dates, countdown and QR codes.<br>
  No account, no API key.
</p>

<p align="center">
  <a href="https://www.occavia.com/wedding-planner/claude">Website</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.occavia/wedding-planner">MCP Registry</a> ·
  <a href="https://glama.ai/mcp/connectors/com.occavia/wedding-planner">Glama</a> ·
  <a href="https://mcptry.com/servers/com.occavia/wedding-planner">mcptry</a>
</p>

> This repository holds documentation only. The server is hosted by Occavia and its source code is not public.

## Endpoint

| | |
|---|---|
| URL | `https://www.occavia.com/api/mcp` |
| Transport | Streamable HTTP (stateless, JSON responses) |
| Auth | None |
| Registry name | `com.occavia/wedding-planner` |
| Tools | 6, all read-only |
| Language | Tool labels in English; the assistant replies in the user's language. |

## Connect

**Claude (claude.ai, Desktop, mobile)** — open the [Occavia Wedding Planner connector](https://claude.ai/directory/connectors/occavia-wedding-planner) in the Claude directory and press *Connect*.

**Claude Code**

```bash
claude mcp add --transport http occavia-wedding-planner https://www.occavia.com/api/mcp
```

**Cursor / Windsurf / VS Code / any client that takes a JSON config**

```json
{
  "mcpServers": {
    "occavia-wedding-planner": {
      "url": "https://www.occavia.com/api/mcp"
    }
  }
}
```

(VS Code uses `"servers"` instead of `"mcpServers"` and needs `"type": "http"`.)

## Tools

| Tool | What it does | Required input |
|---|---|---|
| `create_wedding_seating_plan` | Seats guests at tables, keeps couples and families together, keeps chosen guests apart, and opens an interactive floor plan (drag guests, add or resize tables, tilted room view) in clients that show MCP Apps widgets. | `guests` |
| `calculate_wedding_budget` | Splits a wedding or birthday budget by category (venue, catering, photography…), with cost per guest. Planning estimate, not a quote. | `total_budget` |
| `create_wedding_checklist` | 40 tasks in 8 stages from 12+ months out to the wedding day; with a date it marks the current stage. | — |
| `plan_wedding_invitation_timeline` | Calendar dates for save-the-dates, invitations, RSVP deadline and final details. | `wedding_date` |
| `get_wedding_countdown` | Days, weeks and months left until the wedding. | `wedding_date` |
| `create_wedding_qr_code` | A scannable QR code for an invitation, RSVP page, photo link, playlist or map. | `content` |

Full input schemas: [docs/tools.md](docs/tools.md).

<p align="center">
  <img src="assets/screenshots/1-seating-floor-plan.png" width="720" alt="Interactive seating floor plan"><br>
  <em>The seating plan widget (floor plan). Also: <a href="assets/screenshots/2-seating-room-view.png">room view</a>, <a href="assets/screenshots/3-budget.png">budget</a>, <a href="assets/screenshots/4-checklist.png">checklist</a>, <a href="assets/screenshots/5-invitation-dates.png">invitation dates</a>.</em>
</p>

## Examples

Ask your assistant in plain words. For example:

- "Seat these 48 guests at round tables of 8. Keep Anna and Luca together, and keep Mark away from Julia."
- "We have $25,000 for 90 guests. How should we split the wedding budget?"
- "Our wedding is on 12 September 2027. When should we send save-the-dates and invitations?"
- "Give me a wedding checklist. We already booked the venue and the photographer."
- "How many days until 20 June 2027?"
- "Make a QR code for our RSVP page https://example.com/rsvp to print on the invitations."

More: [docs/examples.md](docs/examples.md). Client setup in detail: [docs/clients.md](docs/clients.md).

## Privacy

- No account, no sign-in, no API key.
- The server only receives the details needed for the answer you asked for, such as guest names and table wishes, a budget or a wedding date. It uses them to work out that answer and sends it back. It does not store them, does not write them to its logs and does not use them for analytics, advertising or marketing email.
- The plan you edit stays in your conversation, which your AI provider keeps under its own privacy policy.
- Full policy: https://www.occavia.com/privacy

## Support

hello@occavia.com · [Help page](https://www.occavia.com/wedding-planner/claude)

## License

The documentation text in this repository is licensed under [CC BY 4.0](LICENSE).
The Occavia name, logo and screenshots are not covered by that license; all rights reserved.
The MCP server itself is a hosted service; its source code is not part of this repository.

## About Occavia

[Occavia](https://www.occavia.com) makes digital wedding invitations and free wedding planning tools.
