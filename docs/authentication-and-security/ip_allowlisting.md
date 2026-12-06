---
description: >-
  Allow connections to your data warehouse only from Zenlytic's IP addresses.
---

# IP Allowlisting

We strongly recommend IP allowlisting for every data warehouse you connect to Zenlytic. Configure your warehouse to accept Zenlytic's connection only from the addresses below, so the connection's credentials can't be used from anywhere else. For Snowflake, see [IP Allowlisting in Snowflake Setup](../data-sources/snowflake_setup.md#ip-allowlisting) for an example network policy.

These are the IP addresses to allowlist for a Zenlytic deployment in the US. This is the default deployment area if not specified in your contract.

```
184.73.175.163 
18.209.132.30
```

These are the IP addresses to allowlist for a Zenlytic deployment in the EU. Note: These are for EU deployments only.

```
3.68.145.43 
52.29.218.72
```
