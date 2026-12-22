---
description: >-
  Manage people, attributes and groups once for every workspace in your
  organization, and keep access in sync with your identity provider at sign-in.
---

# Organization Directory and IdP Groups

The Organization Directory lets organization admins manage people, user attributes and groups once for every workspace in the organization, instead of repeating the same setup in each workspace. Connect it to your identity provider (IdP), such as Okta, Microsoft Entra or any SAML provider (including Google Workspace over SAML), and group membership, workspace access and attribute values follow your directory each time someone signs in.

## What you can manage

Open **Settings > Organization > Directory**. Only organization admins see it.

| Tab | What it's for |
| --- | --- |
| **Users** | Everyone in the organization: their groups, their workspaces, how they joined, and the attribute values their identity provider sent. Open a person and click **Remove From Organization** to take away all their access at once. |
| **Attributes** | User attributes defined once for the whole organization (for example `region`), and the workspaces each one applies in. Use **Use for personalization** to fill each person's Role, Department and Goal from an attribute. |
| **Groups** | Organization groups, in priority order. Drag rows to reorder them. Each group gives its members a role in the workspaces you choose, and can fill groups inside those workspaces and set attribute values and personalization. |
| **Admins** | Organization admins. An organization admin is an admin in every workspace. |

<figure><img src="../.gitbook/assets/org-directory-attributes.png" alt="Directory Attributes tab showing a region attribute and the Use for personalization section with Role, Department and Goal"><figcaption><p>Directory > Attributes: an organization attribute, and the Use for personalization settings for Role, Department and Goal.</p></figcaption></figure>

## Set up the directory

1. **Create your attributes.** Go to **Directory > Attributes** and click **Create Attribute**. An attribute must exist here before your identity provider can fill it.
2. **Connect your identity provider.** Zenlytic sets up the sign-in connection with you. Then open **Settings > Organization > SSO**, select **Show Mappings** on your provider, and set the **Groups Field**, **Group Mappings** and **Attribute Mappings**. If an attribute doesn't exist yet, type its name in the attribute mapping and pick **Create organization attribute**. For SAML connections, **Load From Last Sign-In** shows the group names and attributes your identity provider sent for someone.
3. **Give each group its workspaces.** Open a group, go to its **Workspaces** tab, click **Add Workspace**, and choose a role for that workspace.
4. **Optionally, add more to each group:**
   * **Attribute values**: click **Set Value**. Every member gets these values in the workspaces the group gives access to.
   * **Workspace groups**: click **Link Group** to link the organization group to a group inside a workspace. Members are added to that workspace group automatically, and leave it when they leave the organization group. A linked workspace group gets its members only through links, so you can't link a workspace group while it has members you added by hand who aren't covered by a link.
   * **Personalization**: set Role, Department and Goal for members.
5. **Choose the default workspace.** In **Settings > Organization > SSO**, set **Default Workspace** to the workspace new people land in after their first sign-in. People who have signed in before aren't moved.

<figure><img src="../.gitbook/assets/org-directory-group-workspaces.png" alt="A group's Workspaces tab listing one workspace with the Explore role, and an Add Workspace button"><figcaption><p>A group's Workspaces tab: each workspace the group gives access to, and the role members get there.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/org-directory-sso-mappings.png" alt="Group Mappings mapping the sign-in system group Sales West to the Zenlytic group Sales - West, and an empty Attribute Mappings row"><figcaption><p>Settings > Organization > SSO: a group mapping and the attribute mappings for an identity provider.</p></figcaption></figure>

## How sign-in keeps access in sync

Each time a person signs in through SSO, Zenlytic:

1. Adds them to the organization if they're new.
2. Updates their attribute values from what your identity provider sent.
3. Adds them to, or removes them from, each Zenlytic group mapped to one of their directory groups.
4. Updates their workspace access to match their groups.

Keep these rules in mind:

* **Identity provider changes apply at the next sign-in.** Your identity provider doesn't push changes to Zenlytic (Zenlytic doesn't use SCIM, the System for Cross-domain Identity Management standard). Someone you remove from a group in your identity provider keeps that access until they sign in again.
* **To remove someone right away**, open them in **Directory > Users** and click **Remove From Organization**. Remove them from your identity provider too: if they're still in a mapped group, their next SSO sign-in adds them back with that group's access.
* **Sign-in with Google (not over SAML) doesn't sync groups or attributes.** Use an Okta, Microsoft Entra or SAML connection.
* **Changes you make in Zenlytic apply immediately**, including group values, personalization and priority order. No sign-in is needed.
* **A sync problem never blocks sign-in.** If the sync fails, the person still signs in and nothing changes.
* **Group names must match exactly, including capital letters.** `Sales West` in your identity provider doesn't match a mapping for `sales west`.
* **Mapped groups are managed by your identity provider.** They show an **Identity provider** tag, and you can't add or remove their members by hand. You still choose their workspaces, roles and values.
* **Attribute values from your identity provider are replaced at every sign-in.** If your identity provider stops sending a mapped attribute, the person's value from the identity provider is cleared.
* **When an SSO connection syncs groups, the `zenlytic_workspaces` claim is ignored.** Workspace access comes from groups instead. See [SSO Custom Claims Reference](sso-custom-claims-reference.md).

<figure><img src="../.gitbook/assets/org-directory-group-members-idp.png" alt="A group mapped from the identity provider, showing the Identity provider tag and a notice that members come from the identity provider at sign-in"><figcaption><p>A group mapped from your identity provider. Members come from sign-in and can't be added or removed here.</p></figcaption></figure>

{% hint style="warning" %}
**An empty group list removes people from mapped groups.** If your identity provider sends no group information at all, Zenlytic leaves the person's group memberships as they are. If it sends an **empty** list, the person leaves every group mapped from that identity provider, and loses the workspace access those groups gave. Check your identity provider's group settings before you turn on group mappings.
{% endhint %}

{% hint style="info" %}
When you map an existing group, its members are managed by your identity provider from then on. A member you added by hand is removed at their next sign-in unless your identity provider sends that group for them.
{% endhint %}

## Who wins when values conflict

**Organization attributes** (the ones on **Directory > Attributes**) come from two places only: your identity provider's value wins, and otherwise the person's organization groups that give access to that workspace set it, with the group higher in the list winning. Workspace groups, the All Users group and the person can't set an organization attribute.

**Role, Department, Goal and workspace attributes** can come from more places. The most specific source wins:

| Priority | Source |
| --- | --- |
| 1 (highest) | A value set on the person in the workspace, or the value their identity provider sends |
| 2 | Groups inside the workspace (**Settings > Team > Groups**) |
| 3 | Organization groups (**Directory > Groups**) that give access to that workspace |
| 4 | The workspace's All Users group |
| 5 (lowest) | What the person entered themselves (Role, Department and Goal only) |

* **Within a level, the group higher in the list wins.** Drag rows to reorder groups. Until you reorder them, groups are ranked by name.
* **You can swap levels 2 and 3.** The **Workspace groups can override organization groups** switch in **Settings > Organization > Workspace Admins** is on by default. Turn it off to make organization groups win over workspace groups.
* **A blank value from your identity provider counts as no value**, so the next source applies.

**Example.** A person is in the organization group *Sales - West*, which sets Department to `Sales`, and in the workspace group *EMEA Analysts* in the Analytics workspace, which sets Department to `Analytics`. Department is filled from the organization attribute `department` (**Use for personalization**).

* In Analytics, their Department is `Analytics`, because workspace groups win by default.
* If your identity provider sends their `department` as `Finance`, it's `Finance`, because the identity provider beats every group.
* If you turn off **Workspace groups can override organization groups**, their Department in Analytics becomes `Sales`.

An organization attribute and a workspace attribute never compete for the same name in one workspace; see [Attributes with the same name](#attributes-with-the-same-name).

## Attributes with the same name

If a workspace already has its own attribute with the same name as an organization attribute (for example `region`), that workspace keeps using its own attribute, and the organization attribute doesn't apply there. The **Attributes** tab marks these as **shadowed**.

To use the organization attribute in that workspace, click **Adopt**. Adopt deletes the workspace's own attribute and **all of its values**, and the organization attribute applies from then on, so check with that workspace's admins first. If you use embedding, embed requests can't set an organization attribute, so don't adopt an attribute your embedded dashboards pass in.

Once an organization attribute applies in a workspace, nobody can create a workspace attribute with the same name there.

## Workspace roles

* **In several groups that give the same workspace**, a person gets the highest role: Restricted, View, Explore, Develop Without Deploy, Develop, Admin, Organization Admin (lowest to highest).
* **A group that grants Organization Admin** in any workspace makes its members admins of every workspace in the organization.
* **People added to a workspace directly** keep their own role there. Groups don't change it, except that an Organization Admin group raises it while they're in that group.
* **Removing a workspace from a group, or deleting a group,** removes access that people had only through that group, and deletes the attribute values the group set in that workspace.
* **A group can't add a new person to a workspace with no seats left.** Organization Admin grants still apply. Nothing tells the person why, so check seats when a group member is missing a workspace.
* **Changes in Zenlytic can't leave the organization without an admin.** You can't remove the last organization admin, and you can't remove your own admin access. Sign-in sync doesn't check this: if your organization admins get admin access from an identity provider group, an identity provider change can remove it. Keep at least one organization admin on the **Admins** tab who doesn't depend on a mapped group.

## Organization settings

| Setting | Where | What it does |
| --- | --- | --- |
| **Allow manual groups** | Directory > Groups | Turn off to stop new groups being created by hand. Existing ones stay. |
| **Manage users** | Settings > Organization > Workspace Admins | Turn off so workspace admins can't invite people, remove people or change roles. Organization admins manage people instead. |
| **Manage organization groups** | Settings > Organization > Workspace Admins | Turn off so workspace admins can't link organization groups or change their values. |
| **Workspace groups can override organization groups** | Settings > Organization > Workspace Admins | Decides whether workspace groups or organization groups win. See [Who wins when values conflict](#who-wins-when-values-conflict). |
| **Default Workspace** | Settings > Organization > SSO | The workspace new people land in after their first sign-in. |

<figure><img src="../.gitbook/assets/org-directory-workspace-admins.png" alt="Workspace Admins settings with the Manage organization groups, Manage users and Workspace groups can override organization groups switches turned on"><figcaption><p>Settings > Organization > Workspace Admins: what workspace admins can change, and whether workspace groups win over organization groups.</p></figcaption></figure>

## Limits

| Limit | What to do |
| --- | --- |
| Identity provider changes apply at the next sign-in, not live | Use **Remove From Organization** for urgent removals. |
| Zenlytic sets up the identity provider connection | Contact your Zenlytic team. After setup, your admins manage group and attribute mappings themselves. |

## Related

* [Okta Zenlytic](okta_zenlytic.md)
* [Microsoft Entra Zenlytic](microsoft_entra_zenlytic.md)
* [SSO Custom Claims Reference](sso-custom-claims-reference.md)
* [Enforce SSO-Only Login](enforce-sso-only.md)

## FAQ

**I removed someone in my identity provider. Why do they still have access?**\
Identity provider changes apply at the person's next sign-in. To remove access now, use **Remove From Organization** on **Directory > Users**.

**Someone signed in and lost all their groups.**\
Your identity provider most likely sent an empty group list. Check which groups your identity provider sends for that person.

**Someone signed in but didn't join the group they should be in.**\
Check that the **Groups Field** in **Settings > Organization > SSO** matches the field name your identity provider sends groups in. If it doesn't, Zenlytic sees no group information and changes nothing. Then check that group names match exactly, including capital letters. For SAML connections, the SSO page shows what a person's last sign-in sent.

**Why does a person have a different value in one workspace?**\
For an organization attribute, that workspace usually has its own attribute with the same name (shadowed), so the organization value doesn't apply there. For Role, Department, Goal or a workspace attribute, a workspace group may set a different value. Check [Who wins when values conflict](#who-wins-when-values-conflict).

**Role, Department or Goal is grayed out for a person.**\
A group or a mapped attribute fills it. The note under the field says where the value comes from.
