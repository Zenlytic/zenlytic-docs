---
description: What's new in Zenlytic — product updates, new features, and notable changes.
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
tags:
  - new-features
  - improvements
  - fixes
---

# Product updates

{% updates format="full" %}
{% update date="2026-12-13" tags="improvements,fixes" %}
## Viewers can change filters in Artifacts that run as their owner

Viewers can now change filter values in shared Artifacts that run as their owner, admins see what changed before refreshing an MCP connection's tools, and query timeouts say what to try next.

### Improvements

* **Changing filters in Artifacts that run as their owner** — Viewers of a shared Artifact whose creator turned on **Run as me** can now change its filter, date range, and threshold values. Any other change to the Artifact's queries is still refused. See [Running a shared artifact as its owner](https://docs.zenlytic.com/zenlytic-ui/artifacts#running-a-shared-artifact-as-its-owner).
* **Reviewing MCP tool changes before a refresh** — When an admin clicks **Refresh Tools** on an MCP connection, each tool is marked New, Changed, or Removed before anything is saved. New tools start turned off until the admin selects them.
* **Clearer query timeout message** — When a query runs too long and is stopped, the message now says so and suggests a shorter date range, fewer columns, or more filters, instead of asking you to check your database.

### Bug fixes

* **Removed members stay removed after a first SAML sign-in** — When someone with an existing account signs in through SAML for the first time, they now accept their pending invitations but aren't added to the organization's other workspaces, so a person an admin removed from a workspace isn't added back.
{% endupdate %}
{% update date="2026-12-06" tags="new-features,improvements,fixes" %}
## Snowflake sign-in with Okta and shared Artifacts that run as their owner

Snowflake connections can use each person's Okta sign-in and shared live Artifacts can run with their creator's access, alongside fixes for Snowflake queries, stalled chats, and Artifacts.

### New features

* **Snowflake sign-in with Okta** — Snowflake connections set to SSO can now use Okta as well as Microsoft Entra, so each person's queries run as their own Snowflake user and role. People link their Okta sign-in once and are asked to link again if the connection's sign-in settings or role change.
* **Shared Artifacts that run as their owner** — When an Organization Admin allows it in Organization Settings, an Artifact's creator can turn on **Run as me** in the Share tab so viewers see the creator's data, with a banner saying so. It's off by default and only applies to Artifacts with Live Queries. See [Running a shared artifact as its owner](https://docs.zenlytic.com/zenlytic-ui/artifacts#running-a-shared-artifact-as-its-owner).

### Improvements

* **Artifact queries use the workspace's query timeout** — Live Queries in newly built Artifacts now wait as long as the workspace's query timeout allows, instead of stopping after two minutes. Artifacts built before this change keep the two-minute limit until they're rebuilt.
* **Email/password sign-in as an organization setting** — Organization Admins choose whether the login page offers email/password sign-in in the organization's SSO settings. Disabling or deleting an SSO provider no longer changes it, and Require SSO still hides it.
* **MCP tools in chat and Proactive Agents** — Description changes, new optional inputs, and changes to tools you haven't selected no longer require an admin to refresh an MCP connection. A refresh is only needed when a selected tool is removed or its required inputs change.

### Bug fixes

* **Snowflake queries for emails with an apostrophe** — Queries no longer fail for people whose email address contains an apostrophe.
* **Stalled chats** — A command in Zoë's analysis environment that stopped responding no longer holds up the chat until it times out without an answer.
* **Empty answers** — When Zoë finishes a response without any answer text, it now retries once, then shows an error you can retry instead of an empty reply.
* **Wide query results on Sonnet 5.5** — Chats on Sonnet 5.5 no longer fail when a query result has very long values.
* **Artifact tiles showing zeros** — Zoë now builds Artifacts that compare numeric query results correctly, so tiles no longer show zeros for data that exists.
* **Refreshing a failed Artifact source** — Refreshing a source whose last run failed keeps the last good result until the new run succeeds.
* **Artifact refreshes stuck in Processing** — Refreshes that never started now show as Failed in Run history instead of Processing indefinitely.
* **Searching for an Artifact folder** — Opening a folder you found by searching now shows all of its contents instead of only items that match the search.
* **Save buttons in Artifacts** — Zoë no longer adds Save buttons to Artifacts that only keep edits in your browser and report success.
* **Default model in the model picker** — When a workspace's saved default model is no longer offered or is disabled, the picker now starts on an available model instead of starting empty.
* **First SAML sign-in for existing accounts** — When several accounts share an email, a first SAML sign-in now links the account the person uses most recently, and adds it to the organization's workspaces and pending invites.
* **Missing Git branch** — A workspace whose production branch no longer exists in its repository now shows a clear error naming the branch, and you can switch to another branch.
* **Adding a view from the Context Manager beside chat** — Fixed a crash when adding a view from the Context Manager opened beside a chat.
{% endupdate %}
{% update date="2026-11-22" tags="improvements,fixes" %}
## Expired sign-ins and interrupted chats now recover

Expired sign-ins renew or sign you out instead of showing network errors, interrupted chats unlock with a Try again option, and scheduled runs start early enough to be ready on time.

### Improvements

* **Earlier scheduled starts** — Scheduled Proactive Agent runs, Artifact refreshes, and Artifact deliveries can now start up to 20 minutes before their set time, so results are ready by then. The scheduling settings show this note.

### Bug fixes

* **Expired sign-ins** — If you leave Zenlytic open past the end of your sign-in, the app now renews your sign-in or signs you out, instead of showing network errors.
* **Interrupted chats** — A chat whose response was interrupted no longer stays locked behind a spinner. After 30 minutes without progress, it stops and offers Try again.
* **Long responses on Claude models** — When a response reaches the model's output limit, Zoë retries once. If it still can't finish, the chat says so and suggests splitting the request into smaller steps, instead of ending without an answer.
* **Default role for new SAML users** — People signing in through SAML for the first time to a workspace with a default role now join with that role instead of being refused access. Workspace settings also check that the default role is valid before saving.
* **Hidden columns in charts** — Columns you hide are now left out of grouped bar and multi-line charts.
* **MotherDuck queries** — Fixed an error ("Can't find the home directory") that made queries on MotherDuck connections fail.
{% endupdate %}
{% update date="2026-11-15" tags="new-features,improvements,fixes" %}
## Linked SSO accounts, model choice, and steadier chats

You can use linked SSO and password identities, choose GPT 6 Luna, and keep working through several chat and Artifact fixes.

### New features

* **Linked SSO and password identities** — Use your organization's SSO provider and a linked password identity without creating duplicate accounts. Password and MFA settings remain available for linked accounts, subject to your organization's SSO requirement.

### Improvements

* **GPT 6 Luna in the model picker** — Choose OpenAI's GPT 6 Luna reasoning model alongside GPT 5.6 Luna.
* **Workspace settings warning** — Organization settings now show which workspaces will be affected before changes to web search and related chat settings propagate.

### Bug fixes

* **Web search in existing chats** — Chats remain usable after an admin disables web search for the workspace; subsequent messages run without web search instead of failing.
* **Native SAML sessions** — Signing in through a native SAML provider now keeps your session across page reloads.
* **Empty Artifact query results** — Live Artifacts treat SQL queries returning no rows as empty data instead of a failed source.
* **Workspace-scoped questions and fields** — Questions and fields stay associated with their workspace when used in chat and dashboards.
* **Group access after workspace moves** — Group-based access is removed when a workspace leaves its organization.
{% endupdate %}
{% update date="2026-11-01" tags="fixes" %}
## Clear feedback when an Artifact cannot be saved

Chat now reports failed Artifact saves instead of leaving them unresolved.

### Bug fixes

* **Artifact save errors** — When saving an Artifact fails, Zoë receives the error instead of reporting a successful save, and the chat drawer shows the failure instead of continuing to load.
{% endupdate %}
{% update date="2026-10-25" tags="fixes" %}
## Slack delivery destinations no longer disappear

Private and previously saved Slack channels now stay visible in delivery forms.

### Bug fixes

* **Slack delivery destinations stay visible** — Private channels and channels you saved earlier no longer vanish from delivery forms when Slack's channel list loads incompletely, and a loading indicator explains longer waits. (Slack)
{% endupdate %}
{% update date="2026-10-18" tags="new-features,improvements,fixes" %}
## YAML attachments in chat and clearer Artifact schedule ownership

Chat now accepts YAML files, and Artifact schedules pause cleanly and can be taken over when their owner loses workspace access.

### New features

* **YAML attachments in chat** — You can now attach `.yml` and `.yaml` files to a chat.

### Improvements

* **Take over paused Artifact schedules** — Artifact schedules now show when they are paused because their owner lost workspace access, and eligible workspace admins can take them over with a confirmed Take over action. Auto-Rebuild save errors are now shown.

### Bug fixes

* **Artifact schedules pause when their owner loses access** — Artifact Auto-Rebuilds and scheduled deliveries now pause when their owner loses workspace access. Queued runs and Run now return a clear ownership error instead of failing repeatedly or silently, and an admin can take ownership when saving.
* **Attribute templates in raw SQL** — Raw SQL that uses derived-table views, and view previews, now apply the current user's attribute templates correctly. Saved dynamic-field SQL keeps its templates for whoever views it.
{% endupdate %}
{% update date="2026-10-11" tags="new-features,fixes" %}
## Claude Sonnet 5.5 in the model picker

Claude Sonnet 5.5 is now available and is the default for new workspaces, alongside fixes for Entra-connected Snowflake connections, MCP connection retries, and artifact dashboards.

### New features

* **Claude Sonnet 5.5** — Sonnet 5.5 is now selectable in the model picker and is the default for new workspaces and workspaces without a pinned model.

### Bug fixes

* **Entra-connected Snowflake connections stay connected** — Zenlytic now saves refreshed Entra tokens, so regularly used Snowflake connections no longer fail when the original token reaches its inactivity limit.
* **Temporary MCP failures retry correctly** — Rate limits, server errors, and connectivity failures on connected MCP servers are now retried when appropriate, and error messages no longer ask admins to reconnect when reconnecting isn't needed.
* **Missing artifact datasets caught before delivery** — Artifact builds now detect missing static CSV datasets, preventing dashboard tiles from loading indefinitely.
* **Sonnet 5.5 artifact operations** — Fixed Sonnet 5.5 failures when generating artifact memory and using AI editing.
{% endupdate %}
{% update date="2026-09-27" tags="improvements,fixes" %}
## Safer Excel formula handling in Zoë

Zoë now preserves existing formulas when analyzing and editing Excel workbooks, alongside multi-source chat filtering for admins and a fix to artifact citation validation.

### Improvements

* **Safer Excel formula handling** — Zoë now sees a workbook's existing formulas during analysis and is instructed to preserve them when making edits.
* **Multi-select source filtering in All Chats** — Admins can filter chat history by multiple conversation sources at once, including API-originated chats, with server-side filtering and persisted selections.

### Bug fixes

* **Stricter artifact source-tag validation** — Artifact builds now fail when a live query is missing a matching source tag, preventing broken citations and source highlighting.
{% endupdate %}
{% update date="2026-09-20" tags="new-features,improvements,fixes" %}
## A single, searchable home for Settings

The redesigned Settings area is now available to everyone, alongside workspace-aware deep links and fixes across charts, connections, and Zoë's responses.

### New features

* **Redesigned Settings** — Account, personalization, workspace, connection, billing, and organization administration settings now live in one searchable Settings area, with admin pages and the All Chats hub included.

### Improvements

* **Workspace-aware deep links** — A link can name a specific workspace, and opening it switches you to that workspace before the page loads.
* **Query analysis runs in the background** — Zoë's analysis of how it interpreted your question now runs on background workers, so it no longer competes with the rest of your session.
* **Dynamic Fields back in Settings** — The Dynamic Fields management page is available again in Settings navigation, for admins.
* **Updated privacy policy provider list** — The in-app privacy policy now includes Microsoft Azure and uses standardized provider names and links. (Docs)

### Bug fixes

* **Generated charts use the right columns** — Zoë now receives the exact column headers your query returned, so charts no longer come back empty or mismatched when fields are renamed.
* **Chart editing indicators render correctly** — Edit markers and loading overlays appear in the right place on charts and stay correct when a chart rerenders.
* **Database connections test and save correctly** — Connection tests and saves no longer fail on default authentication methods or on credential fields you didn't touch.
* **The response cursor appears right away** — The activity cursor shows as soon as Zoë starts responding, instead of waiting for the first content to arrive.
{% endupdate %}
{% update date="2026-09-06" tags="new-features,fixes" %}
## Set up Proactive Agents without leaving the conversation

Zoë can now create and adjust Proactive Agents directly in chat, alongside fixes across field search, the Context Manager, and group management.

### New features

* **Proactive Agents from chat** — Ask Zoë to create or update a Proactive Agent during a conversation, including its schedule, delivery, and attachments.

### Bug fixes

* **Field search handles inaccessible fields** — A malformed field, or one referencing a view you don't have access to, is skipped instead of breaking field search and SQL generation entirely.
* **Dimension groups no longer appear twice** — Dimension groups and their expanded dimensions each show up once. (Context Manager)
* **Git style guides no longer missed** — Zoë now consistently picks up a `style-guide` skill from your connected repository, which it sometimes skipped before. (Context Manager)
* **Deleting a group that shares agents** — Removing a group also removes its Proactive Agent shares instead of returning an error.
* **Role filter on the users table** — Filtering by role matches both the underlying role and the label shown.
* **Stable MCP tool definitions** — Tools from connected MCP servers no longer shift between requests in ways that could make them fail.
{% endupdate %}
{% update date="2026-08-30" tags="new-features,improvements,fixes" %}
## Proactive Agents can review their own run history

Proactive Agents can now look back at their earlier runs, alongside chat updates and fixes across uploads, access filters, and artifacts.

### New features

* **Run history for Proactive Agents** — A Proactive Agent can inspect its own completed runs and use them as context, so a scheduled agent can reference what it reported previously. Enabled per agent.

### Improvements

* **More web searches per turn** — Zoë can run up to 20 web searches in a single turn instead of five, so questions that need several sources are researched more completely.
* **Chat history shows activity times** — Conversations in the sidebar show when they were last active, in the workspace's timezone.

### Bug fixes

* **CSV uploads preserve existing model files** — Saving an uploaded CSV or a new connection model in Add Data no longer removes model files that were already there. (Context Manager)
* **Access filters honor referenced fields** — Access-filter SQL is correct when a view's always-filter references another field instead of the primary key.
* **Generated files retained in scheduled deliveries** — When a generated file is rejected on write, Zoë rebuilds it from its source script, so scheduled emails keep their attachments.
* **Longer timeout for MCP tool calls** — Slower MCP tools used in chat have more time to respond before the call fails.
* **Artifact embeds render in iframes** — The base artifact embed route is recognized as embeddable, so embedded artifacts load.
* **Memory saves on long artifact histories** — Conversations with long artifact histories no longer fail to save memory when the generated entry reaches the output limit.
* **No flash of the previous reply** — The prior answer no longer briefly reappears while the next response streams.
* **Cleaner navigation tooltips** — Workspace navigation tooltips no longer show a stray diamond.
{% endupdate %}
{% update date="2026-08-23" tags="new-features,improvements,fixes" %}
## Live data in artifacts

Artifacts can now run live queries against your data, and organization admins can manage shared settings across their workspaces — plus fixes across chat reliability, scheduling, and workspace switching.

### New features

* **Live queries in artifacts** — Artifacts can pull current data from your model instead of a fixed snapshot. You can inspect and edit the data sources behind an artifact, and scheduled deliveries send refreshed results.
* **Organization-level workspace settings** — Organization admins can set and lock shared settings across their workspaces, see where individual workspaces diverge, apply changes in bulk, and set seat budgets for the organization.

### Improvements

* **Improved group-member management** — Group membership uses the full users table, with search, filtering, multi-column sorting, saved view preferences, and selection counts.

### Bug fixes

* **Chat cancellation and reconnection fixed** — Zoë no longer gets stuck cancelling, and stale submissions are no longer reconnected after you cancel, navigate away, or hit a slow connection.
* **No duplicate or partial replies** — Completed conversations release their run lock and stop polling, so replies no longer arrive twice or half-finished.
* **Reliable cached reruns** — Rerunning identical SQL uses the cache correctly, while Refresh data still forces fresh results from your warehouse.
* **Scheduled times shown in the workspace timezone** — Scheduled artifact times display in the workspace's timezone rather than the viewer's browser timezone.
* **Database search respects your selection** — Add Data search displays and scans only the databases chosen in Databases to Search. (Context Manager)
* **Reliable workspace switching** — Switching workspaces clears workspace-scoped state and waits for the new workspace to be identified before rendering.
* **Artifact data provenance protected** — Generated question data and query files can no longer be edited after the fact, so refreshed artifacts don't pick up stale or fabricated values.
* **Names collected when joining a workspace** — Invited users can enter their first and last name during signup, so member records are complete.
{% endupdate %}
{% update date="2026-08-16" tags="improvements,fixes" %}
## Claude Opus retired from the model picker

Claude Opus is no longer offered for new chats, alongside more relevant field search, more reliable chat titles, and restored access to Workspace Settings.

### Improvements

* **Claude Opus retired from the model picker** — Opus models are no longer available for new chats. Existing conversations and Proactive Agents pinned to Opus continue to work, and Sonnet 5 is the system default.
* **More relevant field search** — Zoë's field search drops zero-relevance matches and duplicates, so results better reflect your model.
* **More reliable chat titles and citations** — Titles are generated from your messages, and citation generation is bounded to reduce failures and off-topic titles.
* **More usable MCP connections table** — The MCP section of settings has clearer column widths and horizontal scrolling for wide tables.

### Bug fixes

* **Workspace Settings and chat admin reachable again** — Workspace Settings, account settings, All Chats, and feedback are available from navigation again.
{% endupdate %}
{% update date="2026-08-09" tags="new-features,improvements,fixes" %}
## Attach artifacts from chat

Attach saved artifacts directly in chat, scoped database-tree search, artifact folder polish, and fixes across deep links, deletion dialogs, chat filters, and Slack installs.

### New features

* **Attach artifacts from chat** — Search for and attach saved artifacts directly in the chat composer, with previews and thumbnails.
* **Filter chat history by source** — Filter your chat list by where a conversation originated.
* **Default MCP connectors in Slack chats** — New Slack conversations automatically use connectors marked enabled by default, and show configuration errors in the thread. (Slack)

### Improvements

* **Scoped database-tree search** — Limit search to selected databases in Context Manager, with better pagination and tree state. (Context Manager)
* **GPT-5.6 Luna replaces GPT-5.5** — GPT-5.6 Luna is now the highlighted OpenAI model in the model picker.
* **Improved artifact folders** — Folder breadcrumbs, scoped table navigation, and better drawer behavior for organizing artifacts.
* **Human attribution on Zoë model commits** — Zoë-authored data model commits now record the initiating human as co-author. (Context Manager)

### Bug fixes

* **Deep links open the right workspace** — Resource links now open in the workspace that actually owns the resource.
* **Safer, consistent deletion dialogs** — Standardized confirmation dialogs and fixed loading and error handling when deleting agents, folders, artifacts, schedules, and credentials.
* **Block conflicting Slack installations** — A second Zenlytic workspace can no longer silently take over an already-connected Slack workspace; you'll see a clear error instead. (Slack)
* **Teradata pagination fixed** — Table browsing and previews use Teradata-compatible pagination. (Context Manager)
* **Clear Git permission errors** — Save Model now explains revoked deploy keys and credential denials instead of a generic failure. (Context Manager)
* **Mobile chat filters fixed** — Chat source-filter menus position, close, scroll, and respond to Escape correctly on mobile.
* **Artifacts wait for chat completion** — The artifact drawer no longer opens prematurely while a chat is still streaming.
* **Signup name fixed** — New signups no longer fail due to a missing required name field.
{% endupdate %}
{% update date="2026-08-02" tags="new-features,improvements,fixes" %}
## Claude Opus 5 and bulk user management

Claude Opus 5 in the model picker, bulk workspace user management, and fixes across chat, deliveries, and Proactive Agents.

### New features

* **Claude Opus 5** — Opus 5 is available in the chat model picker; Opus 4.8 remains available.
* **Bulk user management** — Admins can select multiple workspace users and change their roles or remove them in one action.

### Improvements

* **Verified-field styling** — Modeled fields use a verified style across queries and dashboards, making them easier to distinguish from dynamic fields.
* **Artifact links open the exact version** — Links to an artifact version open the right conversation, select the matching version, and scroll it into view.
* **Background indexing control** — Admins can turn off scheduled background search-index queries for a workspace.
* **Microphone beside Send** — The voice transcription button now sits next to the send button in chat.

### Bug fixes

* **Markdown tables render in delivery emails** — Scheduled-delivery emails convert Markdown tables, links, bold, and italic text into styled HTML.
* **Chat failures end cleanly** — Provider errors, oversized inputs, interrupted streams, and failed agent or MCP connection setup now show a clear error instead of leaving the chat hanging.
* **Files preserved during agent runs** — Generated and uploaded files no longer disappear during Proactive Agent runs.
* **Proactive Agent feedback and filtering** — Thumbs-down feedback and status filtering work correctly in the Proactive Agents list.
* **Consistent workspace connection creation** — Connections created from Workspace Manager apply the same credential defaults and validation as Workspace Settings.
* **Memory setting fully respected** — When a workspace turns memory off, the memory button, memory creation, and memory retrieval are all disabled.
* **Git provider errors shown on model save** — When a Git provider rejects a data model save, Context Manager shows the provider's error instead of a generic failure. (Context Manager)
* **Model-editing toggle hidden without permission** — Proactive Agent configuration no longer shows the data-model editing tool toggle to users without model-edit permission. This was a display-only fix — the underlying capability was already permission-gated.
* **Clearer SQL-permission errors** — Zoë's permission-emulation error names the exact setting involved and explains the effect of disabling it.
* **Web search hidden when disabled** — Proactive Agent configuration no longer offers web search when the workspace has disabled it.
{% endupdate %}
{% update date="2026-07-26" tags="new-features,improvements,fixes" %}
## Proactive Agents for all workspaces

Proactive Agents are now available to all workspaces, plus refreshed signup screens, HTML uploads, and chat and query fixes.

### New features

* **Proactive Agents for all workspaces** — Schedule agents that pull context from your MCP connections and data sources, decide whether a result is worth sending, and alert you by email or Slack only when something matters — not on every run.
* **Create a Proactive Agent from chat** — Save a chat as a Proactive Agent using the conversation title, prompts, and attachments.
* **Share Proactive Agents** — Share agents with users or groups and assign viewer, editor, or owner access.
* **Cancel running agent runs** — Cancel an active Proactive Agent run directly from run history.
* **MCP connections enabled by default for new chats** — Admins can configure an MCP connection to start enabled in each new conversation for users who have access.
* **HTML file uploads** — Upload .html files as context in chat and Proactive Agents.

### Improvements

* **Refreshed signed-out and signup screens** — Signup, workspace invitation, and unauthenticated pages use a cleaner, consistent account flow, and campaign or partner signup links can show tailored copy.
* **More tables in chat answers** — Zoë now uses compact Markdown tables more often when they communicate query results more clearly.

### Bug fixes

* **Welcome-message edits save reliably** — Editing a workspace's chat welcome message enables Save immediately.
* **Wide SQL queries no longer time out** — Very wide queries, including large SELECT \* results, skip a detection step that could previously delay or fail responses.
{% endupdate %}

{% update date="2026-07-19" tags="improvements,fixes" %}
## Refreshed signup flow and smarter documentation search

A refreshed signup flow, smarter Zoë documentation searches, and fixes across artifact sharing, Slack deliveries, and warehouse queries.

### Improvements

* **Updated signup flow** — New-user signup has a revised email/password flow, clearer terms links, and moves profile personalization to after signup.
* **Fewer repeated Zoë documentation searches** — Zoë stops searching product docs once it has an answer, instead of repeating searches.

### Bug fixes

* **Fixed Microsoft Teams sign-in** — Teams users now get the Entra login flow and no longer see a blank screen after signing out.
* **Fixed case-sensitive warehouse queries** — Queries no longer lowercase quoted mixed-case identifiers on Fabric and Synapse, which caused failures on case-sensitive warehouses.
* **Accurate upload-type validation** — The upload picker now matches supported file types, adds .webp and .ppt uploads, removes unsupported RTF, XML, and GIF options, and shows readable errors.
* **Web search preserved across run steps** — Follow-up steps in a run keep the web-search setting instead of dropping it.
* **Artifact sharing dialogs stay open** — Sharing and access-management popovers no longer close prematurely, and focus and scrolling behave correctly.
* **Slack respects workspace web-search policy** — Slack conversations now honor whether web search is enabled for the workspace. (Slack)
* **Longer BigQuery Data Project IDs** — The Data Project ID(s) field accepts the full 256 characters.
* **No duplicate artifact refreshes** — Repeated scheduling actions no longer create duplicate refresh entries.
* **Cleaner new-chat drawers** — Explore and context drawers initialize and clear correctly for deep-linked questions, without leaking prior-chat state.
{% endupdate %}

{% update date="2026-07-12" tags="new-features,improvements,fixes" %}
## Zoë looks up product docs before answering

Workspace switching from Add Data, Zoë checking product docs before answering how-to questions, a refreshed login and signup experience, and fixes across MCP connection errors, data model reviews, daily refresh scheduling, SQL generation, and large-workspace exports.

### New features

* **Zoë looks up product docs** — Zoë checks Zenlytic's product documentation before answering how-to questions, so answers reflect what's actually documented. (Slack, docs)

### Improvements

* **Switch workspaces from Add Data** — Users with access to multiple workspaces can now switch workspaces directly from the Add Data flow.
* **Refreshed login and signup pages** — Login and signup pages now show an updated brand panel with customer logos and security badges.
* **Admin chat filter for Proactive Agent runs** — Admin chat lists can now include or exclude Proactive Agent run conversations when filtering.

### Bug fixes

* **Clearer MCP connection errors in chat** — When an MCP connection is stale or misconfigured, chat now shows a clear error telling you to refresh the connection instead of hanging or retrying silently.
* **Data model reviews skip deprecated Topics** — Data model review guidance no longer recommends legacy Topics unless the project actually contains topic files. (Data Model Editor)
* **Daily refresh no longer blocks chat** — Background daily refresh jobs are now capped so they don't crowd out chat tasks, reducing queued or expired requests.
* **Fixed duplicate-column SQL errors** — Access-filter SQL generation no longer produces ambiguous-column errors from duplicate quoted or cased references to the same column. (Data Model Editor)
* **Fixed a Claude runtime error** — Resolved a runtime error that could affect some Claude-powered chat and agent runs.
* **More reliable large-workspace exports** — Screenshot, PDF, and CSV rendering for large dashboards and questions is more reliable and less likely to crash.
{% endupdate %}

{% update date="2026-07-01" tags="new-features,improvements" %}
## Artifact folders are generally available

Artifact folders are now generally available, along with table-selection, skill-error, and skill-metadata improvements.

### New features

* **Organize artifacts into folders** — Browse artifacts in table or gallery view, organize them into workspace folders, and manage folder-based access.

### Improvements

* **More visible table selection** — Row-selection checkboxes now have stronger contrast and stay visible on mobile gallery cards.
* **Clearer skill and code error messages** — Zoë now tells you when a failure comes from a workspace-authored skill or uploaded code, including the skill or file and the actual error. (Data Model Editor)
* **Git-backed skill metadata** — Git-backed workspace skills now show their name, description, required status, and file location in Zoë's skills list. (Data Model Editor)
{% endupdate %}

{% update date="2026-06-30" tags="new-features,improvements" %}
## Claude Sonnet 5 in the model picker

Claude Sonnet 5 in the model picker, plus clearer MCP connection error messages.

### New features

* **Claude Sonnet 5** — Sonnet 5 is now the default active model in the chat model picker; existing chats are unaffected.

### Improvements

* **Clearer MCP setup errors** — MCP server connection and setup failures now show specific, useful error messages instead of a generic failure.
{% endupdate %}

{% update date="2026-06-26" tags="improvements,fixes" %}
## Expanded file uploads and smarter warehouse location handling

Expanded file upload support, smarter warehouse location handling, and SSO and MCP fixes.

### Improvements

* **Expanded file uploads** — Upload macro-enabled Excel files (.xlsm) and structured text and code files (.py, .json, .md) across chat, agents, workflows, document preview, and file analysis.
* **Warehouse location handling** — Zoë treats "schema," "database," "catalog," and "dataset" more flexibly and retries alternate warehouse hierarchy levels before reporting data as unavailable.

### Bug fixes

* **Vanity-host SSO redirects** — Vanity-domain auth redirects work correctly for EU and other non-app.zenlytic.com environments.
* **MCP tool discovery** — MCP server tool discovery completes the initialization handshake and parses SSE responses correctly, fixing cases where connected MCP servers showed no tools.
{% endupdate %}

{% update date="2026-06-25" tags="improvements,fixes" %}
## Shared-chat and MCP connection fixes

Shared-chat copy and MCP connection fixes.

### Improvements

* **Shared chat copy navigation** — Copying a shared chat now opens the copied conversation through in-app navigation.

### Bug fixes

* **MCP protocol version header** — MCP connections send the negotiated MCP-Protocol-Version header after initialization, fixing tool calls against servers that require it. (API)
{% endupdate %}

{% update date="2026-06-24" tags="new-features,improvements,fixes" %}
## Source-data citations on dashboards

Source-data citations on dashboards, Context Manager in chat, plus upload and artifact fixes.

### New features

* **Source-data citations for dashboards** — On request, dashboard visuals can show source-data badges, an underlying-rows view, and CSV downloads.

### Improvements

* **Context Manager in chat** — Context Manager now opens in a chat-side drawer by default, so you stay in the conversation.

### Bug fixes

* **Managed MotherDuck uploads** — Stale MotherDuck secrets are cleared automatically, so managed database uploads stop failing as credentials accumulate.
* **Artifact thumbnails in sandboxes** — Thumbnails now generate correctly for artifacts created in agent sandboxes.
{% endupdate %}

{% update date="2026-06-23" tags="new-features,improvements,fixes" %}
## Context Manager reaches more surfaces

Context manager reaches more surfaces, plus sandbox and chat-accuracy fixes.

### New features

* **Context manager across more surfaces** — Context manager now works in chat, the Data Model Editor, and artifact citation and editing.

### Improvements

* **Numeric answer guardrails** — Stronger guidance against reporting numbers that didn't come from tool results.

### Bug fixes

* **Schema visibility in context** — Schemas that weren't appearing in context selection now show up. (Data Model Editor)
* **Sandbox timeouts** — Sandbox soft timeouts now surface instead of being swallowed, so chats don't hang.
* **Nested sandbox restore** — Nested directories are restored correctly during sandbox file restore.
{% endupdate %}

{% update date="2026-06-19" tags="new-features,fixes" %}
## Org-admin management and SQL interpretability

Org-admin management and an optional SQL interpretability toggle.

### New features

* **Organization admin management** — Workspace Manager now lets org admins view and manage other organization admins.
* **SQL interpretability toggle** — New workspace setting to turn off SQL interpretability in chat.

### Bug fixes

* **Discover fixes** — Resolves runtime issues in Discover.
{% endupdate %}

{% update date="2026-06-17" tags="improvements,fixes" %}
## Scheduling, picker, and permissions improvements

Scheduling, picker, and permissions improvements, plus chat and SSO fixes.

### Improvements

* **Model and database pagination** — Large model and database lists page in instead of loading all at once. (Data Model Editor)
* **Larger scheduled artifact modal** — More room in the schedule-artifact modal.
* **Restricted-permission messaging** — Clearer message for users with restricted permissions instead of a blank or failed state.

### Bug fixes

* **Deleted chats filter** — Admins can review deleted conversations under **Settings → All Chats → Deleted**.
* **Sandbox file re-uploads** — Re-uploading a file with the same name overwrites the old sandbox copy instead of keeping stale content.
* **SSO group assignment** — Re-adding SSO users to groups no longer creates duplicate or errored adds.
{% endupdate %}

{% update date="2026-06-16" tags="new-features" %}
## Try Zenlytic with sample data

A quicker way to try Zenlytic with sample data.

### New features

* **Demo datasets in self-serve** — Self-service setup now offers demo datasets to start from.
{% endupdate %}

{% update date="2026-06-15" tags="improvements,fixes" %}
## Connection setup polish

Connection setup polish.

### Improvements

* **Trino HTTP scheme field** — Clearer placeholder text for the Trino HTTP scheme field.

### Bug fixes

* **BigQuery dataset field** — Fixes the dataset textbox in the BigQuery browse step. (Data Model Editor)
{% endupdate %}

{% update date="2026-06-12" tags="new-features,improvements,fixes" %}
## Live editing and onboarding updates

Live editing, onboarding, sharing, and connection fixes.

### New features

* **Select/inspect toggle in the HTML editor** — Switch between select and inspect modes in the live HTML editor.
* **Department in onboarding** — Onboarding now collects the user's department.

### Improvements

* **Connection name validation** — Tighter validation for connection names.
* **Artifact save/present behavior** — Clearer guidance on when artifacts are presented versus saved.
* **Regional processing routing** — Workspace processing routes to the matching Vertex region. (API)

### Bug fixes

* **Shared artifact file access** — Files shared through an artifact are now accessible via that artifact.
* **Delete group with shared artifacts** — Deleting a group that has shared artifacts now works.
* **File-link rewriting** — Removes incorrect /mnt/data signed-URL rewriting in conversation display and citations.
* **Fabric quoting** — Fixes quoting issues in Fabric connections. (Data Model Editor)
{% endupdate %}

{% update date="2026-06-10" tags="improvements,fixes" %}
## Recent Updates and citations redesign

Recent Updates and citations redesign, plus several display fixes.

### Improvements

* **Recent Updates redesign** — A reworked Recent Updates experience.
* **Collapsed citations** — Citations collapse into a single, cleaner display.

### Bug fixes

* **Artifact popups** — Artifact iframe popups can open as normal top-level windows.
* **Uploaded image previews** — Fixes broken-image display for images uploaded in chat.
* **Workflow final state** — Fixes a race where a workflow run could show the wrong final state.
* **Remove all users** — Fixes the remove-all-users option in group and user management.
* **Managed table creation** — Prevents query races right after a managed database table is created. (Data Model Editor)
* **Duplicate table error** — Clearer error when YAML defines duplicate tables. (Data Model Editor)
{% endupdate %}

{% update date="2026-06-09" tags="new-features,improvements,fixes" %}
## MCP, model, and reliability updates

A large batch of MCP, model, and reliability updates.

### New features

* **MCP for proactive agents** — Proactive agents can now use MCP connections.
* **Font uploads in skills** — Skills accept .ttf and .otf font uploads.

### Improvements

* **Chat starts responding sooner** — Reduced time to first token when a chat begins.
* **GPT model lineup** — Updated GPT model choices.
* **MCP tool descriptions** — Clearer connection context in MCP tool descriptions.
* **MCP tool-selection help** — Added tooltip help for MCP tool selection.
* **Stale sandbox warning** — The agent is warned when sandbox context may be stale.
* **Scheduled report context** — Clearer scheduled-report instructions for the agent.
* **Scrollable errors and warnings** — Long error and warning panels are now scrollable. (Data Model Editor)
* **API conversation tagging** — Conversations created through the API are tagged source=api. (API)

### Bug fixes

* **Oversized prompts** — Oversized inputs fail cleanly instead of retrying without effect.
* **MCP connection selector** — Chat MCP connection options use the correct non-admin endpoint.
* **Clarity setup routing** — Clarity workspaces route through the setup-workspace flow.
* **SQL Server casing** — Fixes table-name normalization for SQL Server while preserving Synapse behavior. (Data Model Editor)
* **Context manager tooltip** — Fixes tooltip positioning in the context manager. (Data Model Editor)
* **Artifact CSV recovery** — Missing CSVs are regenerated before an artifact rebuilds.
{% endupdate %}

{% update date="2026-06-04" tags="new-features,improvements,fixes" %}
## Connectors settings redesign

Connectors settings redesign, BigQuery improvements, and context manager rework.

### New features

* **Connectors settings page** — A redesigned connectors and MCP connections settings page.
* **MCP access management** — Access-management controls in the MCP modal.
* **BigQuery project selector** — Choose a project when browsing BigQuery data. (Data Model Editor)
* **Fabric service-principal auth** — Fabric connections support Microsoft Entra service-principal authentication.

### Improvements

* **Context manager redesign** — A reworked context manager experience. (Data Model Editor)
* **BigQuery multi-project** — Handles multiple BigQuery project IDs when browsing data. (Data Model Editor)
* **Branch selector limit** — Caps branch selector choices so large repos stay usable. (Data Model Editor)
* **Agent list pagination** — Agent lists paginate so they load more reliably.
* **Scheduled artifact copy** — Updated scheduled-artifact and proactive-agent descriptions.

### Bug fixes

* **Long chat titles** — Retries or truncates chat-title generation when a conversation exceeds context limits.
{% endupdate %}

{% update date="2026-06-03" tags="new-features,improvements,fixes" %}
## Opus 4 and scheduled-delivery run history

Opus 4, scheduled-delivery run history, and context editing settings.

### New features

* **Claude Opus 4** — Opus 4 is available as a model option.
* **Scheduled delivery run history** — A run-history tab for scheduled artifact deliveries.
* **Context editing setting** — A settings-page toggle for context editing.

### Improvements

* **Email attachment limits** — Clearer maximum attachment size in scheduled-delivery emails.
* **Proactive agent test runs** — Better storage and display of proactive agent test runs.

### Bug fixes

* **Artifact citations** — Restores citation generation for artifacts.
{% endupdate %}
{% endupdates %}
