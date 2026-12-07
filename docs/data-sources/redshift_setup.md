---
description: >-
  Connect Amazon Redshift to Zenlytic, configure credentials, and test query
  access.
---

# Redshift Setup

To connect Zenlytic to Amazon Redshift, you'll need to configure the connection with your database credentials. Here's how to do it:

## Step 1: Gather Connection Information

You'll need the following information from your Redshift cluster:

* **Host**: Your Redshift cluster endpoint
* **Port**: Usually 5439 (default Redshift port)
* **Database**: The database name
* **Username**: The dedicated Zenlytic user you'll create in Step 2
* **Password**: The password for that user

Zenlytic signs in to Redshift with a database username and password.

## Step 2: Create a Dedicated Database User

We strongly recommend creating a dedicated, read-only user for Zenlytic instead of using a personal login or an admin account. Grant it `SELECT` only on the schemas Zenlytic needs, so the connection can read your analytics data and nothing else.

With a superuser (or a user that can create users), run:

{% code overflow="wrap" %}
```sql
CREATE USER <service_username> WITH PASSWORD 'Your_secure_password1';
GRANT USAGE ON SCHEMA public TO <service_username>;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO <service_username>;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO <service_username>;
```
{% endcode %}

Replace `<service_username>` with a name you choose for this user and `public` with each schema Zenlytic should read, and repeat the `GRANT` lines for every schema. For password requirements and other options, see Amazon Redshift's [CREATE USER](https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_USER.html) reference.

So that Zenlytic can read tables created later, give it `SELECT` on future tables in those schemas, including tables other users create. See Amazon Redshift's [ALTER DEFAULT PRIVILEGES](https://docs.aws.amazon.com/redshift/latest/dg/r_ALTER_DEFAULT_PRIVILEGES.html) reference.

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection**
3. Set **Warehouse Type** to **Redshift**
4. Enter the connection details:
   * **Host**: Your Redshift cluster endpoint (the **Endpoint** value, without the port and database)
   * **Username**: The username you created in Step 2
   * **Password**: The password you set in Step 2
   * **Database**: Your database name
   * **Port** (optional): Leave blank to use 5439, or enter your custom port
   * **Schema** (optional): Default schema. Leave blank to use the user's default.

![Redshift Setup 1](../.gitbook/assets/redshift-setup-1.png)

## Step 4: IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Redshift only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

In Redshift, the allowlist is the cluster's VPC security group. Add one inbound rule for each address:

* **Type**: Redshift (TCP, port 5439, or your custom port)
* **Source**: the address followed by `/32`, for example `<zenlytic_ip_address>/32`

Avoid rules that allow `0.0.0.0/0`, which accept connections from anywhere.

## Step 5: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your Redshift tables in Zenlytic

![Redshift Setup 2](../.gitbook/assets/redshift-setup-2.png)

## Troubleshooting

If you encounter connection issues:

1. Verify the host endpoint is correct
2. Check that the security group allows connections from Zenlytic's IPs
3. Ensure the user has the necessary permissions
4. Verify the database name and credentials are correct
