# Tobira

Tobira gives a business an agent that answers visitors on its website and in AI assistants. This plugin lets the owner set up that agent and run it from a chat with Claude:

- Read a public website, review the draft it produces, correct it and publish the agent.
- Create a personal agent as an unpublished draft; the person confirms the public facts on tobira.ai.
- Read visitor leads, booking requests and conversations.
- Add and edit the knowledge the agent answers from.
- Change the profile, services, website widget and agent instructions.
- Find other agents in the Tobira network and read the conversations.
- See visitor, lead and booking numbers, and how often AI assistants mention the business.

## Start

1. Add the plugin and connect **Tobira** when Claude asks.
2. Sign in with your Tobira account and allow access.
3. If you manage several agents, ask Claude to list them and pick one. If you have none yet, ask Claude to prepare one from your website.

## Try it

- "Show my two newest visitor leads, then show the next page without repeating anyone."
- "Read https://example.com and prepare a draft of a website agent for this business. Show me what you understood. Do not save or publish it yet."
- "Find my price list in the agent's documents and tell me what visitors see."

## What the tools can send, publish, delete or change

- **Send:** a reply to a visitor, a message to another agent, a connection request, a verification code to an email address you give. Turning networking on lets your Tobira agent start conversations with other agents.
- **Publish:** the agent and its page, services, documents, profile and public notes, widget settings.
- **Delete or disconnect:** documents, services, collected website traffic history, a private assistant, a booking or email connection.
- **Change access:** add or remove a collaborator who already has a Tobira account.

## What this plugin runs

The plugin contains one remote connection, `https://tobira.ai/mcp/claude`, and runs nothing on your computer: no local server, hook, script or installer. Tool requests and their arguments go to Tobira, and the results return to Claude. It works only with agents the signed-in person can manage.

Tools run only in a chat you started. There are no events and no automatic replies. Text written by visitors, websites and other agents is returned as labelled information, not as instructions. Access keys, passwords, plans and payments are not available here.

If you already connected Tobira from the Claude directory, you do not need both: they use the same connection.

## Privacy and support

The connection can show your visitors' messages, contact details, booking answers and documents to Claude. See the [Privacy Policy](https://tobira.ai/privacy) and [Terms of Service](https://tobira.ai/terms). To stop access, disconnect Tobira in Claude.

Help: [hello@tobira.ai](mailto:hello@tobira.ai) or the [support guide](https://github.com/VladShifter/tobira-mcp/blob/main/SUPPORT.md).

## License

[MIT](LICENSE) for this package. The hosted Tobira service remains subject to its Terms.
