# Connecting Neuron to an assistant

The Neuron MCP server: `https://app.neuron.expert/api/v1/mcp` — Streamable HTTP, POST only, OAuth 2.1. There is no API
key to paste: the business owner signs in to Neuron and approves the connection on Neuron's consent screen.

## Claude (claude.ai and Claude Desktop)
1. Settings → Connectors. Either find "Neuron Expert" in the connectors directory
   (https://claude.ai/directory/connectors/neuron-expert), or click Add custom connector.
2. For a custom connector — Name: Neuron. Remote MCP server URL: `https://app.neuron.expert/api/v1/mcp`. Click Add,
   then Connect.
3. Sign in to Neuron with the business owner's account.
4. Tick the permissions to grant (or Select all), then click Allow access.

## Claude Code
1. `claude mcp add --transport http neuron https://app.neuron.expert/api/v1/mcp`
2. In Claude Code run `/mcp`, choose `neuron` and authenticate; sign in to Neuron, tick the permissions, Allow access.

## ChatGPT (developer mode)
1. Turn on Developer mode for the ChatGPT account or workspace.
2. Settings → Apps → Create. MCP server URL: `https://app.neuron.expert/api/v1/mcp`. Authentication: OAuth.
3. Sign in to Neuron, tick the permissions, then click Allow access.

## Any other MCP client
A client that supports remote Streamable HTTP servers with OAuth discovers everything from the server:
- Protected resource metadata: `https://app.neuron.expert/.well-known/oauth-protected-resource/api/v1/mcp`
- Authorization server metadata: `https://app.neuron.expert/.well-known/oauth-authorization-server`
- Dynamic client registration and client ID metadata documents are supported; PKCE uses `S256`.

## Using this skill without Agent Skills
In an assistant that has no Agent Skills, paste the body of `SKILL.md` (and, if there is room, `reference/tools.md`)
into its custom instructions, and connect the MCP server as above.

## Permissions (what the owner ticks on the consent screen)

| Permission (scope) | Consent screen label | Tool |
|---|---|---|
| `read:calls` | Call history and callers | `neuron_calls` |
| `read:leads` | Customer leads | `neuron_leads` |
| `read:jobs` | Job history | `neuron_jobs` |
| `read:usage` | Plan usage | `neuron_usage` |
| `read:business` | Business profile | `neuron_business` |
| `read:services` | Service catalog | `neuron_services` |
| `read:website` | SEO page inventory | `neuron_site_pages` |
| `read:inbox` | Email senders, subjects and summaries | `neuron_inbox` |
| `read:bookings` | Appointment schedule and customer names | `neuron_bookings` |
| `read:contacts` | Searchable customer contacts and contact details | `neuron_contacts` |
| `read:contacts_pii` | Full customer phone numbers and email addresses (masked without this) | — (unmasks the others) |

A tool whose permission was not granted does not appear in the assistant's tool list. To add one, the owner
reconnects the connector and ticks that permission on the consent screen.

## Revoking
In Neuron (https://app.neuron.expert/admin/integrations#ai): Settings → Integrations → AI assistants → Connected
assistants → Revoke.

## Making changes
The connector cannot change anything. Bookings, jobs, leads, customers, services, the website and the plan are
changed in the Neuron app: https://app.neuron.expert.
