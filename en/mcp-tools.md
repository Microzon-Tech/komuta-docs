# Komuta MCP

With Komuta MCP, you can handle your work on Komuta by simply asking your AI assistant, instead of opening the dashboard. Creating a project, publishing an app, setting up a database, checking service logs, or reviewing invoices can all be done with a single message. Below is everything the assistant can do for you, grouped by category.

To set it up, visit: [https://www.komuta.io/docs/mcp/mcp-setup](https://www.komuta.io/docs/mcp/mcp-setup)

---

## How Many Tools Are There?

Komuta MCP offers **331 tools**, all listed below by category.

Not all of these tools are used at once. The assistant first works out which task your request belongs to (`komuta_select_workflow`) and then proceeds only with that task's tools.

## What Changed in Version 0.3.0

- **Payments and purchases are finished in the console.** The assistant no longer pays a statement from your wallet balance, buys the Always on add-on or turns on Doktor AI. It shows the price and terms and gives you the console page where you finish it yourself. `komuta_get_balance_payment_page`, `komuta_get_keep_awake_purchase_page` and `komuta_get_doctor_ai_subscription_page` replace `komuta_pay_statement_from_balance`, `komuta_purchase_service_keep_awake` and `komuta_start_service_doctor_ai_subscription`.
- **Gateway test requests are split in two.** `komuta_send_gateway_read_request` sends GET, HEAD and OPTIONS requests. `komuta_send_gateway_test_request` now sends only POST, PUT, PATCH and DELETE requests, which really change data on your backend.
- **No default service per working folder.** `komuta_get_local_service_context` and `komuta_set_local_service_context` are no longer offered at `https://mcp.komuta.io/mcp`.

If your assistant still shows the old tool names, start a new conversation: a conversation keeps the tool list it started with.

---

## Workflow & Onboarding Tools (4)

| Tool | Description |
|---|---|
| `komuta_select_workflow` | Determines which task a request belongs to; called before any other tool. |
| `komuta_end_workflow` | Closes the active workflow when the task is finished or abandoned. |
| `komuta_get_started` | Returns a guide for connecting Komuta MCP and the first steps. |
| `komuta_list_organizations` | Lists the organizations the account belongs to and the one it is signed in to. |

## Project Tools (4)

| Tool | Description |
|---|---|
| `komuta_list_regions` | Lists available PaaS regions. |
| `komuta_list_projects` | Lists the user's projects. |
| `komuta_create_project` | Creates a new project. |
| `komuta_check_repo_connected` | Checks whether a repo is already connected to a project. |

## Stack Tools (15)

New services are published with a Stack: the `komuta.yaml` at the repo root is validated, a plan is created and applied with your approval. Details: [Stacks](stacks.md).

| Tool | Description |
|---|---|
| `komuta_verify_stack_manifest_file` | Checks that the local `komuta.yaml` is ready for validation. |
| `komuta_get_stack_publish_context` | Returns the account, target, connection and pricing choices needed to publish. |
| `komuta_resolve_repo_source` | Finds which Git connection sees a repo URL and which branch to use. |
| `komuta_set_stack_profile` | Saves the preferred Stack authoring style. |
| `komuta_list_stacks` | Lists existing Stacks. |
| `komuta_validate_stack` | Validates a `komuta.yaml` file. |
| `komuta_plan_stack` | Creates an immutable Stack plan valid for 30 minutes. |
| `komuta_get_stack_plan` | Re-reads a plan that was already created. |
| `komuta_create_stack_secret_handoff` | Creates a single-use, 15-minute console link for entering missing secrets. |
| `komuta_apply_stack` | Applies a valid plan. |
| `komuta_get_stack_run` | Returns the status of a Stack run. |
| `komuta_resume_stack_run` | Retries only the failed steps of a partially failed run. |
| `komuta_get_stack_drift` | Reports whether live resources still match what the Stack last applied. |
| `komuta_export_stack` | Exports the active Stack as `komuta.yaml`. |
| `komuta_delete_stack` | Deletes a Stack's record; the services, addons and domains it created keep running. |

## Service Tools (19)

| Tool | Description |
|---|---|
| `komuta_discover_repo_services` | Discovers deployable services in a repo branch. |
| `komuta_list_services` | Lists services. |
| `komuta_get_service_overview` | Returns the service's status overview card. |
| `komuta_get_service_details` | Returns the service configuration. |
| `komuta_get_service_health_probes` | Returns the service's health probes. |
| `komuta_get_service_routing` | Returns the service's routing settings. |
| `komuta_list_service_dependencies` | Lists the service's dependencies. |
| `komuta_list_service_ports` | Lists the service's ports. |
| `komuta_get_service_deploy_options` | Returns the default deploy settings for a service. |
| `komuta_get_service_pipeline_status` | Returns the pipeline status of the latest/a specific deploy. |
| `komuta_get_pipeline_task_logs` | Returns the raw logs of a pipeline step. |
| `komuta_trigger_pipeline` | Redeploys the service. |
| `komuta_change_branch` | Changes the branch the service is connected to. |
| `komuta_preview_service_source_change` | Shows what moving the service to a new repository address would do, without changing anything. |
| `komuta_change_service_source` | Moves the services built from a repository to its new address, keeping their branches and settings. |
| `komuta_set_service_replicas` | Changes the replica count while HPA is off. |
| `komuta_start_service_maintenance` | Puts the service into maintenance; visitors see a maintenance page. |
| `komuta_end_service_maintenance` | Turns maintenance off and starts the service again. |
| `komuta_delete_service` | Permanently deletes a service, job or cron job; the addons it used are kept. |

## Rollout Tools (10)

| Tool | Description |
|---|---|
| `komuta_list_service_rollouts` | Lists the service's rollouts. |
| `komuta_get_service_rollout_status` | Returns rollout status. |
| `komuta_get_service_rollout_history` | Returns rollout history. |
| `komuta_pause_service_rollout` | Pauses a rollout. |
| `komuta_resume_service_rollout` | Resumes a paused rollout. |
| `komuta_promote_service_rollout` | Promotes a rollout to live. |
| `komuta_abort_service_rollout` | Aborts a rollout. |
| `komuta_retry_service_rollout` | Retries a rollout. |
| `komuta_rollback_service_rollout` | Rolls back to the previous version. |
| `komuta_restart_service_rollout` | Restarts a rollout. |

## Sleep & Always On Tools (9)

| Tool | Description |
|---|---|
| `komuta_get_service_sleep_state` | Returns whether the service is running or asleep, and why. |
| `komuta_get_service_sleep_history` | Lists sleep, wake and Always on events. |
| `komuta_hibernate_service` | Puts the service to sleep. |
| `komuta_wake_service` | Wakes the service. |
| `komuta_set_service_auto_sleep` | Turns automatic sleep on or off. |
| `komuta_get_free_hours_usage` | Returns the organization's free hours usage this month. |
| `komuta_get_service_keep_awake` | Returns the status of the service's Always on add-on. |
| `komuta_get_keep_awake_purchase_page` | Shows the Always on add-on's price and terms and gives the console page where you buy it. |
| `komuta_cancel_service_keep_awake` | Turns the Always on add-on off. |

## Service Doctor Tools (9)

| Tool | Description |
|---|---|
| `komuta_assess_service` | Assesses the service with Service Doctor and produces recommendations. |
| `komuta_get_service_doctor_report` | Returns the service's current Service Doctor report: verdict, findings, risks and coverage gaps. |
| `komuta_get_service_deploy_check` | Returns Service Doctor's check before a deploy, as the console deploy dialog shows it. |
| `komuta_verify_service_doctor_finding` | Checks whether a change you made yourself resolved a finding. |
| `komuta_get_service_fleet_comparison` | Compares the service's last 7 days with anonymous figures from similar services. |
| `komuta_get_project_service_doctor_overview` | Returns the health of every service in a project. |
| `komuta_get_service_doctor_portfolio` | Returns the health of every organization the account is linked to. |
| `komuta_get_service_doctor_badge` | Returns whether the service's README badge is on, with its markdown. |
| `komuta_change_service_doctor_badge` | Turns the README badge on, replaces its link or turns it off. |

## Service Doctor Recommendation Tools (7)

| Tool | Description |
|---|---|
| `komuta_accept_critical_recommendation` | Accepts a recommendation. |
| `komuta_defer_critical_recommendation` | Defers a recommendation until a chosen date. |
| `komuta_dismiss_critical_recommendation` | Dismisses a recommendation. |
| `komuta_prepare_recommendation_action_plan` | Prepares an action plan for an accepted recommendation. |
| `komuta_approve_recommendation_action_plan` | Approves the prepared plan. |
| `komuta_record_recommendation_applied` | Records a manually applied plan as completed. |
| `komuta_verify_recommendation_action` | Verifies an applied recommendation by reassessing the service. |

## One-Click Fix Tools (4)

| Tool | Description |
|---|---|
| `komuta_list_service_doctor_fixes` | Lists the findings Komuta can fix itself and the fixes already applied. |
| `komuta_preview_service_doctor_fix` | Shows what Komuta would change to fix one finding, without changing anything. |
| `komuta_apply_service_doctor_fix` | Applies the previewed fix and starts a deploy. |
| `komuta_verify_service_doctor_fix` | Checks whether an applied fix worked. |

## Service Doctor Report Tools (8)

| Tool | Description |
|---|---|
| `komuta_list_service_doctor_report_schedules` | Lists the organization's scheduled health reports. |
| `komuta_create_service_doctor_report_schedule` | Creates a scheduled health report sent by email or to channels. |
| `komuta_update_service_doctor_report_schedule` | Changes a scheduled report, for example to pause it or change its times. |
| `komuta_delete_service_doctor_report_schedule` | Deletes a scheduled report. |
| `komuta_send_service_doctor_report_now` | Sends a scheduled report now; the next delivery does not move. |
| `komuta_preview_service_doctor_report_schedule` | Shows a preview of a report without sending it. |
| `komuta_get_service_doctor_pilot_requests` | Shows whether the organization can ask to try white-label reports or the compliance evidence pack. |
| `komuta_request_service_doctor_pilot` | Asks Komuta for a pilot of one of these features. |

## Doktor AI Tools (6)

| Tool | Description |
|---|---|
| `komuta_explain_service_doctor_findings` | Explains the likely root cause of the service's current findings. |
| `komuta_draft_service_doctor_remediation` | Drafts configuration changes that would likely resolve one finding. |
| `komuta_draft_service_doctor_postmortem` | Drafts a postmortem for a chosen time window. |
| `komuta_get_service_doctor_ai_subscription` | Returns the organization's Doktor AI subscription, trial and price. |
| `komuta_get_doctor_ai_subscription_page` | Shows Doktor AI's price and free trial and gives the console page where an organization admin turns it on. |
| `komuta_cancel_service_doctor_ai_subscription` | Cancels the organization's Doktor AI add-on. |

## Dockerfile Tools (3)

| Tool | Description |
|---|---|
| `komuta_generate_dockerfile` | Returns the prompt + platform build rules for generating a Dockerfile (mandatory BEFORE writing/editing a Dockerfile). |
| `komuta_validate_dockerfile` | Validates a Dockerfile against platform rules (mandatory AFTER writing/editing). |
| `komuta_validate_dockerfile_location` | Verifies the Dockerfile is in the selected service's own directory (mandatory for monorepo scenarios). |

## Environment Variable Tools (4)

| Tool | Description |
|---|---|
| `komuta_list_service_env_vars` | Lists the service's environment variables. |
| `komuta_set_service_env_vars` | Adds/updates one or more environment variables in one call. |
| `komuta_copy_service_secrets` | Copies secrets from another service without revealing their values. |
| `komuta_apply_service_env_vars` | Applies saved environment variables to the running service. |

## Environment Group Tools (7)

| Tool | Description |
|---|---|
| `komuta_list_env_groups` | Lists environment groups. |
| `komuta_get_env_group` | Returns a group's variables and which services use them. |
| `komuta_create_env_group` | Creates a new, empty environment group. |
| `komuta_set_env_group_variables` | Adds/updates variables in a group. |
| `komuta_preview_env_group_import` | Shows the differences before importing a group into a service. |
| `komuta_import_env_group` | Imports the chosen variables of a group into a service. |
| `komuta_push_env_group` | Pushes the group's current values to the chosen services. |

## Autodeploy Tools (2)

| Tool | Description |
|---|---|
| `komuta_get_service_auto_deploy` | Returns the service's auto-deploy configuration. |
| `komuta_set_service_auto_deploy` | Applies the service's auto-deploy configuration. |

## Scaling Tools (2)

| Tool | Description |
|---|---|
| `komuta_get_service_hpa` | Returns the service's autoscaling (HPA) settings. |
| `komuta_set_service_hpa` | Applies the service's autoscaling (HPA) settings. |

## Domain Tools (5)

| Tool | Description |
|---|---|
| `komuta_list_domains` | Lists custom domains bound to services and their DNS/TLS status. |
| `komuta_list_attachable_services` | Lists services a domain can be attached to. |
| `komuta_create_domain` | Binds a custom domain to a service. |
| `komuta_refresh_domain_validation` | Re-runs DNS and certificate validation. |
| `komuta_delete_domain` | Permanently removes a domain binding. |

## Storage Tools (6)

| Tool | Description |
|---|---|
| `komuta_list_storage_attachments` | Lists persistent storage volumes attached to a service. |
| `komuta_list_storage_packages` | Lists storage plans. |
| `komuta_list_service_directories` | Lists the service's directories to pick a mount path. |
| `komuta_create_storage_attachment` | Adds a new storage volume to a service. |
| `komuta_update_storage_attachment` | Changes a volume's plan or settings. |
| `komuta_delete_storage_attachment` | Permanently deletes a volume and its data. |

## Access Protection Tools (18)

| Tool | Description |
|---|---|
| `komuta_get_service_access_policy` | Shows who can open the service. |
| `komuta_preview_service_access_change` | Shows the effect of an access change without applying it. |
| `komuta_apply_service_access_change` | Applies the approved access change. |
| `komuta_explain_service_access` | Explains whether a visitor can open a page and which rule decides. |
| `komuta_list_service_access_shares` | Lists who can sign in to a protected service. |
| `komuta_list_service_access_share_candidates` | Lists members and organizations the service can be shared with. |
| `komuta_save_service_access_share` | Adds or updates a share. |
| `komuta_delete_service_access_share` | Removes a share. |
| `komuta_list_service_access_tokens` | Lists service tokens for machines. |
| `komuta_create_service_access_token` | Creates a new service token. |
| `komuta_delete_service_access_token` | Deletes a service token. |
| `komuta_get_service_access_mesh_peers` | Shows services that can reach it directly over the private network. |
| `komuta_set_service_access_mesh_peers` | Sets services that can reach it directly over the private network. |
| `komuta_list_service_access_events` | Lists sign-in, access and refusal events. |
| `komuta_get_organization_access_sharing` | Shows the setting for sharing outside the organization. |
| `komuta_set_organization_access_sharing` | Turns sharing outside the organization on or off. |
| `komuta_list_organization_access_identity_providers` | Lists the organization's identity providers. |
| `komuta_get_access_identity_keys` | Returns the keys an app uses to verify the visitor's identity. |

## Static Outbound IP Tools (3)

| Tool | Description |
|---|---|
| `komuta_get_static_egress` | Returns the state of the organization's static outbound IP or of one service: the exit, the address, the monthly fee, the connection and agent version of your first and second server, and the use. For a service: its switch, which calls use the fixed address, its database and other TCP destinations, and the server it leaves from. |
| `komuta_set_static_egress` | Changes the organization's exit: moves to a Komuta address or to its own server, turns the exit off, releases the address, creates the install command for its first or second server, or disconnects one of them. Works with your approval; shows the fee first for a step that adds one. |
| `komuta_set_service_static_egress` | Changes one service: turns its switch on or off, chooses which calls use the fixed address, sets its database and other TCP destinations, chooses the server it leaves from, renews its proxy password or ends the old one. Says first whether the step redeploys the service; works with your approval. |

Details: [Static Outbound IP](static-outbound-ip.md).

## Job Tools (8)

| Tool | Description |
|---|---|
| `komuta_get_job_configuration` | Returns the job configuration. |
| `komuta_get_cronjob_state` | Returns the CronJob state. |
| `komuta_get_active_job_runs` | Returns runs in progress. |
| `komuta_list_job_runs` | Lists run history. |
| `komuta_run_job_now` | Runs the job once, right now. |
| `komuta_cancel_job_run` | Cancels a run in progress. |
| `komuta_suspend_cronjob` | Stops scheduled runs. |
| `komuta_resume_cronjob` | Resumes scheduled runs. |

## Addon Tools (8)

| Tool | Description |
|---|---|
| `komuta_create_database` | Creates a managed Postgres instance. |
| `komuta_create_documentdb` | Creates a managed DocumentDB instance, a MongoDB-compatible database. |
| `komuta_create_rabbitmq` | Creates a managed RabbitMQ instance. |
| `komuta_create_valkey` | Creates a managed Valkey instance. |
| `komuta_list_addons` | Lists managed addons. |
| `komuta_get_addon` | Returns addon status (status poll). |
| `komuta_get_addon_connection_info` | Returns addon connection details. |
| `komuta_list_addon_plans` | Lists managed addon plans. |

## Addon Lifecycle Tools (49)

The same operations for Postgres, DocumentDB, Valkey and RabbitMQ are done with separate tools.

| Tool | Description |
|---|---|
| `komuta_restart_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Restarts the instance. |
| `komuta_backup_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Starts a backup. |
| `komuta_schedule_deletion_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Schedules the instance for deletion. |
| `komuta_cancel_deletion_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Cancels a scheduled deletion. |
| `komuta_preview_postgres_plan_change` / `documentdb` / `valkey` / `rabbitmq` | Shows a plan change without applying it. |
| `komuta_change_postgres_plan` / `documentdb` / `valkey` / `rabbitmq` | Switches to the approved plan. |
| `komuta_get_postgres_restore_points` / `documentdb` | Lists available restore points. |
| `komuta_restore_latest_postgres` / `_documentdb` | Restores from the latest backup. |
| `komuta_cancel_postgres_restore` / `documentdb` | Cancels a restore in progress. |
| `komuta_rotate_postgres_credentials` / `documentdb` | Gives the instance new credentials; clients using the old ones are disconnected. |
| `komuta_get_postgres_backup_health` / `documentdb` | Returns backup health. |
| `komuta_soft_suspend_postgres` | Stops Postgres's public address and private network sharing; the database keeps running. |
| `komuta_hard_suspend_postgres` | Stops Postgres entirely; its disk and backups are kept. |
| `komuta_resume_postgres` | Resumes a suspended Postgres. |
| `komuta_list_postgres_databases` | Lists a Postgres instance's databases with their sizes and connection shares. |
| `komuta_copy_postgres_database` | Copies a database, from this or another Postgres instance, into a new database; can mask the copy's personal data and keep chosen accounts real. |
| `komuta_scan_postgres_personal_data` | Finds the columns of a Postgres database that hold personal data, from a sample; shows no values. |
| `komuta_preview_postgres_kept_accounts` | Counts the accounts and rows a masked copy would keep real, against the copy's limits; shows no values. |
| `komuta_import_postgres_from_server` | Imports a database from a PostgreSQL server outside Komuta; the source's password passes through the conversation. |
| `komuta_list_postgres_imports` | Lists the copies and imports into a Postgres instance. |
| `komuta_get_postgres_import` | Shows a copy's or import's progress and its check report. |
| `komuta_confirm_postgres_import` | Loads a checked copy or import that waits for confirmation. |
| `komuta_cancel_postgres_import` | Stops a copy or import that hasn't finished. |
| `komuta_retry_postgres_import` | Starts a failed copy or import again. |
| `komuta_refresh_addon_backup_status` | Refreshes addon backup status. |
| `komuta_list_addon_alerts` | Lists addon alert rules. |

## Connection Tools (6)

| Tool | Description |
|---|---|
| `komuta_list_git_connections` | Lists Git service connections. |
| `komuta_list_registry_connections` | Lists container registry connections. |
| `komuta_get_github_install_url` | Returns the GitHub App installation URL. |
| `komuta_list_connection_repos` | Lists repos visible through a Git connection. |
| `komuta_list_connection_branches` | Lists a repo's branches through a connection. |
| `komuta_create_registry_connection` | Creates a new container registry connection. |

## API Gateway Tools (12)

| Tool | Description |
|---|---|
| `komuta_list_api_gateways` | Lists API Gateways. |
| `komuta_get_api_gateway` | Returns gateway details. |
| `komuta_get_api_gateway_pricing` | Returns gateway pricing. |
| `komuta_create_api_gateway` | Creates a managed API Gateway, billed from creation. |
| `komuta_update_gateway_settings` | Changes gateway-wide settings. |
| `komuta_get_gateway_version` | Returns the gateway version. |
| `komuta_upgrade_gateway_version` | Moves the gateway to the platform's current version; there is no move back. |
| `komuta_get_gateway_scale` | Returns replica settings. |
| `komuta_set_gateway_scale` | Changes replica settings. |
| `komuta_get_gateway_bandwidth` | Returns bandwidth plans and usage. |
| `komuta_set_gateway_bandwidth_plan` | Changes the bandwidth plan. |
| `komuta_delete_api_gateway` | Deletes the gateway. |

## Gateway API & Endpoint Tools (15)

| Tool | Description |
|---|---|
| `komuta_list_gateway_apis` | Lists APIs on the gateway. |
| `komuta_list_gateway_api_candidates` | Lists services that can be added to the gateway. |
| `komuta_attach_gateway_api` | Connects a service to the gateway under a public path. |
| `komuta_update_gateway_api` | Changes an API's settings. |
| `komuta_detach_gateway_api` | Removes an API and its endpoints from the gateway; the service is not deleted. |
| `komuta_clear_gateway_api_cache` | Clears every cached response of an API. |
| `komuta_list_gateway_operations` | Lists gateway endpoints. |
| `komuta_create_gateway_operation` | Gives one path and method set its own policies. |
| `komuta_update_gateway_operation` | Changes an endpoint's settings. |
| `komuta_delete_gateway_operation` | Removes an endpoint's own policies; the path keeps answering under its API. |
| `komuta_clear_gateway_operation_cache` | Clears every cached response of an endpoint. |
| `komuta_preview_gateway_openapi_import` | Shows which endpoints an OpenAPI import would add, without saving anything. |
| `komuta_import_gateway_openapi` | Adds endpoints from an OpenAPI description to an API. |
| `komuta_get_gateway_api_definition` | Returns the OpenAPI description last imported onto an API. |
| `komuta_get_gateway_api_reference` | Returns the API reference the gateway generates for its callers. |

## Gateway Caller & Quota Tools (12)

| Tool | Description |
|---|---|
| `komuta_list_gateway_keys` | Lists gateway keys. |
| `komuta_create_gateway_key` | Issues a new caller key; the key is shown only once. |
| `komuta_update_gateway_key` | Changes a caller's label, limits, allowed APIs or expiry. |
| `komuta_rotate_gateway_key` | Replaces a caller's key, keeping its settings. |
| `komuta_revoke_gateway_key` | Revokes the selected key. |
| `komuta_list_gateway_usage_plans` | Lists usage plans. |
| `komuta_create_gateway_usage_plan` | Creates a named set of limits and allowed APIs for callers. |
| `komuta_update_gateway_usage_plan` | Changes a usage plan; every caller on it takes the change. |
| `komuta_delete_gateway_usage_plan` | Deletes a usage plan. |
| `komuta_get_gateway_usage` | Returns each caller's request counts and quota use. |
| `komuta_set_gateway_quota_store` | Chooses the Valkey instance where quotas are counted. |
| `komuta_refresh_gateway_quota_store` | Re-reads the quota store's password after it changed. |

## Gateway Configuration Tools (13)

| Tool | Description |
|---|---|
| `komuta_preview_gateway_config` | Previews the saved configuration. |
| `komuta_get_gateway_pending_changes` | Returns pending changes. |
| `komuta_apply_gateway_config` | Applies the previewed configuration. |
| `komuta_get_gateway_live_config` | Returns the live configuration. |
| `komuta_list_gateway_revisions` | Lists saved configuration changes, newest first. |
| `komuta_get_gateway_revision_diff` | Shows field by field what a revision changed. |
| `komuta_restore_gateway_revision` | Puts the configuration back as it was at a revision. |
| `komuta_export_gateway_configuration` | Exports the gateway's APIs, endpoints, settings and usage plans; caller keys are never included. |
| `komuta_preview_gateway_configuration_import` | Shows what importing a configuration would change, without saving anything. |
| `komuta_import_gateway_configuration` | Copies a configuration onto the gateway; caller keys are never copied. |
| `komuta_list_gateway_secrets` | Lists the gateway's secrets by name; values are never shown. |
| `komuta_set_gateway_secret` | Creates or replaces a secret that header rules send to a backend. |
| `komuta_delete_gateway_secret` | Deletes a gateway secret. |

## Gateway Test & Monitoring Tools (7)

| Tool | Description |
|---|---|
| `komuta_get_gateway_test_targets` | Returns where test requests can be sent. |
| `komuta_send_gateway_read_request` | Sends a GET, HEAD or OPTIONS test request through the gateway. |
| `komuta_send_gateway_test_request` | Sends a POST, PUT, PATCH or DELETE test request through the gateway; it really changes data on the backend. |
| `komuta_get_gateway_test_trail` | Shows how the gateway handled a test request. |
| `komuta_get_gateway_metrics` | Returns request metrics. |
| `komuta_get_gateway_bandwidth_metrics` | Returns outbound traffic over time. |
| `komuta_get_gateway_jwt_check` | Checks the token issuer and recent token refusals. |

## Alert Tools (14)

| Tool | Description |
|---|---|
| `komuta_list_alert_rules` | Lists alert rules. |
| `komuta_get_alert_rule` | Returns an alert rule. |
| `komuta_list_alert_templates` | Lists alert templates. |
| `komuta_create_alert_rule` | Creates a new alert rule. |
| `komuta_update_alert_rule` | Updates an alert rule. |
| `komuta_delete_alert_rule` | Deletes an alert rule. |
| `komuta_deploy_alert_rule` | Deploys an alert rule. |
| `komuta_undeploy_alert_rule` | Undeploys an alert rule. |
| `komuta_set_alert_enabled` | Turns an alert rule on or off. |
| `komuta_get_alert_history` | Returns alert history. |
| `komuta_list_notification_channels` | Lists notification channels. |
| `komuta_create_notification_channel` | Creates an email notification channel; Slack, Teams and webhook channels are created in the console. |
| `komuta_set_notification_channel_active` | Turns a notification channel on or off. |
| `komuta_test_notification_channel` | Sends a test notification through a channel. |

## Observability & Audit Tools (4)

| Tool | Description |
|---|---|
| `komuta_query_service_logs` | Queries the service's pod logs. |
| `komuta_query_service_traces` | Searches the service's traces. |
| `komuta_get_trace_detail` | Returns the detail of a trace. |
| `komuta_query_security_audit` | Returns security audit events. |

## Billing & Pricing Tools (12)

| Tool | Description |
|---|---|
| `komuta_get_service_invoices` | Returns the service's current-cycle charges and invoice history. |
| `komuta_get_account_cost` | Returns the account's current-cycle cost. |
| `komuta_get_account_cost_history` | Returns the account's cost history. |
| `komuta_get_build_minutes_usage` | Returns build minute allowance and usage. |
| `komuta_get_account_billing_status` | Returns the account's billing status. |
| `komuta_get_account_wallet` | Returns the wallet balance. |
| `komuta_list_wallet_transactions` | Lists wallet transactions. |
| `komuta_list_account_statements` | Lists account statements. |
| `komuta_get_statement_items` | Returns statement line items. |
| `komuta_get_statement_payment_link` | Creates a payment link for the selected statement. |
| `komuta_get_balance_payment_page` | Shows the statement and wallet balance and gives the console page where you pay it from balance. |
| `komuta_list_resource_packages` | Lists PaaS resource packages (package selection always belongs to the user, never the agent). |

## Sandbox Tools (26)

A sandbox is a remote coding workspace on Komuta where the assistant writes and runs your app, and you follow it in a live preview. Compute and storage are billed by the hour; storage stays billed while the workspace sleeps.

| Tool | Description |
|---|---|
| `komuta_list_sandbox_projects` | Lists the projects where you can open sandbox workspaces. |
| `komuta_get_sandbox_catalog` | Lists the repositories and technologies a new workspace can start from. |
| `komuta_quote_sandbox` | Gets an exact, time-limited price for a new workspace from a repository. |
| `komuta_start_sandbox_from_idea` | Prepares a workspace that starts from Komuta's template instead of a repository. |
| `komuta_quote_sandbox_from_idea` | Gets an exact, time-limited price for a new workspace started from a template. |
| `komuta_open_sandbox` | Opens the workspace of an approved quote; billing starts. |
| `komuta_get_sandbox_opening` | Returns a workspace opening and its quote. |
| `komuta_continue_sandbox_project` | Shows where a project's sandbox work stands, to continue it in a new conversation. |
| `komuta_get_sandbox` | Returns a workspace's status and preview address. |
| `komuta_resume_sandbox` | Wakes a sleeping workspace; billing starts again. |
| `komuta_list_sandbox_files` | Lists a directory in a workspace. |
| `komuta_search_sandbox_files` | Finds text in a workspace's source files. |
| `komuta_read_sandbox_file` | Reads a file in a workspace. |
| `komuta_write_sandbox_file` | Creates a file or replaces its content. |
| `komuta_patch_sandbox_file` | Edits part of a file. |
| `komuta_run_sandbox_command` | Runs a command in the workspace, not on your computer. |
| `komuta_get_sandbox_command` | Returns a command's status and output. |
| `komuta_stop_sandbox_command` | Stops a running command. |
| `komuta_restart_sandbox_development` | Restarts the workspace's development server. |
| `komuta_view_sandbox_screenshot` | Shows a screenshot of a page the workspace rendered. |
| `komuta_search_sandbox_images` | Searches licensed stock photos for the app. |
| `komuta_save_sandbox` | Saves a workspace started from an idea to your GitHub repository. |
| `komuta_update_sandbox_from_github` | Brings changes made on GitHub into the workspace. |
| `komuta_finish_sandbox_update` | Finishes or abandons an update from GitHub that is waiting on conflicts. |
| `komuta_get_sandbox_publication` | Returns whether the workspace is live on Komuta and its address. |
| `komuta_prepare_sandbox_publication` | Prepares the workspace to go live and returns the monthly price; you approve it and go live in the browser. |
