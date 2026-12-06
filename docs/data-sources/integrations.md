---
description: >-
  Compare supported warehouse connections and choose the right setup guide for
  your data source.
---

# Integrations Overview

Zenlytic integrates with the following data warehouses:

* [Snowflake](snowflake_setup.md)
  * Zenlytic pulls table and column level comments automatically on table import.
* [BigQuery](bigquery_setup.md)
  * Zenlytic pulls table and column level comments automatically on table import.
* [Redshift](redshift_setup.md)
* [Postgres](postgres_setup.md)
* [MySQL](mysql_setup.md)
* [Databricks SQL Warehouse](databricks_setup.md)
  * Zenlytic pulls table and column level comments automatically on table import.
* [Druid](druid_setup.md)
* [DuckDB (MotherDuck)](motherduck_setup.md)
* [Trino](trino_onboarding.md)
* [SQL Server](sql_server_setup.md)
* [Azure Synapse Analytics](azure_synapse_setup.md)
* [Teradata](teradata_setup.md)

Whichever warehouse you connect, we strongly recommend giving Zenlytic its own dedicated, read-only credentials and allowlisting Zenlytic's IP addresses. See [IP Allowlisting](../authentication-and-security/ip_allowlisting.md).
