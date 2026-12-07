---
description: >-
  Connect SQL Server to Zenlytic, configure connection details, and validate
  warehouse access.
---

# Sql Server Setup

To connect Zenlytic to SQL Server, you'll need to configure the connection with your database credentials. Here's how to do it:

## Step 1: Gather Connection Information

You'll need the following information from your SQL Server instance:

* **Host**: Your SQL Server hostname or IP address
* **Port**: Usually 1433 (default SQL Server port)
* **Database**: The database name
* **Username**: The dedicated Zenlytic login you'll create in Step 2
* **Password**: The password for that login

Zenlytic signs in with SQL Server authentication (a SQL login and password), so SQL Server must allow SQL Server authentication (mixed mode). Windows authentication isn't supported. To check or change this setting, see Microsoft's guide to [changing the server authentication mode](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/change-server-authentication-mode).

## Step 2: Create a Dedicated Database User

We strongly recommend creating a dedicated, read-only login for Zenlytic instead of using a personal login or an admin account such as `sa`. Grant it `SELECT` only on the schemas Zenlytic needs, so the connection can read your analytics data and nothing else.

To create the login and user, follow Microsoft's guides to [create a login](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/create-a-login) and [create a database user](https://learn.microsoft.com/en-us/sql/relational-databases/security/authentication-access/create-a-database-user). Zenlytic needs:

* A login that uses SQL Server authentication (a login name and password), not a Windows login
* A user for that login in the database Zenlytic connects to, with the `CONNECT` permission
* `SELECT` on each schema Zenlytic should read, for example:

{% code overflow="wrap" %}
```sql
GRANT SELECT ON SCHEMA::dbo TO <service_username>;
```
{% endcode %}

Replace `<service_username>` with the name you chose for the database user and `dbo` with each schema Zenlytic should read.

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection**
3. Set **Warehouse Type** to **SQL Server**
4. Enter the connection details:
   * **Host**: Your SQL Server hostname
   * **Username**: The login name you created in Step 2
   * **Password**: The password you set in Step 2
   * **Database**: Your database name
   * **Port** (optional): Leave blank to use 1433, or enter your custom port
   * **Schema** (optional): Default schema. Leave blank to use the user's default.

Zenlytic always encrypts its connection to SQL Server. Under **Advanced Settings**, **Do Not Trust Server Certificate (Secure Mode)** controls whether Zenlytic also checks your server's certificate:

* **On (default, recommended):** Zenlytic checks that your server's certificate is valid and issued by a trusted certificate authority. Keep this on when your server has a certificate from a trusted authority.
* **Off:** Zenlytic accepts the server's certificate without checking it. Turn this off only if your server uses a self-signed certificate.

![Sql Server Setup 1](../.gitbook/assets/sql-server-setup-1.png)

## Step 4: IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your SQL Server only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

Do this wherever your server controls inbound traffic, for example Windows Firewall, your cloud firewall, or your security group (port 1433, or your custom port). Avoid rules that allow `0.0.0.0/0`, which accept connections from anywhere.

## Step 5: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your SQL Server tables in Zenlytic

## Troubleshooting

If you encounter connection issues:

1. Verify the host and port are correct
2. Check that the firewall allows connections from Zenlytic's IPs
3. Ensure the user has the necessary permissions
4. Verify the database name and credentials are correct
5. Check that SQL Server is configured to accept remote connections
6. If you use a named instance, enter the instance's TCP port in **Port**. Zenlytic connects by host and port, not by instance name.
7. If you see a certificate error, check the **Do Not Trust Server Certificate (Secure Mode)** setting above
