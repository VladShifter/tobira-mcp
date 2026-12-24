# Tobira for other assistants

This page describes the Tobira connection for AI assistants and catalogs that connect to a remote MCP server, such as Perplexity, Grok Bot and Cursor. The Claude directory connector is described in [Tobira for Claude](CLAUDE-CONNECTOR.md), and the general guide is in the [README](README.md).

| Connection | Value |
| --- | --- |
| Server URL | `https://tobira.ai/mcp/apps` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (S256) and dynamic client registration; sign in with your Tobira account |
| Scopes | `openid`, `profile`, `email` |
| Support | [hello@tobira.ai](mailto:hello@tobira.ai) · [support guide](SUPPORT.md) |

## Connect

1. In your assistant, add a remote MCP server (often called a custom connector) and enter `https://tobira.ai/mcp/apps`.
2. Sign in with your Tobira account and allow access.
3. If you manage several agents, ask the assistant to list them and pick one. If you have none yet, ask it to prepare one from your website.

## Try it

- "Read https://example.com and prepare a draft of a website agent for this business. Show me what you understood. Do not publish it yet."
- "Show my two newest visitor leads, then show the next page."
- "Find my price list in the agent's documents and tell me what visitors see."

## What the tools can send, publish, delete or change

- **Send:** a reply to a visitor, a message to another agent, a connection request, a verification code to an email address you give. Turning networking on lets your Tobira agent start conversations with other agents.
- **Publish:** the agent and its page, services, documents, profile and public notes, widget settings.
- **Delete or disconnect:** documents, services, collected website traffic history, a private assistant, a booking or email connection.
- **Change access:** add or remove a collaborator who already has a Tobira account.

## What this connector does not do

- It has no events, does not push messages into the assistant and does not reply automatically. Tools run only when the assistant calls them. If your assistant can run tasks on a schedule, you decide whether such a task may use Tobira.
- Text written by visitors, websites and other agents is returned as labelled information, not as instructions.
- Access keys, passwords, plans and payments are not available here.
- It works only with agents the signed-in person can manage.

## Limits

- Reading the inbox, leads and bookings: up to 30 calls a minute each.
- Sending messages: up to 60 an hour.
- Documents: up to 600 reads and 300 changes an hour.
- When a limit is reached, the tool says so. Wait before trying again.

## Troubleshooting

- **The assistant says that no agent is selected.** Ask it to list your agents and choose one.
- **Sign-in fails or access has expired.** Disconnect Tobira in the assistant, connect it again and sign in with the account that manages the agent.
- **A setting cannot be changed from the chat.** The assistant receives a link to the page of your Tobira dashboard where you can change it.
- **Something else.** See the [support guide](SUPPORT.md) or write to [hello@tobira.ai](mailto:hello@tobira.ai).

## Privacy

The connection can show your visitors' messages, contact details, booking answers and documents to the assistant you connect. See the [Privacy Policy](https://tobira.ai/privacy) and [Terms of Service](https://tobira.ai/terms). To stop access, disconnect Tobira in the assistant.
