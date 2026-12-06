---
description: >-
  Connect Snowflake to Zenlytic with the right role, warehouse, database, and
  authentication settings.
---

# Snowflake Setup

> Connect your Snowflake data warehouse to Zenlytic

This document will help you connect your Snowflake data warehouse to Zenlytic to access modern, LLM-powered business intelligence.

## Authentication method

In **Settings > Database Connections**, choose how Zenlytic signs in to Snowflake with the **Credential Type** field:

* **Key Pair (recommended):** Zenlytic signs in as a Snowflake user with a private key you generate. See [Key-pair authentication](#key-pair-authentication-recommended).
* **Password:** Zenlytic signs in as a Snowflake user with a username and password. See [Password](#password).
* **SSO:** each Zenlytic user signs in to Snowflake with their own Microsoft Entra or Okta account, so Snowflake applies that person's own permissions. For Microsoft Entra, see [Snowflake with Microsoft Entra](../authentication-and-security/microsoft_entra_snowflake/README.md).

**Credential Type** defaults to **Password**.

## Connection Name

First, you'll name your connection. This name is how Zenlytic's [model](../data-modeling/model.md) connects the credentials you'll enter in the next step to your data warehouse. You can name the credential whatever you want, but we usually recommend naming it something like `my_company_name` to keep things simple.

## Account

The account in Snowflake is how we know which Snowflake warehouse to connect to. To get this value look at the URL for your Snowflake (e.g. `https://blah12345.us-east-1.snowflakecomputing.com/console`) and take the part after `https://` and before `snowflakecomputing.com`.

![Snowflake Setup 1](../.gitbook/assets/snowflake-setup-1.png)

In this example, you'd enter `blah12345.us-east-1` for your account.

## Username

This is the username of your user in Snowflake. This can be found in the upper right hand of the page when you're logged in.

![Snowflake Setup 2](../.gitbook/assets/snowflake-setup-2.png)

In this example, the username is `pblankley`

## Password

Use this field when **Credential Type** is **Password**. Enter the password of the Snowflake user above.

Password sign-in is the alternative method. Use [key-pair authentication](#key-pair-authentication-recommended) when you can.

## Warehouse

Warehouses in Snowflake are units of compute, not a place to store data. The default warehouse is `COMPUTE_WH`, but you can use whichever warehouse you want. If you leave this field blank, Zenlytic uses `COMPUTE_WH`. To see warehouse options for your role, select from the drop-down in the Snowflake UI.

![Snowflake Setup 3](../.gitbook/assets/snowflake-setup-3.png)

In this example, we'll use the `REPORT_WH` warehouse.

## Database

Here you'll select the snowflake database you want to use as a default in Zenlytic. You can always use data from other databases. This one just acts as a default. You can also see database options in the drop-down in the Snowflake UI.

![Snowflake Setup 3](../.gitbook/assets/snowflake-setup-3.png)

In this example, we're using the `ZENLYTIC` database.

## Role (optional)

The role in Snowflake is the set of permissions you want your user to have. This field is optional, and if you leave it blank, Snowflake will use your user's default role. You can find roles your user has access to in the upper right of the Snowflake UI.

![Snowflake Setup 3](../.gitbook/assets/snowflake-setup-3.png)

In this example, we're using the `REPORTER` role. Note: if the role you select doesn't have access to certain data in your warehouse, Zenlytic will be unable to access that data as well.

## Schema (optional)

This is the schema you want to use as a default. This field is optional and is usually left blank.

## Key-pair authentication (recommended)

With key-pair authentication, Zenlytic signs in to Snowflake with a private key instead of a password. You generate the key pair yourself, add the public key to the Snowflake user, and paste the private key into Zenlytic. Zenlytic does not provide a public key. For more detail, see Snowflake's [key-pair authentication guide](https://docs.snowflake.com/en/user-guide/key-pair-auth).

### Step 1: Generate a key pair

Run these commands on a computer with OpenSSL installed.

To create an unencrypted private key:

{% code overflow="wrap" %}
```bash
openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt
```
{% endcode %}

To create an encrypted private key instead, use the command below. OpenSSL asks for a passphrase. Keep it, because you'll enter it in Zenlytic.

{% code overflow="wrap" %}
```bash
openssl genrsa 2048 | openssl pkcs8 -topk8 -v2 des3 -inform PEM -out rsa_key.p8
```
{% endcode %}

Then create the public key from the private key:

{% code overflow="wrap" %}
```bash
openssl rsa -in rsa_key.p8 -pubout -out rsa_key.pub
```
{% endcode %}

Store `rsa_key.p8` somewhere secure. Anyone with the private key (and its passphrase, if it has one) can sign in to Snowflake as this user.

### Step 2: Add the public key to the Snowflake user

Open `rsa_key.pub` and copy the key text without the `-----BEGIN PUBLIC KEY-----` and `-----END PUBLIC KEY-----` lines. Then, with a role that can modify the user (such as `SECURITYADMIN`), run:

{% code overflow="wrap" %}
```sql
ALTER USER zenlytic_user SET RSA_PUBLIC_KEY='MIIBIjANBgkqh...';
```
{% endcode %}

Replace `zenlytic_user` with the Snowflake user Zenlytic connects as, and `MIIBIjANBgkqh...` with your full public key.

To confirm the key is set, run:

{% code overflow="wrap" %}
```sql
DESC USER zenlytic_user;
```
{% endcode %}

The `RSA_PUBLIC_KEY_FP` property shows the key's fingerprint.

### Step 3: Enter the private key in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections** and open your Snowflake connection, or click **Create New Database Connection** and set **Warehouse Type** to **Snowflake**.
2. Set **Credential Type** to **Key Pair**.
3. In **Private Key**, paste the entire contents of `rsa_key.p8`, including the `-----BEGIN` and `-----END` lines.
4. If the private key is encrypted, enter its passphrase in **Private Key Password**. Leave this field blank for an unencrypted key.
5. Fill in the other connection fields, click **Test Database Connection**, and then click **Save**.

Zenlytic accepts private keys that start with `-----BEGIN PRIVATE KEY-----` (unencrypted), `-----BEGIN ENCRYPTED PRIVATE KEY-----` (encrypted, with its passphrase), or `-----BEGIN RSA PRIVATE KEY-----`.

{% hint style="info" %}
If Zenlytic shows **Zenlytic could not connect to your database**, check that:

* the private key includes its `-----BEGIN` and `-----END` lines.
* **Private Key Password** is filled in for an encrypted key, matches its passphrase, and is blank for an unencrypted key.
* the public key set on the Snowflake user belongs to this private key.
{% endhint %}

### Rotate the key

A Snowflake user can hold two public keys at once, so you can rotate without downtime:

1. Generate a new key pair and set the new public key with `ALTER USER zenlytic_user SET RSA_PUBLIC_KEY_2='MIIB...';`.
2. Paste the new private key into Zenlytic and click **Save**.
3. Remove the old key with `ALTER USER zenlytic_user UNSET RSA_PUBLIC_KEY;`.

## IP Whitelisting

If you use IP whitelisting in your data warehouse, whitelist the following IP addresses:

```
184.73.175.163 
18.209.132.30
```

## I need to create a user for Zenlytic

Look at this section if you need to create a new user for Zenlytic to use when accessing Snowflake.

### Step 1: Create a Snowflake User

With a role that can create users (such as `USERADMIN` or `SECURITYADMIN`), create a service user for Zenlytic and give it a role:

{% code overflow="wrap" %}
```sql
CREATE USER zenlytic_user
  TYPE = SERVICE
  DEFAULT_ROLE = <your_role_name>
  DEFAULT_WAREHOUSE = <your_warehouse_name>;

GRANT ROLE <your_role_name> TO USER zenlytic_user;
```
{% endcode %}

A `SERVICE` user has no password. Add its public key as described in [Key-pair authentication](#key-pair-authentication-recommended).

If you need to use password authentication instead, create the user with `TYPE = LEGACY_SERVICE` (or as a regular person user) and set a secure password:

{% code overflow="wrap" %}
```sql
CREATE USER zenlytic_user
  TYPE = LEGACY_SERVICE
  PASSWORD = '<secure_password>'
  DEFAULT_ROLE = <your_role_name>
  DEFAULT_WAREHOUSE = <your_warehouse_name>;

GRANT ROLE <your_role_name> TO USER zenlytic_user;
```
{% endcode %}

### Step 2: Grant Permissions

Run the following SQL commands to grant necessary permissions:

{% code overflow="wrap" %}
```sql
-- Grant usage on warehouse
GRANT USAGE ON WAREHOUSE <your_warehouse_name> TO ROLE <your_role_name>;

-- Grant usage on database
GRANT USAGE ON DATABASE <your_database_name> TO ROLE <your_role_name>;

-- Grant usage on schema
GRANT USAGE ON SCHEMA <your_database_name>.<your_schema_name> TO ROLE <your_role_name>;

-- Grant select on all tables in schema
GRANT SELECT ON ALL TABLES IN SCHEMA <your_database_name>.<your_schema_name> TO ROLE <your_role_name>;
```
{% endcode %}

## Advanced Settings

_You can ignore this section if you're not using a Snowflake Share directly._

Advanced settings in Snowflake deal with situations where you're running analysis directly on data you've received via a Snowflake Share.

**Zenlytic Database Name**

Create a database and enter that database name (e.g. `zenlytic_database`)

**Zenlytic Schema Name**

Create a schema and enter that schema name (e.g. `zenlytic_schema`)
