---
description: >-
  Connect PostgreSQL to Zenlytic, supply database credentials, and verify schema
  access.
---

# Postgres Setup

To connect Zenlytic to PostgreSQL, you'll need to configure the connection with your database credentials. Here's how to do it:

## Step 1: Gather Connection Information

You'll need the following information from your PostgreSQL database:

* **Host**: Your PostgreSQL server hostname or IP address
* **Port**: Usually 5432 (default PostgreSQL port)
* **Database**: The database name
* **Username**: The dedicated Zenlytic user you'll create in Step 2
* **Password**: The password for that user

Zenlytic signs in to PostgreSQL with a database username and password. If your database isn't reachable from the internet, Zenlytic can connect through an SSH tunnel. See [Connect through an SSH tunnel](#connect-through-an-ssh-tunnel-optional).

## Step 2: Create a Dedicated Database User

We strongly recommend creating a dedicated, read-only user for Zenlytic instead of using a personal login or an admin account. Grant it `SELECT` only on the schemas Zenlytic needs, so the connection can read your analytics data and nothing else.

With a user that can create roles, run:

{% code overflow="wrap" %}
```sql
CREATE USER <service_username> WITH PASSWORD 'your_secure_password';
GRANT CONNECT ON DATABASE your_database TO <service_username>;
GRANT USAGE ON SCHEMA public TO <service_username>;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO <service_username>;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO <service_username>;
```
{% endcode %}

Replace `<service_username>` with a name you choose for this user, `your_database` with your database name, and `public` with each schema Zenlytic should read, repeating the schema lines for every schema. For other options, see PostgreSQL's [CREATE ROLE](https://www.postgresql.org/docs/current/sql-createrole.html) reference.

So that Zenlytic can read tables created later, give it `SELECT` on future tables in those schemas, including tables other roles create. See PostgreSQL's [ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html) reference.

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection**
3. Set **Warehouse Type** to **Postgres**
4. Enter the connection details:
   * **Host**: Your PostgreSQL server hostname
   * **Username**: The username you created in Step 2
   * **Password**: The password you set in Step 2
   * **Database**: Your database name
   * **Port** (optional): Leave blank to use 5432, or enter your custom port
   * **Schema** (optional): Default schema. Leave blank to use the user's default.

![Postgres Setup 1](../.gitbook/assets/postgres-setup-1.png)

## Step 4: IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Postgres only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

Do this wherever your database controls inbound traffic, for example your cloud firewall or security group (port 5432, or your custom port), and `pg_hba.conf` if you manage it yourself. Avoid rules that allow `0.0.0.0/0`, which accept connections from anywhere.

If you connect through an SSH tunnel, allowlist these addresses on the SSH host instead.

## Step 5: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your PostgreSQL tables in Zenlytic

## Connect through an SSH tunnel (optional)

If your database is in a private network, Zenlytic can reach it through an SSH host (a bastion or jump host) that can reach the database. Zenlytic opens an SSH connection to that host and connects to the database from there.

1. On the SSH host, create a user for Zenlytic and authorize a key pair for it. Follow your SSH host's or cloud provider's documentation, or OpenSSH's [ssh-keygen](https://man.openbsd.org/ssh-keygen) manual. Zenlytic accepts RSA and Ed25519 private keys.
2. Allow inbound SSH to the SSH host from Zenlytic's IP addresses only (see [IP Allowlisting](#step-4-ip-allowlisting)), and allow the database to accept connections from the SSH host.
3. In the connection's **Advanced Settings**, fill in:
   * **SSH Tunnel Host**: The SSH host's address
   * **SSH Tunnel User**: The user you created on the SSH host
   * **SSH Tunnel Private Key**: The private key, including its `-----BEGIN` and `-----END` lines
   * **SSH Tunnel Password**: Use only instead of a private key. We recommend a private key.
   * **SSH Tunnel Port** (optional): Leave blank to use 22
4. Set **Host** and **Port** to the database's address as the SSH host sees it.

## Troubleshooting

If you encounter connection issues:

1. Verify the host and port are correct
2. Check that the firewall allows connections from Zenlytic's IPs
3. Ensure the user has the necessary permissions
4. Verify the database name and credentials are correct
5. Check that PostgreSQL is configured to accept remote connections
