# Table of contents

* [Overview](intro.md)

## Getting Started

* [Start Here](getting-started/start_here.md)
* [How Zoë Works](getting-started/how-zoe-works.md)
* [Context Surfaces](getting-started/context-surfaces.md)
* [Progressive Enrichment](getting-started/progressive-enrichment.md)
* [Fixing Zoë's Mistakes](getting-started/fixing-zoes-mistakes.md)

## Tips & Tricks

* [How to Steer Zoë's Answers](tips-and-tricks/zoe_context_ingestion.md)
* [Naming Conventions](tips-and-tricks/naming-conventions.md)
* [Descriptions and Synonyms](tips-and-tricks/descriptions-and-synonyms.md)
* [Entity Drills](tips-and-tricks/entity-drills.md)
* [Time Metrics](tips-and-tricks/time-metrics.md)
* [Voice Commands](tips-and-tricks/voice-commands.md)
* [Data Indexing](tips-and-tricks/data-indexing.md)
* [Plot Configuration](tips-and-tricks/plot_configuration_tips_and_tricks_with_zoe.md)

## Using Zenlytic

* [Zoë](zenlytic-ui/zoe.md)
* [Clarity Engine](zenlytic-ui/clarity_engine.md)
* [AI Model Selection Guide](zenlytic-ui/ai-model-selection-guide.md)
* [Skills](zenlytic-ui/skills.md)
* [Attachments](zenlytic-ui/attachments.md)
* [Web Search](zenlytic-ui/web-search.md)
* [Patterns](zenlytic-ui/patterns.md)
* [Artifacts](zenlytic-ui/artifacts.md)
  * [Artifact Folders](zenlytic-ui/artifact-folders.md)
  * [Artifact Folder Permissions](zenlytic-ui/artifact-folder-permissions.md)
* [Installing Zenlytic in Slack](zenlytic-ui/slack-app.md)
* [Installing Zenlytic in Microsoft Teams](zenlytic-ui/microsoft_teams_bot.md)

## Administration

* [Inviting and Managing Users](zenlytic-ui/inviting-users.md)
* [User Roles](zenlytic-ui/user_roles.md)
* [User Attributes](zenlytic-ui/user_attributes.md)
* [Workspace Groups And Permissions](zenlytic-ui/workspace_groups_and_permissions.md)
* [Organization](zenlytic-ui/organization.md)
* [Zenlytic Usage Workspace](zenlytic-ui/zenlytic-usage-workspace.md)

## Data Modeling

* [Data Modeling Overview](data-modeling/data_modeling.md)
* [Ask Zoë for Data Model Recommendations](data-modeling/asking-zoe-for-recommendations.md)
* [Context Manager](zenlytic-ui/context_manager.md)
  * [Branches and the Context Manager](zenlytic-ui/branches-and-context-manager.md)
* [Model](data-modeling/model.md)
* [Relationships](data-modeling/relationships.md)
* [Views](data-modeling/view.md)
* [Fields](data-modeling/field.md)
* [Dimensions](data-modeling/dimension.md)
* [Dimension Groups](data-modeling/dimension_group.md)
* [Measures](data-modeling/measure.md)
* [Sets](data-modeling/set.md)
* [Field Filters](data-modeling/field_filter.md)
* [Formatting](data-modeling/formatting.md)
* [Symmetric Aggregates](data-modeling/symmetric_aggregates.md)
* [Table Calculation Syntax](data-modeling/table_calculation_syntax.md)
* [Referenceable Attributes](data-modeling/referenceable_attributes.md)
* [Access Grants](data-modeling/access_grants.md)
* [dbt MetricFlow Integration](data-modeling/dbt_metricflow.md)
* [Adding a New Table](data-modeling/adding_a_new_table.md)
* [Cache Refresh](data-modeling/cache-refresh.md)

## Proactive Agents

* [Proactive Getting Started](proactive-agents/getting-started.md)
* [Publish](proactive-agents/publish.md)
* [Schedule Delivery](proactive-agents/schedule-delivery.md)
* [Run History](proactive-agents/run-history.md)

## MCP

* [MCP Overview](mcp/overview.md)
* [MCP Server](mcp/connecting-to-zenlytic/README.md)
  * [Claude.ai](mcp/connecting-to-zenlytic/claude-ai.md)
  * [Claude Code](mcp/connecting-to-zenlytic/claude-code.md)
* [MCP Client](mcp/client/README.md)
  * [Google Workspace](mcp/client/google-workspace.md)
  * [Tableau](mcp/client/tableau.md)
  * [Power BI](mcp/client/powerbi.md)
  * [Google](mcp/client/google.md)
  * [Looker](mcp/client/looker.md)
  * [dbt](mcp/client/dbt.md)
  * [Atlan](mcp/client/atlan.md)
  * [Snowflake](mcp/client/snowflake.md)
  * [Reltio](mcp/client/reltio.md)
  * [Github](mcp/client/github.md)
  * [Jira](mcp/client/jira.md)

## Data Sources

* [Integrations Overview](data-sources/integrations.md)
* [Bigquery Setup](data-sources/bigquery_setup.md)
* [Snowflake Setup](data-sources/snowflake_setup.md)
* [Redshift Setup](data-sources/redshift_setup.md)
* [Postgres Setup](data-sources/postgres_setup.md)
* [Mysql Setup](data-sources/mysql_setup.md)
* [Sql Server Setup](data-sources/sql_server_setup.md)
* [Azure Synapse Setup](data-sources/azure_synapse_setup.md)
* [Teradata Setup](data-sources/teradata_setup.md)
* [Databricks Setup](data-sources/databricks_setup.md)
* [Druid Setup](data-sources/druid_setup.md)
* [Trino Onboarding](data-sources/trino_onboarding.md)
* [Motherduck Setup](data-sources/motherduck_setup.md)

## Authentication & Security

* [Microsoft Entra Zenlytic](authentication-and-security/microsoft_entra_zenlytic.md)
* [Snowflake with Microsoft Entra](authentication-and-security/microsoft_entra_snowflake/README.md)
  * [Snowflake with Entra - What to Send](authentication-and-security/microsoft_entra_snowflake/entra-snowflake-what-to-send.md)
* [Okta Zenlytic](authentication-and-security/okta_zenlytic.md)
* [Google Workload Identity Federation](authentication-and-security/google_workload_identity_federation.md)
* [Enforce SSO-Only Login](authentication-and-security/enforce-sso-only.md)
* [Organization Directory and IdP Groups](authentication-and-security/organization-directory.md)
* [IP Allowlisting](authentication-and-security/ip_allowlisting.md)
* [Login Troubleshooting](authentication-and-security/login_troubleshooting.md)
* [Connecting To Github With A Deploy Key](authentication-and-security/connecting_to_github_with_a_deploy_key.md)
* [SSO Custom Claims Reference](authentication-and-security/sso-custom-claims-reference.md)

## Embedding

* [Embedding Overview](embedding/embedding_overview.md)
* [Private Embedding](embedding/private_embedding.md)
* [Signed Embedding](embedding/signed_embedding.md)
* [Permissions in Embedding](embedding/permissions_in_embedding.md)
* [Embedding Styles](embedding/embedding_styles.md)
* [Proactive Agents in Embedding](embedding/workflows_in_embedding.md)

## Migrations

* [Migrating from Memories and Topics](migrations/migrating-from-memories-and-topics.md)

## Legacy

* [Working with Zoë](legacy/zoe_tips_and_tricks.md)
* [Using Zenlytic (legacy)](zenlytic-ui/using_zenlytic.md)
* [Exploring (legacy)](zenlytic-ui/exploring.md)
* [Follow Ups (legacy)](zenlytic-ui/follow_ups.md)
* [Dashboards (legacy)](legacy/dashboard/README.md)
  * [Follow Ups From a Dashboard](legacy/dashboard/following_up_from_a_dashboard.md)
  * [Dashboard Scheduled Delivery](legacy/dashboard/dashboard-scheduled-delivery.md)
* [Topics (legacy)](data-modeling/topic.md)
* [Joins (legacy)](data-modeling/join.md)
* [Memories (legacy)](zenlytic-ui/memories.md)
* [Unsupported Chats](zenlytic-ui/legacy.md)

## Legal & Support

* [Legal](legal-and-support/legal/README.md)
  * [Terms of Service Agreement](legal-and-support/legal/terms-of-service-agreement.md)
  * [Data Processing Addendum](legal-and-support/legal/data-processing-addendum.md)
  * [Subprocessors](legal-and-support/legal/subprocessors.md)
  * [LLM Data Use and Retention Policy](legal-and-support/legal/llm-data-use-and-retention.md)
* [Customer Support Policy](legal-and-support/customer-support-policy.md)
* [Privacy Policy](https://app.zenlytic.com/privacy-policy)
* [License](legal-and-support/license-doc.md)
