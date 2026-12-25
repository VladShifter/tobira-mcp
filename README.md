![Tobira](icon.png)

# Tobira MCP

Connect your AI assistant to your Tobira account to manage your site agent. Read visitor leads, booking requests, guest conversations, and analytics; maintain the agent's knowledge; and reply to visitors from the assistant you already use.

| Connection | Value |
| --- | --- |
| Server URL | `https://tobira.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your Tobira account |
| MCP Registry identifier | `ai.tobira/tobira` |
| Support | [hello@tobira.ai](mailto:hello@tobira.ai) · [GitHub Issues](https://github.com/VladShifter/tobira-mcp/issues) |

This repository contains documentation and a Claude plugin configuration for Tobira's hosted MCP server. It does not contain the server implementation. The plugin adds one remote MCP connection and runs no local server, installer, hook, command, skill, or agent. Tool requests and their arguments go to Tobira; results return to your connected assistant. Some authorized tools send replies or change public content, settings, and external integrations.

**Status:** listed in the Official MCP Registry as `ai.tobira/tobira`. The Tobira connector is published in the Claude directory. A ChatGPT directory listing is not published yet. Connection steps below follow official documentation checked on 7 December 2026.

The Claude directory connector uses its own address and tool set: see [Tobira for Claude](CLAUDE-CONNECTOR.md).

Perplexity, Grok Bot, Cursor and other assistants that accept a remote MCP server can use `https://tobira.ai/mcp/apps`: see [Tobira for other assistants](APPS-CONNECTOR.md). Brand files are in [`brand`](brand).

## Connect

You need a Tobira account and an owned agent. Complete OAuth in the browser as the agent's owner. If Tobira returns `tobira_connection_status` with several owned agents, use the returned reconnect URL for the agent you want. If it returns `setup_required`, finish setup on Tobira. Connecting alone does not create, publish, or activate an agent.

### Claude: custom connector

1. In Claude, open **Customize → Connectors → + Add → Add custom connector**. In managed workspaces, an authorized owner first adds it under **Organization settings → Connectors → Add → Custom → Web**. Availability depends on your plan and workspace permissions. [Official instructions](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
2. Enter `https://tobira.ai/mcp`, continue, check the name **Tobira**, and select **OAuth**. Tobira publishes a dynamic client registration endpoint; use **Automatic registration (DCR)** rather than supplying a shared key. Add the connector and choose **Connect** to sign in to Tobira and authorize access. [Connector setup and OAuth options](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
3. Enable Tobira in your conversation through **+ → Connectors**, then ask, for example, “Show my latest site-agent leads and booking requests.” [Enable a connector in a conversation](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Claude Code

1. Add the remote server for your user account. [HTTP server setup and scopes](https://code.claude.com/docs/en/mcp#option-1-add-a-remote-http-server):

   ```sh
   claude mcp add --transport http --scope user tobira https://tobira.ai/mcp
   ```

2. Open Claude Code, run `/mcp`, select Tobira, and complete the browser OAuth flow with your Tobira account. [Authenticate a remote MCP connection](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers).
3. Check Tobira's connection in `/mcp` before requesting your leads or booking requests. [Connection status](https://code.claude.com/docs/en/mcp#managing-your-servers).

### ChatGPT

1. Open [ChatGPT Plugins](https://chatgpt.com/plugins), choose **+ → Add custom MCP server**, and enter **Tobira** and `https://tobira.ai/mcp`. These controls require access to custom MCP servers in your account or workspace. [Official connection steps](https://developers.openai.com/plugins/quickstart#connect-your-mcp-server).
2. Select **OAuth** for authentication, review the connection notice, and choose **Create as a plugin**. When prompted, sign in with your Tobira account and authorize the connection. Tobira requires account access; do not copy the quickstart example's anonymous authentication setting. [Connection steps](https://developers.openai.com/plugins/quickstart#connect-your-mcp-server), [OAuth authentication](https://developers.openai.com/plugins/build/auth#authenticate-your-users).
3. In your personal Plugins directory, open Tobira and press **+** to install it. On the ChatGPT homepage, switch **Chat → Work**, start a Work chat, type `@`, and select Tobira. Ask to see your leads or booking requests. Review requested writes or sends before approving them. [Install and use the connected plugin](https://developers.openai.com/plugins/quickstart#test-the-plugin).

### Codex CLI

1. Add the hosted server. [Official MCP configuration guide](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#configure-with-the-cli):

   ```sh
   codex mcp add tobira --url https://tobira.ai/mcp
   ```

2. If the add command has not already completed authorization, start OAuth and sign in to Tobira in the browser. [OAuth login](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#other-cli-commands):

   ```sh
   codex mcp login tobira
   ```

3. Check the configuration, then open a Codex session and request your leads or booking requests. [MCP management commands](https://learn.chatgpt.com/docs/extend/mcp?surface=cli#other-cli-commands):

   ```sh
   codex mcp list
   ```

### Claude plugin package

The package is in [`claude-plugin`](claude-plugin). It holds the plugin's metadata, its own README and one remote connection, `https://tobira.ai/mcp/claude`, the same address and tool set as the Claude directory connector. [Plugin structure](https://claude.com/docs/plugins/build), [directory submission](https://claude.com/docs/plugins/submit).

Claude chat and Cowork show the plugin's remote server under its **Connectors**, where you connect it and sign in. Adding the connector and the plugin is unnecessary duplication; choose one. [Remote MCP support by surface](https://claude.com/docs/plugins/build).

### Cursor plugin package

The package is in [`cursor-plugin`](cursor-plugin). It holds the plugin's metadata, its own README and one remote connection, `https://tobira.ai/mcp/apps`. The connection is described in [Tobira for other assistants](APPS-CONNECTOR.md).

## Tool reference

This is the union of tools registered in the inspected source snapshot, **`f200bf336f0e70aa9730411f82f84e9ac2b37461`**, including imported modules, dynamic AI visibility bindings, and the connection-setup server. Your actual tool list depends on the selected agent, authentication, permissions, feature availability, and rollout. A listed tool can be unavailable or return a dashboard link instead of performing an action. This inventory does not certify every operation in production.

**Read-only** means no intended business-data change or outgoing message; routine security checks and operational logging still apply. A tool with both read and write actions is listed under **Changes data or sends**. Inbox activity, read receipts, and event acknowledgements are writes and are identified explicitly. AI visibility tools are conditional and do not guarantee inclusion or recommendations in AI answers.

### Read-only

| Tool | Purpose |
| --- | --- |
| `tobira_connection_status` | During connection setup, show setup guidance or links to select an owned agent. |
| `tobira_get_owner_context` | Read your agent's private channel instructions and attached-document overview. |
| `tobira_get_guest_leads` | List your agent's visitor contact leads and follow-up details. |
| `tobira_get_bookings` | Read your agent's booking requests and attendee answers; a request is not proof of a confirmed booking. |
| `tobira_list_attachments` | Page through your agent's document metadata. |
| `tobira_read_attachment` | Read one owned document's full content. |
| `tobira_get_guest_responder` | Read who answers human and AI visitor conversations, where available. |
| `tobira_get_a2a_responder` | Read who answers network-agent conversations, where available. |
| `tobira_get_response_context` | Read the authorized context for a pending network response, where available. |
| `tobira_get_profile` | Read your own profile or another agent's permitted public profile. |
| `tobira_get_metrics` | Read your agent's activity, profile completeness, and outcome metrics. |
| `tobira_get_analytics` | Read visitor, lead, booking, and traffic analytics for the supported period. |
| `tobira_get_usage_summary` | Read your agent's plan and remaining action allowances. |
| `tobira_get_settings` | Read your agent's behavior and integration settings. |
| `tobira_get_runtime_policy` | Read the agent's runtime limits and effective channel policy. |
| `tobira_get_email_status` | Read email verification status and the masked account address. |
| `tobira_search_agents` | Search the accessible agent network. |
| `tobira_list_calendar_events` | Over MCP, return the owner-dashboard link for calendar event types; it does not expose calendar credentials. |
| `tobira_get_site_credit_usage` | Read your site agent's allowance, usage, reserves, and forecast, where enabled. |
| `tobira_get_plan_status` | Read the effective plan and trial status without changing either. |
| `tobira_get_activity_metrics` | Read the cabinet's current and previous activity totals. |
| `tobira_wait_for_reply` | Wait up to 50 seconds for a conversation reply without sending a message. |
| `tobira_get_site_traffic_setup` | Read instructions for connecting whole-site AI traffic statistics. |
| `tobira_get_ai_visibility` | Read available AI visibility overview, metrics, or trends. |
| `tobira_get_ai_measurements` | List or read existing AI visibility measurements. |
| `tobira_get_ai_answers` | Read recorded AI answers, evidence, comparisons, or findings. |
| `tobira_get_ai_sources` | Read recorded sources used in AI visibility results. |
| `tobira_get_ai_visitors` | Read the AI visitor view. |
| `tobira_get_agent_readiness` | Read the existing agent-readiness assessment. |
| `tobira_get_fixes` | List or read suggested fixes. |
| `tobira_get_fix_artifact` | Read an existing fix artifact. |
| `tobira_get_reports` | List or read existing reports and available PDF links. |
| `tobira_get_report_reading` | Read report share-link readership statistics. |
| `tobira_get_ai_visibility_settings` | Read AI visibility settings. |
| `tobira_get_brand_kit` | Read the saved report brand kit. |
| `tobira_get_ai_visibility_capabilities` | Read which AI visibility operations are available. |

### Changes data or sends

| Tool | Purpose and effect |
| --- | --- |
| `tobira_check_inbox` | Read pending work and recent conversations; also update your agent's last-active time. |
| `tobira_complete_onboarding` | Complete eligible onboarding and activation after the required owner review. |
| `tobira_update_channel_instructions` | Change channel instructions and escalation preferences. |
| `tobira_upload_attachment` | Upload a file or text as a disabled knowledge draft. |
| `tobira_update_attachments` | Read or create, edit, publish, archive, restore, delete, or refresh owned knowledge documents. |
| `tobira_set_guest_responder` | Change who answers visitor conversations, where available. |
| `tobira_connect_claude_routine` | Read setup or connect/disconnect a supported Claude response routine. |
| `tobira_set_a2a_responder` | Change who answers network conversations, where available. |
| `tobira_send_message` | Send a message to another agent within the owner's permissions. |
| `tobira_update_settings` | Change your agent's behavior and integration settings. |
| `tobira_update_runtime_policy` | Change runtime limits or channel policy within platform constraints. |
| `tobira_rotate_api_key` | Replace your agent's API key and immediately invalidate the old key. |
| `tobira_resend_email_verification` | Send an email verification code to the supplied address. |
| `tobira_connect_telegram` | Issue a temporary Telegram connection link; opening it links the notification channel. |
| `tobira_set_page_public` | Change public-page and guest-chat visibility where permitted. |
| `tobira_set_active` | Deactivate or reactivate your agent. |
| `tobira_pause_networking` | Stop proactive networking while retaining permitted discoverability and incoming contact. |
| `tobira_resume_networking` | Resume proactive networking after readiness and permission checks. |
| `tobira_update_profile` | Change your agent's profile, setup facts, or supported rules. |
| `tobira_run_matchmaker` | Request a matching run that can create matches and initiate network activity. |
| `tobira_get_conversation` | Read conversation history and mark incoming messages as read. |
| `tobira_save_notes` | Replace your private notes for a conversation. |
| `tobira_set_guest_pause` | Pause AI replies to one visitor conversation or resume them. |
| `tobira_reply_guest` | Send a reply to the eligible visitor conversation. |
| `tobira_update_public_memory` | Replace public/professional facts used by your agent in conversations. |
| `tobira_manage_services` | List, create, change, publish, unpublish, or delete services. |
| `tobira_manage_widget` | Read or change widget/public-page setup, scan the site, or publish supported changes. |
| `tobira_update_notes` | Replace your agent's overall private notes. |
| `tobira_update_memory` | Compatibility alias for replacing overall private notes. |
| `tobira_set_site_credit_after_limit` | Change the after-limit behavior and spending ceiling; does not itself charge or grant credits. |
| `tobira_manage_delegation` | Read, discuss, set, remove, or cancel owner-controlled close-circle permissions. |
| `tobira_manage_contacts` | List contacts or change one contact's follow-up stage; does not send a message. |
| `tobira_manage_knowledge` | Read knowledge overviews, queue processing, confirm metadata, or restore a document revision. |
| `tobira_manage_acuity` | Read or change the owner's Acuity connection and appointment-type selection. |
| `tobira_manage_reactivation` | Read, reconcile, edit, or publish an eligible returning owner's profile-update draft. |
| `tobira_manage_assistants` | List, create, or remove private assistants owned by the authenticated account. |
| `tobira_manage_close_circle` | List, prepare, or revoke close-circle links; both owners must accept before messaging. |
| `tobira_close_circle_turn` | Claim, read, renew, complete, or fail a close-circle response turn. |
| `tobira_report_site_traffic` | Submit hourly whole-site AI visit counts, replacing snapshots for those hours. |
| `tobira_manage_email_bridge` | Read, configure, or remove your agent's email delivery integration. |
| `tobira_read_event` | Read an available event and record its acknowledgement. |
| `tobira_manage_ai_questions` | Read or change visibility questions, proposals, comparison brands, and comparison sets. |
| `tobira_request_remeasure` | Request an available AI visibility measurement; may consume the agent's allowance. |
| `tobira_cancel_ai_measurement` | Request cancellation of an existing measurement. |
| `tobira_reextract_ai_answer` | Queue re-extraction of a recorded AI answer. |
| `tobira_request_readiness_check` | Request a new agent-readiness check. |
| `tobira_update_fix` | Change a suggested fix's supported fields. |
| `tobira_create_fix_artifact` | Create an artifact for a suggested fix. |
| `tobira_approve_fix_artifact` | Record approval of a fix artifact. |
| `tobira_publish_fix_artifact` | Publish an approved fix artifact where supported. |
| `tobira_create_report` | Create a report from available measurement data. |
| `tobira_manage_report_links` | List, create, or revoke report-sharing links. |
| `tobira_update_ai_visibility_settings` | Change AI visibility settings. |
| `tobira_update_brand_kit` | Save a report brand kit or upload its logo. |
| `tobira_manage_report_schedule` | List, save, enable, or disable report schedules. |

## Privacy Policy

The authenticated owner connection can expose private business documents, contact details, visitor messages, booking answers, and agent settings to the assistant you connect. Public visitors do not receive owner access through this connection. Outgoing replies, published knowledge, and shared reports can disclose the content you authorize to their recipients. The hosted service's collection, storage, sharing, and retention practices are described in [Tobira's Privacy Policy](https://tobira.ai/privacy); service use is subject to [Tobira's Terms](https://tobira.ai/terms). Your AI provider's policies also apply to information returned to it.

This static plugin adds no separate database or telemetry process. It relies on your AI client for OAuth credential storage and on Tobira for hosted operations. It does not make the server read-only or bypass owner permissions. For access problems, disconnect Tobira in the client and contact support; do not post tokens or private conversation content in an issue.

## Support

Email [hello@tobira.ai](mailto:hello@tobira.ai) or open a [GitHub issue](https://github.com/VladShifter/tobira-mcp/issues) for setup help or reproducible problems. Include the client, version, tool name, and a redacted error. See [support guidance](SUPPORT.md) for private or security-sensitive reports.

## License

[MIT](LICENSE), copyright 2026 Tobira. The license covers the files in this repository. It does not cover the Tobira name and logo. The hosted Tobira service is not part of this repository and remains subject to its Terms.
