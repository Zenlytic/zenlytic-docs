# Overview

Use the Zenlytic API to manage your organization and workspaces programmatically. Endpoints are organized into two scopes — organization-wide and single-workspace — each requiring a differently-scoped personal access token; see [Authentication](#authentication) below, and the API Reference for the full endpoint breakdown.

## Authentication

Personal access tokens (PATs) authenticate API requests to Zenlytic on behalf of your user account, without requiring an interactive login for each request. Use a PAT for scripts, CI pipelines, BI tool integrations, and other automated access to the Zenlytic API.

### Creating a Personal Access Token

{% hint style="info" %}
Creating, viewing, and revoking personal access tokens requires the [Admin or Organization Admin role](../docs/zenlytic-ui/user_roles.md) in the workspace you're doing it from. If you don't have this role, the **API Access** item won't appear in your user menu, and the Personal Access Tokens page isn't reachable even by direct link.

If your organization requires SSO, sign in through your organization's SSO provider before creating a token.
{% endhint %}

A token's scope is fixed at creation time, based on your role in the workspace you're creating it from — it has nothing to do with which endpoint you later call. If you hold the Org Admin role there, the token you create is org-wide; otherwise it's scoped to that workspace only. Two tokens can look identical — same format, same header — while one reaches your whole organization and the other reaches a single workspace, so confirm your role before creating a token, or call `GET /me` afterward to check what you actually got.

1. Click your user avatar/name in the bottom-left corner of the navigation bar.
2.  Select **API Access** from the user menu.

    ![](.gitbook/assets/pat-user-menu.png)
3. On the Personal Access Tokens page, click **Create Token**.
4.  Enter a descriptive name for the token so you can identify its purpose later.

    ![](.gitbook/assets/pat-create-token-modal.png)
    
    Select "All Workspaces" from the dropdown if you're an org admin to gain access to the org admin APIs.

    ![](.gitbook/assets/pat-create-token-modal-select-workspace-scope.png)

5. Click **Create**. Your new token displays once.
6. Copy the token immediately and store it somewhere secure, such as a secrets manager or password manager. Zenlytic does not store the raw token, and you cannot view it again after closing this dialog.

### Discovering Your Token's Scope

A PAT's reach — a single workspace or your entire organization — isn't visible from the token itself or from anything in your request. Before building against a new token, call `GET /me` to see what it can actually do:

```bash
curl -H "Authorization: Bearer <your_personal_access_token>" \
  https://api-external.zenlytic.com/api/v2/me
```

It returns the calling token's organization and the workspaces it can see — one workspace for an admin-scoped token, or every workspace in the organization for an org admin token. `/me` only accepts PAT authentication; it isn't reachable using an interactive session login.

| Scope         | Access                                                                                                                                                                                                                                                                                                    |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Admin**     | Tied to the workspace that was active when you created the token. Has the same permissions as your user account within that workspace.                                                                                                                                                                  |
| **Org admin** | Org-wide. Authenticates requests across every workspace in your organization; the organization is derived from the token, never from anything you pass in. Since org admins also have admin permissions in every workspace, an org admin token can additionally call every admin-scoped endpoint too. |

### Managing Existing Tokens

The Personal Access Tokens page lists all tokens associated with your account, including their name and creation date.

Tokens are identified only by name and metadata. The raw token value is never shown again after creation, so keep your own record of which token is used where.

### Revoking a Token

1. Go to **API Access**
2. Find the token to revoke in the list and click the delete (trash) icon.
3. Confirm the deletion in the dialog.

This action is immediate and permanent. Once deleted:

* The token can no longer authenticate; future API requests using it are rejected.
* You cannot view or restore the token.
