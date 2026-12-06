---
description: >-
  Connect a Databricks SQL warehouse to Zenlytic and verify access to your
  catalogs and tables.
---

# Databricks Setup

Zenlytic connects to a Databricks SQL warehouse with a personal access token. We recommend creating that token for a service principal dedicated to Zenlytic, with read-only access to the data Zenlytic needs, rather than for a person's own Databricks account. Here's how to do it:

## Step 1: Create a Service Principal for Zenlytic (recommended)

A service principal is a Databricks identity for applications. Using one for Zenlytic keeps its access separate from any person's account: it keeps working when people change roles or leave, and you can see and revoke Zenlytic's access on its own.

A workspace admin can set it up:

1. In your Databricks workspace, add a service principal (for example, named "Zenlytic") in the workspace admin settings under service principals.
2. Give the service principal the **Databricks SQL access** entitlement.
3. On the SQL warehouse Zenlytic will use, give the service principal the **Can use** permission.
4. Grant the service principal read-only access to the data Zenlytic should query. With Unity Catalog, for example:

{% code overflow="wrap" %}
```sql
GRANT USE CATALOG ON CATALOG my_catalog TO `<service-principal-application-id>`;
GRANT USE SCHEMA ON SCHEMA my_catalog.my_schema TO `<service-principal-application-id>`;
GRANT SELECT ON SCHEMA my_catalog.my_schema TO `<service-principal-application-id>`;
```
{% endcode %}

Replace `my_catalog`, `my_schema`, and `<service-principal-application-id>` with your own values. Don't grant write privileges or admin rights: Zenlytic only needs to read your data.

## Step 2: Create a Personal Access Token

If you created a service principal, create the personal access token for the service principal, following Databricks' documentation on personal access tokens for service principals. Copy the token when it's created.

If you can't use a service principal, create a token for a Databricks user that has only the access described in Step 1:

1. Log into your Databricks workspace
2. Go to User Settings (click your username in the top right)
3. Click on "Developer" tab
4. Click "Generate New Token"
5. Give it a name (e.g., "Zenlytic Integration")
6. Set an expiration date
7. Click "Generate"
8. Copy the token (you won't be able to see it again)

Either way, set an expiration date and replace the token in Zenlytic before it expires.

![Databricks Setup 1](../.gitbook/assets/databricks-setup-1.png)

## Step 3: Get Your Server Hostname

1. In your Databricks workspace, look at the URL in your browser
2. It should look like: `https://your-workspace.cloud.databricks.com`
3. Copy the hostname without `https://`, for example `your-workspace.cloud.databricks.com`. You can also copy it from **Server hostname** in your SQL warehouse's Connection Details (see Step 5).

![Databricks Setup 1](../.gitbook/assets/databricks-setup-1.png)

## Step 4: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection** and set **Warehouse Type** to **Databricks**
3. Enter the connection details:
   * **Server Hostname**: Your Databricks workspace hostname, without `https://`
   * **HTTP Path**: Usually `/sql/1.0/warehouses/<warehouse-id>`
   * **Personal Access Token**: The token you created

![Databricks Setup 2](../.gitbook/assets/databricks-setup-2.png)

## Step 5: Configure HTTP Path

To find your HTTP path:

1. Go to SQL Warehouses in Databricks
2. Click on your warehouse
3. Look for the "Connection Details" section
4. Copy the HTTP Path

![Databricks Setup 3](../.gitbook/assets/databricks-setup-3.png)

## IP Whitelisting

If you use IP whitelisting in your data warehouse, whitelist the following IP addresses:

```
184.73.175.163 
18.209.132.30
```

## Step 6: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your Databricks tables in Zenlytic
