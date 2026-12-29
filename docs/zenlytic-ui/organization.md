---
description: >-
  Manage workspaces, organization-wide settings, seat limits, admins, and SSO
  controls from the Organization section of Settings.
---

# Organization

Settings includes an **Organization** section that lets you manage every workspace in an organization from one place. You can create workspaces, control user provisioning and seat limits, manage Organization Admins, and apply settings across the organization.

***

## Who Can Use It

The Organization section is available to **Organization Admins**, a role that sits above the existing Admin role. To see it, you must be an Organization Admin in a workspace that belongs to an organization.

### Organization Admin vs. Admin

There are two levels of admin:

* **Organization Admin** — Can manage all workspaces across the organization: create and delete workspaces, copy database connections between them, set workspace seat limits, manage organization-wide settings and SSO requirements, and promote other users to Organization Admin.
* **Admin** (Workspace Admin) — Can manage users and settings within a single workspace. Cannot perform cross-workspace operations or modify Organization Admin users.

Only an Organization Admin can change or remove another Organization Admin's role.

***

## Managing Workspaces

You'll find these controls under **Settings → Workspaces**, in the Organization section of the Settings side menu. It shows a searchable table of all active workspaces in your organization.

For each workspace, you can:

* **Toggle SSO User Provisioning** — When enabled, users who sign in through SSO are automatically added to the workspace. When disabled, users must be [invited manually](inviting-users.md).
* **Set a seat limit** — Controls the maximum number of members who can belong to the workspace.
* **Delete a workspace** — Removes the workspace from active use. You'll be asked to type the workspace name to confirm. Deleted workspaces are deactivated and hidden but not permanently destroyed. You cannot delete the workspace you are currently signed into.

### Renaming an Existing Workspace

A Workspace Admin can rename a workspace from **Settings → Workspace Settings → Primary Settings**. Edit **Workspace Name**, then save.

Renaming changes the display name only; the workspace ID remains the same. Existing artifacts, public links, permissions, and scheduled report deliveries continue unchanged. Future UI labels and emails that display the workspace name use the new name.

### Setting Workspace Seat Limits

Enter a number in the **Seat Limit** column and press **Enter**, or click outside the field, to save it. The current member count appears beside the field.

* Leave the field empty to allow unlimited seats.
* The limit cannot be lower than the workspace's current member count.
* Pending invitations reserve seats, preventing additional invitations from exceeding the limit.
* The limit is enforced for manual invitations and automatic user provisioning. If adding a user would exceed it, the user is not added to that workspace.

A seat limit controls access to the workspace. It does not change the workspace's billing or subscription configuration.

<figure><img src="../.gitbook/assets/organization-seat-limits.jpg" alt="The Workspaces settings page showing SSO User Provisioning, seat-limit fields, and current member counts for two workspaces"><figcaption><p>Set each workspace's provisioning and seat limit from Settings → Workspaces</p></figcaption></figure>

***

## Managing the Organization Admins Role

**Settings → Organization Admins** lists the Organization Admins who are automatically added to every workspace in the organization. Changing an Organization Admin's role updates it across the organization and removes their automatic access to new workspaces.

When you invite a new member or edit an existing member's role, you'll see **Organization Admin** as a role option. Regular Admins do not see this option.

* Only Organization Admins can assign or revoke the Organization Admin role.
* Only Organization Admins can open the [Zenlytic Usage workspace](zenlytic-usage-workspace.md), where they ask Zoë how their organization uses Zenlytic.
* To change an Organization Admin's role, click **Change Role** next to them on **Settings → Organization Admins**. A workspace's Team page can't lower or remove their role while they're still an Organization Admin, so to remove them from one workspace, change their role here first.

***

## Managing Organization Settings

Use **Settings → Organization Settings** to manage selected workspace settings across the organization. These include workspace appearance, Git behavior, chat and model configuration, agent tools, artifact publishing, and whether shared artifacts can [run as their owner](artifacts.md#running-a-shared-artifact-as-its-owner).

Each row shows the setting, its **Organization Value**, and whether it is **Locked**:

* **Not set** — The organization does not manage the setting. Each workspace keeps its own value.
* **Organization value, unlocked** — Saving the value applies it to every active workspace. Workspace Admins can override it later.
* **Organization value, locked** — The value is applied to every active workspace and cannot be changed from an individual workspace.

New workspaces receive every organization value that is set when the workspace is created.

<figure><img src="../.gitbook/assets/organization-settings.jpg" alt="The Organization Settings page showing organization values, locked and unlocked settings, and settings that are not set at the organization level"><figcaption><p>Manage organization values and locks from Settings → Organization Settings</p></figcaption></figure>

### Applying an Organization Value

1. Find the setting, or use **Search settings** and the filters to narrow the table.
2. Select or enter an **Organization Value**.
3. Click **Save Changes**.

Saving a value updates every active workspace. If an unlocked setting is later changed in an individual workspace, the row shows how many workspaces differ from the organization value. Hover over the warning icon to see their names.

To stop managing a setting at the organization level, clear its organization value and save. Clearing it does not revert the existing workspace values; it allows each workspace to manage the setting independently from that point forward.

### Locking an Organization Setting

A setting must have an organization value before it can be locked.

1. Set an organization value if one is not already saved.
2. Turn on the setting's **Locked** toggle.
3. Click **Save Changes**.

If one or more workspaces currently differ from the saved organization value, Zenlytic asks you to confirm before locking. Choose **Update & Lock** to immediately align those workspaces with the organization value and prevent future workspace-level changes.

Unlocking a setting allows future workspace-level changes, but it does not restore values that existed before the setting was locked.

> **Model settings:** The **Default Model** must remain included in **Allowed LLM Models**. A **Stale value** badge means a saved option no longer exists, such as a deprecated model, and must be updated before saving.

***

## Managing SSO

The Organization section has two related SSO controls:

* **SSO User Provisioning**, under **Settings → Workspaces**, controls which workspaces automatically add users who sign in through SSO. Automatic provisioning still respects each workspace's seat limit.
* **Require SSO**, under **Settings → SSO**, requires access to the organization's workspaces through one of its configured SSO providers. Username/password and unconfigured social logins are rejected, including already signed-in sessions, and the username/password option is removed from the login page. While Require SSO is on, members must sign in through one of the organization's SSO providers to create a personal access token or connect an MCP client. Tokens created before Require SSO was turned on keep working. Only the member who created a token can revoke it, from **API Access** in the user menu.
* **Account linking**, when enabled for your organization, lets an SSO sign-in link to an existing password account instead of creating a second account.

**Verified Email Domains** on an SSO provider identify domains that provider can verify. Invitation eligibility is governed separately by the organization’s allowed invite domains; that list is not currently editable in Settings.

***

## Creating a New Workspace

From **Settings → Workspaces**, click **Create New Workspace** to walk through a guided setup:

### Step 1: Name and Provisioning

* Enter a name for the new workspace.
* Choose whether to enable **SSO User Provisioning** (off by default). When enabled, the workspace automatically adds users who sign in through SSO. When disabled, members must be [invited manually](inviting-users.md).

Any organization settings that currently have an organization value are applied to the new workspace. You can set a seat limit from **Settings → Workspaces** after creation.

### Step 2: Add Database Connections

You can set up database connections for the new workspace in two ways:

* **Copy from existing workspaces:** Browse all database connections across your organization and select the ones you want to reuse. They'll be securely copied into the new workspace.
* **Create a new connection:** Fill out a fresh database connection form. The connection is tested automatically before it's saved.

### Step 3: Set Up GitHub

Choose how to manage the workspace's data model repository:

* **Managed Repository:** Zenlytic creates and manages the repository for you. One click to finish.
* **Connected Repository:** Link an existing GitHub repository by providing the URL and branch. You can optionally generate a deploy key or enter a personal access token. The connection is verified before completing setup.

This step can be skipped, but it must be completed before you can use Zoë in your new workspace.
