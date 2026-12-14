---
description: >-
  Connect Azure Synapse to Zenlytic, authenticate securely, and test query
  access.
---

# Azure Synapse Setup

To connect Zenlytic to Azure Synapse Analytics, you'll need to configure the connection with your database credentials. Here's how to do it:

## Authentication method

In the connection form, choose how Zenlytic signs in to Azure Synapse with the **Credential Type** field:

* **Microsoft Entra Service Principal (recommended):** Zenlytic signs in as a Microsoft Entra application with a client ID and client secret. The identity isn't tied to a person, isn't affected by a person's password changes or MFA, and can be limited to exactly the data Zenlytic needs. See [Microsoft Entra Service Principal](#microsoft-entra-service-principal-recommended).
* **Microsoft Entra Password:** Zenlytic signs in as a Microsoft Entra user with a username and password. This doesn't work for accounts that require multi-factor authentication. See [Microsoft Entra Password](#microsoft-entra-password).
* **Password:** Zenlytic signs in as a SQL user with a username and password. See [Password (SQL authentication)](#password-sql-authentication).

## Step 1: Gather Connection Information

You'll need the following information from your Azure Synapse workspace:

* **Host**: Your Azure Synapse server name, for example your SQL endpoint
* **Database**: The database name
* **Port**: Usually 1433 (default SQL Server port)
* The credentials for the method you chose, which you'll create in Step 2

## Step 2: Create a Dedicated Identity for Zenlytic

We strongly recommend a dedicated, read-only identity for Zenlytic instead of a personal login or an admin account. Grant it `SELECT` only on the schemas Zenlytic needs, so the connection can read your analytics data and nothing else. For example, to let the user read the `dbo` schema:

{% code overflow="wrap" %}
```sql
GRANT SELECT ON SCHEMA::dbo TO [<service_username>];
```
{% endcode %}

Replace `<service_username>` with the name of the database user you create for Zenlytic and `dbo` with each schema Zenlytic should read.

### Microsoft Entra Service Principal (recommended)

Register an application for Zenlytic in Microsoft Entra ID and create a client secret for it, following Microsoft's guides to [register an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app) and [add a client secret](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials). Copy the application's **Application (client) ID** and the secret's **Value** (not its Secret ID); you'll enter both in Zenlytic.

Then create a database user for the application and grant it read access, following Microsoft's guide to [Microsoft Entra authentication for Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/active-directory-authentication). For a Microsoft Fabric warehouse, follow Microsoft's guide to [service principals in Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/service-principals) instead.

Client secrets expire. Before yours does, create a new secret, paste its value into **Client Secret** in Zenlytic, and save the connection. Then delete the old secret.

### Microsoft Entra Password

Use a dedicated Microsoft Entra account for Zenlytic (not a person's own account), and create a database user for it with read access, following Microsoft's guide to [Microsoft Entra authentication for Synapse SQL](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/active-directory-authentication).

The account must not require multi-factor authentication.

### Password (SQL authentication)

Create a SQL login and a database user for it, following Microsoft's guide to [SQL authentication in Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/sql-authentication). Give the user the `CONNECT` permission and `SELECT` on the schemas Zenlytic should read.

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection**
3. Set **Warehouse Type** to **Azure Synapse (Fabric)**
4. Enter the connection details:
   * **Credential Type**: The method you chose in [Authentication method](#authentication-method)
   * **Host**: Your Azure Synapse server name
   * For **Microsoft Entra Service Principal**: **Client ID** (the Application (client) ID) and **Client Secret** (the secret's value). You don't need to enter a tenant ID.
   * For **Microsoft Entra Password** or **Password**: **Username** and **Password**
   * **Database**: Your database name
   * **Port** (optional): Leave blank to use 1433, or enter your custom port
   * **Schema** (optional): Default schema. Leave blank to use the user's default.

Zenlytic always encrypts its connection. Under **Advanced Settings**, keep **Do Not Trust Server Certificate (Secure Mode)** on (the default), so Zenlytic checks that the server's certificate is valid. Turn it off only if your server uses a self-signed certificate.

![Azure Synapse Setup 1](../.gitbook/assets/azure-synapse-setup-1.png)

## Step 4: IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Azure Synapse only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

In Azure Synapse, add a firewall rule for each address in your workspace's **Networking** settings, with the same address as the start and end IP. Avoid rules that allow all IP addresses.

## Step 5: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your Azure Synapse tables in Zenlytic

## Query Timeout and Query History

These apply to Azure Synapse connections, including Microsoft Fabric:

* **Query timeout:** Zenlytic cancels a query that runs longer than 240 seconds (4 minutes) by default.
* **Timeout message:** When a query is stopped for running too long, Zenlytic shows: "This query took too long to run and was stopped. Try narrowing it with a shorter date range, fewer columns or more filters."
* **Identifying Zenlytic activity:** Zenlytic's sessions show the application name `Zenlytic workspace=<workspace ID>`. Queries that start with `SELECT` or `WITH` also include a comment with the Zenlytic workspace ID and, when available, the dashboard and user IDs. Use these to attribute Zenlytic activity in your query history, for example in Fabric's query insights.

## Troubleshooting

If you encounter connection issues:

1. Verify the server name is correct
2. Check that the firewall allows connections from Zenlytic's IPs
3. Ensure the user has the necessary permissions
4. Verify the database name and credentials are correct
5. Check that Azure Synapse is running and accessible
6. For **Microsoft Entra Service Principal**, check that you entered the client secret's value (not its ID) and that it hasn't expired
