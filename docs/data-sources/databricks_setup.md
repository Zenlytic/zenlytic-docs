---
description: >-
  Connect a Databricks SQL warehouse to Zenlytic and verify access to your
  catalogs and tables.
---

# Databricks Setup

Zenlytic connects to a Databricks SQL warehouse with a personal access token. We recommend creating that token for a service principal dedicated to Zenlytic, with read-only access to the data Zenlytic needs, rather than for a person's own Databricks account. Here's how to do it:

## Step 1: Create a Service Principal for Zenlytic (recommended)

A service principal is a Databricks identity for applications. Using one for Zenlytic keeps its access separate from any person's account: it keeps working when people change roles or leave, and you can see and revoke Zenlytic's access on its own.

A workspace admin can create one by following Databricks' guide to [service principals](https://docs.databricks.com/aws/en/admin/users-groups/service-principals). Zenlytic needs the service principal to have:

* The **Databricks SQL access** entitlement
* The **Can use** permission on the SQL warehouse Zenlytic will use
* Read-only access to the data Zenlytic should query. With Unity Catalog, that's `USE CATALOG` on the catalog and `USE SCHEMA` and `SELECT` on each schema. See Databricks' guide to [managing Unity Catalog privileges](https://docs.databricks.com/aws/en/data-governance/unity-catalog/manage-privileges/).

Don't grant write privileges or admin rights: Zenlytic only needs to read your data.

## Step 2: Create a Personal Access Token

Create a personal access token for the service principal, or, if you can't use a service principal, for a Databricks user that has only the access described in Step 1. Follow Databricks' guide to [personal access tokens](https://docs.databricks.com/aws/en/dev-tools/auth/pat). Copy the token when it's created.

Set an expiration date on the token. Before it expires, create a new token, paste it into **Personal Access Token** in your Zenlytic connection, and save.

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

## IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Databricks only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.

In Databricks, a workspace admin adds these addresses to the workspace's IP access lists.

## Step 6: Test Your Connection

1. Click **Test Database Connection** to verify it works
2. If successful, click **Save**
3. You should now be able to see your Databricks tables in Zenlytic
