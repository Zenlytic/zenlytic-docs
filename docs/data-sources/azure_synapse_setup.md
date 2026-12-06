---
description: >-
  Connect Azure Synapse to Zenlytic, authenticate securely, and test query
  access.
---

# Azure Synapse Setup

To connect Zenlytic to Azure Synapse Analytics, you'll need to configure the connection with your database credentials. Here's how to do it:

## Step 1: Gather Connection Information

You'll need the following information from your Azure Synapse workspace:

* **Server**: Your Azure Synapse server name
* **Database**: The database name
* **Username**: A database user with appropriate permissions
* **Password**: The password for the user
* **Port**: Usually 1433 (default SQL Server port)

## Step 2: Create a Database User (if needed)

If you don't have a dedicated user for Zenlytic, create one:

```sql
CREATE USER zenlytic_user WITH PASSWORD = 'your_secure_password';
GRANT CONNECT TO zenlytic_user;
GRANT SELECT ON SCHEMA::dbo TO zenlytic_user;
```

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to Settings > Data Sources
2. Click "Add Data Source"
3. Select "Azure Synapse" from the list
4. Enter the connection details:
   * **Server**: Your Azure Synapse server name
   * **Database**: Your database name
   * **Username**: Your database username
   * **Password**: Your database password
   * **Port**: 1433 (or your custom port)

![Azure Synapse Setup 1](../.gitbook/assets/azure-synapse-setup-1.png)

## Step 4: IP Allowlisting

We strongly recommend IP allowlisting, so your data warehouse accepts Zenlytic's connection only from Zenlytic's IP addresses. If the connection's credentials were ever exposed, they couldn't be used from anywhere else. Add the addresses for your Zenlytic deployment (US or EU), listed on [IP Allowlisting](../authentication-and-security/ip_allowlisting.md), to your warehouse's allowlist.

In Azure Synapse, add a firewall rule for each address in your workspace's **Networking** settings, with the same address as the start and end IP. Avoid rules that allow all IP addresses.

## Step 5: Test Your Connection

1. Click "Test Connection" to verify it works
2. If successful, click "Save"
3. You should now be able to see your Azure Synapse tables in Zenlytic

## Query Timeout and Query History

These apply to Azure Synapse connections, including Microsoft Fabric:

* **Query timeout:** Zenlytic cancels a query that runs longer than 240 seconds (4 minutes) by default.
* **Identifying Zenlytic activity:** Zenlytic's sessions show the application name `Zenlytic workspace=<workspace ID>`. Queries that start with `SELECT` or `WITH` also include a comment with the Zenlytic workspace ID and, when available, the dashboard and user IDs. Use these to attribute Zenlytic activity in your query history, for example in Fabric's query insights.

## Troubleshooting

If you encounter connection issues:

1. Verify the server name is correct
2. Check that the firewall allows connections from Zenlytic's IPs
3. Ensure the user has the necessary permissions
4. Verify the database name and credentials are correct
5. Check that Azure Synapse is running and accessible
