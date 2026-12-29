---
description: >-
  Ask Zoë how your teams use Zenlytic: who is active, what people ask, and
  which artifacts and agents they build and open, across every workspace in
  your organization.
---

# Zenlytic Usage Workspace

The Zenlytic Usage workspace is a workspace for Organization Admins that holds your organization's own usage data. Ask Zoë who is active, what people ask, which artifacts and agents they build and open, and how that changes over time, across every workspace in your organization.

Zenlytic creates and maintains the workspace for you. It appears in your organization's workspace list as **Zenlytic Usage**, with a **Managed by Zenlytic** tag and **Org admins only** in place of the provisioning setting.

<figure><img src="../.gitbook/assets/usage-workspace-workspaces-list.png" alt="Settings > Workspaces listing the Zenlytic Usage workspace with a Managed by Zenlytic tag and Org admins only"><figcaption><p>Settings > Workspaces: the Zenlytic Usage workspace, managed by Zenlytic and open to Organization Admins only.</p></figcaption></figure>

## Who can open it

Only **Organization Admins** can open the Zenlytic Usage workspace. Someone is an Organization Admin when they hold the role directly or through an organization group. Zenlytic adds Organization Admins to the workspace automatically, and removes anyone who loses the role.

* **Workspace Admins** who aren't Organization Admins don't see the workspace.
* **Inviting someone doesn't give access.** You can't invite people to the Zenlytic Usage workspace or change roles in it, and a role inside this workspace doesn't count.

To give someone access, make them an Organization Admin. Only Organization Admins can assign the role:

* **Directly**: in any other workspace of the organization, open the Team page and choose **Organization Admin** as their role, or pick **Organization Admin** when you invite them. See [Organization](organization.md#managing-the-organization-admins-role).
* **Through a group**: if your organization uses the [Organization Directory](../authentication-and-security/organization-directory.md), open **Settings > Organization > Directory > Groups**, open a group and go to its **Workspaces** tab. Click **Add Workspace**, pick any workspace other than Zenlytic Usage, and choose **Organization Admin**. Every member of the group becomes an Organization Admin.

If you're an Organization Admin and don't see the workspace, your organization may not have it yet. Contact Zenlytic support to have it turned on.

## Ask Zoë about your organization's usage

Open **Zenlytic Usage** from the workspace switcher. The home screen is a regular Zoë chat: ask a question the same way you would in any other workspace.

Good first questions:

* Who asked the most questions in the last 30 days?
* How many people used Zoë each week this quarter, by workspace?
* Which artifacts were opened most last month, and by how many people?
* Which chats failed or found no data this week?
* Which scheduled agents failed in the last 7 days?
* Who in the Sales workspace hasn't signed in for 30 days?

<figure><img src="../.gitbook/assets/usage-workspace-zoe-answer.png" alt="Zoë answers how many users logged in during the last week, with a comparison to the previous week"><figcaption><p>Zoë answers how many people signed in last week from the organization's usage data.</p></figcaption></figure>

## What data it covers

The workspace covers every workspace in your organization, including archived ones. Zoë can combine any of these areas, for example questions asked per workspace by role.

| Area | What you can ask about |
| --- | --- |
| **People** | The members of each workspace, with their name, email and role |
| **Logins and sessions** | Who signed in, how often, and how long sessions lasted |
| **Chats** | Conversations and messages, including the message text, who asked, thumbs up and thumbs down feedback, whether Zoë found no data, and which chats failed |
| **Queries** | Queries run on your data warehouse, how long they took, how many rows they returned, and their SQL |
| **Artifacts** | Artifacts created, by whom and when, including deleted ones |
| **Artifact views** | Who opened which artifacts, how often, and where they opened them |
| **Agents and agent runs** | Agents and workflows built, their runs (scheduled or not), which runs failed, and whether results were delivered |
| **Workspaces** | Your organization's workspaces, including archived ones |

Organization Admins can read the full text of every chat in every workspace of the organization.

The workspace doesn't include Zenlytic's AI costs, full AI prompts or system instructions.

## How the data is counted

* **Data is about 1 to 2 hours old.** It refreshes roughly every hour, so a question about the last hour may not include everything yet.
* **Activity by Zenlytic and Chord staff is left out.** When Zenlytic staff work in your organization, for example during support or a demo, their logins, sessions, queries, artifact views and agent test runs don't count, and they don't appear as members. Chats that Zenlytic staff start are left out, including any replies in them. Artifacts and agents they build for you still appear. Scheduled, webhook and alert runs of an agent always count, even when Zenlytic staff set the agent up, because they run for your organization.
* **An artifact view** is an open of the artifact full screen, in the chat drawer beside a chat, or from the Artifacts page. The same person opening the same artifact again within 30 minutes counts as one view. An artifact's card appearing in a chat isn't a view.

## What you can and can't change

Zenlytic manages the workspace's data model, connection and team. Settings pages for the locked areas show this note: "Managed by Zenlytic. You can ask questions and build content here. The data model, connection and team setup can't be changed."

<figure><img src="../.gitbook/assets/usage-workspace-settings-note.png" alt="Workspace settings in the Zenlytic Usage workspace showing the Managed by Zenlytic note"><figcaption><p>Settings in the Zenlytic Usage workspace show that it's managed by Zenlytic.</p></figcaption></figure>

| You can | You can't |
| --- | --- |
| Ask Zoë anything about your organization's usage | Rename, archive or delete the workspace |
| Build artifacts and dashboards from the answers | Invite people, change members' roles or change the seat limit |
| Create [Dynamic Fields](zoe.md#dynamic-fields) (they can't be promoted to the data model) | Change the data model, the database connection or the Git settings |
| | Browse or preview the data warehouse's databases and tables, or run raw SQL |
| | Turn on **Context Editing**, which lets Zoë change the data model |

Trying a locked action shows a message such as "This is the Zenlytic Usage workspace. It is managed by Zenlytic."

You can read the data model in the Context Manager, but not change it.

<figure><img src="../.gitbook/assets/usage-workspace-context-manager.png" alt="The Context Manager in the Zenlytic Usage workspace with the Managed by Zenlytic note above the file tree"><figcaption><p>The Context Manager in the Zenlytic Usage workspace is read-only.</p></figcaption></figure>

In **Settings > Chat**, **Context Editing** is off and locked, labeled **Managed by Zenlytic**.

<figure><img src="../.gitbook/assets/usage-workspace-context-editing-lock.png" alt="Chat settings in the Zenlytic Usage workspace with Context Editing off and locked"><figcaption><p>Settings > Chat: Context Editing is off and locked in the Zenlytic Usage workspace.</p></figcaption></figure>

## Availability

The Zenlytic Usage workspace isn't available for in-VPC (self-hosted) deployments.

## FAQ

**Can I see what my users ask Zoë?**\
Yes. Organization Admins can read the full text of every chat in every workspace of the organization.

**I'm an admin, but I don't see the Zenlytic Usage workspace.**\
Only Organization Admins see it. Check that you're an Organization Admin, not only a Workspace Admin. If you are and still don't see it, contact Zenlytic support.

**How up to date is the data?**\
About 1 to 2 hours behind.

**The numbers don't match what I expected.**\
Check these first: Zenlytic staff activity is left out, repeat opens of an artifact by the same person within 30 minutes count once, and data is 1 to 2 hours behind. If a number still looks wrong, contact Zenlytic support with the question you asked and Zoë's answer.

**Can we add our own metrics or change the data model?**\
The data model is managed by Zenlytic and is read-only. You can create Dynamic Fields for your own calculations. To ask for new data, contact Zenlytic support.

**Can we rename or delete the workspace?**\
No. Zenlytic manages it.

**Can I give someone access without making them an Organization Admin?**\
No. Only Organization Admins can open the Zenlytic Usage workspace.
