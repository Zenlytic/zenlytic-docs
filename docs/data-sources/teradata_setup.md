---
description: >-
  Connect Teradata to Zenlytic and verify access to your database.
---

# Teradata Setup

To connect Zenlytic to Teradata, gather the connection details from your database administrator.

## Create a dedicated user for Zenlytic

Zenlytic signs in to Teradata with a database username and password. We recommend creating a dedicated user for Zenlytic instead of using a person's login, and granting it read access only to the data you want to query in Zenlytic. That way you can manage, audit or revoke Zenlytic's access without affecting anyone else.

Follow Teradata's guide to [creating user accounts](https://docs.teradata.com/r/Enterprise_IntelliFlex_VMware/Database-Administration/Working-with-Users-Roles-and-Profiles-Operational-DBAs/Creating-User-Accounts) to create the user, then grant it `SELECT` on each database you want to query in Zenlytic.

## Gather connection information

* **Host**: Your Teradata hostname or IP address
* **Database**: The database to connect to
* **Username and password**: The credentials of the dedicated Zenlytic user
* **Port (optional)**: Leave blank to use the default, 1025
* **Schema (optional)**: Leave blank to use the user's default schema

## Add the data source

1. In Zenlytic, go to **Settings > Database Connections**.
2. Click **Create New Database Connection** and set **Warehouse Type** to **Teradata**.
3. Enter the connection details.
4. Click **Test Database Connection**. A successful test confirms that Zenlytic can reach and authenticate to Teradata.
5. Click **Save**.

## IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Teradata only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

## Troubleshooting

If the test fails, check the host and port, confirm the credentials and database name, and verify that the user can access the tables you intend to use. If your network restricts incoming connections, confirm that the addresses for your Zenlytic deployment listed on [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) are on your allowlist, then test again.
