---
description: >-
  Connect MotherDuck to Zenlytic, provide credentials, and verify access to
  DuckDB data.
---

# Motherduck Setup

To connect Zenlytic to MotherDuck, you'll configure the connection using a service token. We recommend creating the token for an account used only by Zenlytic, rather than a person's own MotherDuck account, so Zenlytic's access doesn't depend on one employee and you can revoke it on its own. Here's how to do it:

## Step 1: Create a Service Token

1. Log into your MotherDuck account
2. Go to Settings > Service Tokens
3. Click "Create Service Token"
4. Give it a name (e.g., "Zenlytic Integration")
5. Set appropriate permissions (read access to your databases)
6. Click "Create"
7. Copy the token (you won't be able to see it again)

Anyone with this token can access your MotherDuck data. Store it securely, and don't share it outside the Zenlytic connection settings.

## Step 2: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection** and set **Warehouse Type** to **DuckDB (Motherduck)**
3. Enter the connection details:
   * **Service token**: The token you generated
   * **Database**: The MotherDuck database Zenlytic should query (required)

![Motherduck Setup 1](../.gitbook/assets/motherduck-setup-1.png)

## Step 3: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your MotherDuck tables in Zenlytic

## Troubleshooting

If you encounter connection issues:

1. Verify the service token is correct
2. Check that the token has the necessary permissions
3. Ensure the database name is correct
4. Verify your MotherDuck account is active
