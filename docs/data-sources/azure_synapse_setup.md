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

We strongly recommend a dedicated, read-only identity for Zenlytic instead of a personal login or an admin account. Grant it `SELECT` only on the schemas Zenlytic needs, so the connection can read your analytics data and nothing else.

### Microsoft Entra Service Principal (recommended)

1. In the Microsoft Entra admin center, go to **App registrations** and create a new registration, for example `zenlytic`. Copy its **Application (client) ID**.
2. In the app registration, open **Certificates & secrets** and create a new client secret. Copy the secret's **Value** (not its ID). You can't see the value again after you leave the page.
3. Connect to your Synapse database as a Microsoft Entra admin and create a user for the application, using the app registration's name:

{% code overflow="wrap" %}
```sql
CREATE USER [zenlytic] FROM EXTERNAL PROVIDER;
GRANT SELECT ON SCHEMA::dbo TO [zenlytic];
```
{% endcode %}

Replace `dbo` with each schema Zenlytic should read, repeating the `GRANT` line for every schema. For a Microsoft Fabric warehouse, give the service principal access to the warehouse by following Microsoft's documentation for service principals in Fabric.

Client secrets expire. Before yours does, create a new secret, enter it in Zenlytic, save the connection, and then delete the old secret.

### Microsoft Entra Password

Connect to your Synapse database as a Microsoft Entra admin and create a user for a dedicated Microsoft Entra account (not a person's own account):

{% code overflow="wrap" %}
```sql
CREATE USER [zenlytic@yourcompany.com] FROM EXTERNAL PROVIDER;
GRANT SELECT ON SCHEMA::dbo TO [zenlytic@yourcompany.com];
```
{% endcode %}

The account must not require multi-factor authentication.

### Password (SQL authentication)

Connect to the `master` database and create a login:

{% code overflow="wrap" %}
```sql
CREATE LOGIN zenlytic_user WITH PASSWORD = 'your_secure_password';
```
{% endcode %}

Then connect to your database and create a user for that login:

{% code overflow="wrap" %}
```sql
CREATE USER zenlytic_user FOR LOGIN zenlytic_user;
GRANT CONNECT TO zenlytic_user;
GRANT SELECT ON SCHEMA::dbo TO zenlytic_user;
```
{% endcode %}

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

## Step 4: Configure Firewall Rules

Make sure your Azure Synapse firewall allows connections from Zenlytic's IP addresses:

* **184.73.175.163**
* **18.209.132.30**

## Step 5: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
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
6. For **Microsoft Entra Service Principal**, check that you entered the client secret's value (not its ID) and that it hasn't expired
