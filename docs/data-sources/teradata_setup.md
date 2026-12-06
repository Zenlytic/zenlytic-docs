---
description: >-
  Connect Teradata to Zenlytic and verify access to your database.
---

# Teradata Setup

To connect Zenlytic to Teradata, gather the connection details from your database administrator.

## Create a dedicated user for Zenlytic

Zenlytic signs in to Teradata with a database username and password. We recommend creating a dedicated user for Zenlytic instead of using a person's login, and granting it read access only to the data you want to query in Zenlytic. That way you can manage, audit or revoke Zenlytic's access without affecting anyone else.

For example, as a user who can create users and grant access:

{% code overflow="wrap" %}
```sql
CREATE USER zenlytic_user FROM <parent_database> AS
  PERM = 0,
  PASSWORD = "<secure_password>";

GRANT SELECT ON <your_database> TO zenlytic_user;
```
{% endcode %}

Repeat the `GRANT SELECT` statement for each database you want to query in Zenlytic.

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

## Troubleshooting

If the test fails, check the host and port, confirm the credentials and database name, and verify that the user can access the tables you intend to use. If your network restricts incoming connections, allow the addresses for your Zenlytic deployment listed in [IP Whitelisting](../authentication-and-security/ip_whitelisting.md), then test again.
