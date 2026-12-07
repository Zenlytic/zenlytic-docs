---
description: >-
  Connect Apache Druid to Zenlytic, configure the connection, and validate query
  access.
---

# Druid Setup

> Connect your Apache Druid data warehouse with Zenlytic

This document will help you connect your Apache Druid data warehouse to Zenlytic to access modern, LLM-powered business intelligence.

For a secure connection, we recommend that you:

* Connect over `https` (see [Scheme](#scheme-optional)), so the username, password and query results are encrypted in transit.
* Create a dedicated Druid user for Zenlytic with read access only to the datasources you want to query (see [Username](#username)).
* Allowlist Zenlytic's IP addresses (see [IP Allowlisting](#ip-allowlisting)).

## Connection Name

First, you'll name your connection. This name is how Zenlytic's [model](../data-modeling/model.md) connects the credentials you'll enter in the next step to your data warehouse. You can name the credential whatever you want, but we usually recommend naming it something like `my_company_name` to keep things simple.

## Host

The host in Druid is how we know where you're hosting your data warehouse. This can be an IP address or a URL if you're hosting Druid on cloud resources you own.

In this example, you'd enter `44.33.25.5` for your account.

## Port

This is the port to use to connect to your Druid data warehouse. The default value is `8082`. If you connect over `https`, enter the port your Druid instance serves HTTPS on.

In this example, the port is `8082`

## Username

This is the username of the Druid user Zenlytic connects as. We recommend creating a dedicated user for Zenlytic instead of using a person's login, and giving it read access only to the datasources you want to query in Zenlytic. To create the user and grant it read access, follow Druid's [user authentication and authorization guide](https://druid.apache.org/docs/latest/operations/security-user-auth/).

Username and password are optional in the form, but Zenlytic sends credentials only when you enter both. If your Druid instance requires authentication, enter both.

Enter the username you chose when you created the user, for example `<service_username>`.

## Password

This is the password associated with the user you entered above. Enter the value in the input.

## Advanced Settings

### Path (optional)

This is the path in your Druid instance to submit SQL API statements to. The default is `/druid/v2/sql/`, and you rarely have to change this value.

In this example, we'll use the default `/druid/v2/sql/` path.

### Scheme (optional)

This is the method of connecting to your Druid data warehouse. The default is `http`. We strongly recommend entering `https` if your Druid instance supports TLS: over `http`, the username, password and query results travel unencrypted.

In this example, we'll use the `https` scheme.

### SSL Verify Cert (optional)

When you connect over `https`, Zenlytic verifies your Druid instance's SSL certificate. This setting is on by default, and we recommend leaving it on, so Zenlytic connects only to a server that presents a valid certificate.

### Extra Database Connection Context (optional)

Additional Druid query context to send with Zenlytic's queries, as a valid JSON object (for example, `{"key": "value"}`). Leave this blank unless you need a specific Druid context setting.

### IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Druid only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.
