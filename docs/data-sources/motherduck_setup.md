---
description: >-
  Connect MotherDuck to Zenlytic, provide credentials, and verify access to
  DuckDB data.
---

# Motherduck Setup

To connect Zenlytic to MotherDuck, you'll configure the connection using a service token. We recommend creating the token for an account used only by Zenlytic, rather than a person's own MotherDuck account, so Zenlytic's access doesn't depend on one employee and you can revoke it on its own. Here's how to do it:

## Step 1: Create a Service Token

Follow MotherDuck's [authentication guide](https://motherduck.com/docs/key-tasks/authenticating-and-connecting-to-motherduck/authenticating-to-motherduck/) to create an access token, and copy it when MotherDuck shows it. You'll paste it into the **Service token** field in Zenlytic. To create the token for an account used only by Zenlytic, see MotherDuck's guide to [service accounts](https://motherduck.com/docs/key-tasks/service-accounts-guide/create-and-configure-service-accounts/).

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
