---
description: >-
  Create a BigQuery service account, connect it in Zenlytic, and verify
  warehouse access.
---

# Bigquery Setup

To connect Zenlytic to BigQuery, you'll give Zenlytic access through a Google Cloud service account dedicated to Zenlytic, with read-only access to your data.

## Authentication method

In the BigQuery connection settings, choose how Zenlytic signs in to Google Cloud with the **Authentication Method** field:

* **Workload Identity Federation (recommended):** Zenlytic signs in with short-lived credentials, so there's no long-lived service account key to store, rotate, or leak. Setup takes a few extra steps in Google Cloud and is enabled together with your Zenlytic contact. See [Workload Identity Federation to connect to BigQuery](../authentication-and-security/google_workload_identity_federation.md).
* **Service Account:** Zenlytic signs in with a JSON key for a service account. Follow the steps below.

If you leave **Authentication Method** blank, Zenlytic uses **Service Account**.

## Step 1: Create a Service Account

Create a service account used only by Zenlytic, rather than reusing an existing account or a person's login. This keeps Zenlytic's access separate, so you can see what it does and revoke it on its own.

Follow Google Cloud's guide to [create a service account](https://cloud.google.com/iam/docs/service-accounts-create), giving it a name you choose (for example, `<your_service_account_name>`). Grant it only the **BigQuery Data Viewer** and **BigQuery User** roles described in [Step 4](#step-4-configure-permissions). Don't grant **BigQuery Admin** or other broad roles: Zenlytic only needs to read your data and run queries.

## Step 2: Create and Download the Key

Skip this step if you use Workload Identity Federation.

Follow Google Cloud's guide to [create a service account key](https://cloud.google.com/iam/docs/keys-create-delete), choosing the **JSON** key type. You'll paste the contents of the downloaded JSON file into Zenlytic in Step 3.

Anyone with this key file can query BigQuery as the service account. Store it securely, and delete the downloaded copy once you've added it to Zenlytic.

## Step 3: Add the Connection in Zenlytic

1. In Zenlytic, go to **Settings > Database Connections**
2. Click **Create New Database Connection**
3. Set **Warehouse Type** to **BigQuery**
4. Enter a **Database Connection Name** (letters, numbers, and underscores only)
5. Set **Authentication Method** to **Service Account** (or **Workload Identity Federation**, if you set that up)
6. Open the JSON key file you downloaded and paste its entire contents into **BigQuery JSON**. For Workload Identity Federation, paste the configuration JSON described on the [Workload Identity Federation](../authentication-and-security/google_workload_identity_federation.md) page instead.
7. If your data lives in a different Google Cloud project than the service account, open **Advanced Settings** and enter that project in **Data Project ID(s)**. Separate multiple projects with commas. The service account's own project is used for billing.
8. Click **Test Database Connection** to verify it works
9. Click **Save**

![Bigquery Setup 1](../.gitbook/assets/bigquery-setup-1.png)

## Step 4: Configure Permissions

Give the service account (or, for Workload Identity Federation, the federated principal) the least access Zenlytic needs:

* **BigQuery User** (`roles/bigquery.user`) on the project used for billing, so Zenlytic can run queries
* **BigQuery Data Viewer** (`roles/bigquery.dataViewer`) on the data Zenlytic should read. To limit access further, grant this role on specific datasets instead of the whole project.
* If you entered **Data Project ID(s)**, grant **BigQuery Data Viewer** in each of those projects as well

To grant these roles on a project or on individual datasets, follow Google Cloud's guide to [controlling access to BigQuery resources with IAM](https://cloud.google.com/bigquery/docs/control-access-to-resources-iam).

## Step 5: Test Your Connection

Once connected, you can test by:

1. Going to the Explore section
2. Selecting your BigQuery connection
3. Browsing available datasets and tables
4. Running a simple query to verify everything works

![Bigquery Setup 2](../.gitbook/assets/bigquery-setup-2.png)

![Bigquery Setup 3](../.gitbook/assets/bigquery-setup-3.png)

![Bigquery Setup 4](../.gitbook/assets/bigquery-setup-4.png)

![Bigquery Setup 5](../.gitbook/assets/bigquery-setup-5.png)

![Bigquery Setup 6](../.gitbook/assets/bigquery-setup-6.png)

![Bigquery Setup 7](../.gitbook/assets/bigquery-setup-7.png)

![Bigquery Setup 8](../.gitbook/assets/bigquery-setup-8.png)
