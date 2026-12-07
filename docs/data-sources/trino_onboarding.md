---
description: >-
  Connect Trino to Zenlytic, configure credentials, and confirm access to your
  catalogs and schemas.
---

# Trino Onboarding

> How to set up a Trino data warehouse in Zenlytic

This document will help you connect your Trino data warehouse to Zenlytic to access modern, LLM-powered business intelligence.

For a secure connection, we recommend that you:

* Connect with a username and password over `https` (see [HTTP Scheme](#http-scheme-optional)). Zenlytic uses password authentication only over `https`.
* Create a dedicated Trino user for Zenlytic with read access only to the catalogs and schemas you want to query (see [Username](#username)).
* Allowlist Zenlytic's IP addresses (see [IP Allowlisting](#ip-allowlisting)).

## Connection Name

First, you'll name your connection. This name is how Zenlytic's [model](../data-modeling/model.md) connects the credentials you'll enter in the next step to your data warehouse. You can name the credential whatever you want, but we usually recommend naming it something like `my_company_name` to keep things simple.

## Host

The host in Trino is how we know where you're hosting your data warehouse. This can be an IP address or a URL if you're hosting Trino on cloud resources you own.

In this example, you'd enter `44.33.25.5` for your account.

## Port

This is the port to use to connect to your Trino data warehouse. The default value is `8080`. If you connect over `https`, enter the port your Trino server serves HTTPS on (often `8443` or `443`).

In this example, the port is `8443`

## Username

This is the username of the Trino user Zenlytic connects as. We recommend creating a dedicated user for Zenlytic instead of using a person's login, and granting it read access only to the catalogs and schemas you want to query in Zenlytic. To set up the user, password authentication, `https` and access control on your Trino server, follow Trino's [security overview](https://trino.io/docs/current/security/overview.html).

Enter the username you chose when you created the user, for example `<service_username>`.

## Password

This is the password associated with the user you entered above. Enter the value in the input.

The password is optional in the form. When you enter one, Zenlytic signs in to Trino with password authentication, which requires the `https` scheme: a connection with a password over `http` fails. If you leave the password blank, Zenlytic connects with the username only, without authenticating. We don't recommend connecting without a password.

## Catalog

This is the catalog you want to set as the default. A catalog in Trino references a data source (e.g. a Postgres database). All catalogs can be referenced in subsequent queries, but a default is required.

In this example, the catalog is `postgresql`

## Advanced Settings

### HTTP Scheme (optional)

This is the method of connecting to your Trino data warehouse. The default is `http`. We strongly recommend entering `https`: it encrypts the connection, and it's required when you connect with a password.

In this example, we'll use the `https` scheme.

### IP Allowlisting

We strongly recommend that you allow Zenlytic to connect to your Trino only from Zenlytic's IP addresses, listed on the [IP Allowlisting](../authentication-and-security/ip_allowlisting.md) page. This applies to the Zenlytic connection only. Your other users and tools keep the access you give them.
