---
sidebar_position: 5
sidebar_label: Optional modules
---

# Optional modules

A self-hosted NudgeBee Server doesn't have to run every service. You can leave out the modules you don't use (AI, the AI Gateway, Automations, Tickets, Notifications) with Helm `enabled` flags. The rest of the product keeps working.

Menus stay visible. When someone uses a module that isn't installed, NudgeBee tells them so and names the Helm values that turn it on. It doesn't return an error page.

## What you can switch off

Four services are always installed and have no `enabled` flag: **app**, **services-server**, **relay-server** and **k8s-collector**. PostgreSQL, Redis and RabbitMQ are bundled by default, or you can point at your own.

| Module        | Helm values to set to `false`                                                         | What stops working                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AI            | `llm-server.enabled`, `rag-server.enabled`, `nudgebee-qdrant-server.enabled`           | The AI assistant chat, AI investigations and summaries, AI cost pages, the knowledge base, and the agents and tools admin                                |
| AI Gateway    | `llm-gateway.enabled`                                                                 | The AI Gateway pages                                                                                                                                     |
| Automations   | `workflow-server.enabled` **and** `temporal.enabled`                                  | Automations and the automation builder, Bees, Auto Optimize, and approvals                                                                               |
| Tickets       | `ticket-server.enabled`                                                               | Creating tickets, and adding Jira, GitHub, GitLab, ServiceNow, PagerDuty, ZenDuty or Freshdesk integrations (they are set up through ticket-server)     |
| Notifications | `notifications.enabled` **and** `app.webhookRouting.notifications`                    | All email (invites, signup approvals, reports, email sign-in links) and Slack, MS Teams, Google Chat and Discord messages                                                |
| —             | `ml-k8s-server.enabled`, `cloud-collector-server.enabled`, `cost-server.enabled`       | ML recommendations, cloud resources and cost data. These have no "not installed" message: their pages show no data.                                     |

Switch the paired values off together:

- **`workflow-server` and `temporal`.** workflow-server can't start without Temporal, unless `nudgebee_secret.TEMPORAL_GRPC_ENDPOINT` points at a Temporal you run yourself.
- **`notifications` and `app.webhookRouting.notifications`.** The app routes Slack webhooks to the notifications service. If that service is missing, the app can't start. The chart refuses the first without the second and prints the line to change.

## Minimal install

The chart ships `values-minimal.yaml`, which switches every module above off. Layer it on top of your own values:

```bash
helm install nudgebee oci://registry.nudgebee.com/nudgebee \
  -f my-values.yaml -f values-minimal.yaml \
  --namespace nudgebee --create-namespace
```

To get the file, pull the chart with `helm pull oci://registry.nudgebee.com/nudgebee --untar`; it's at `nudgebee/values-minimal.yaml`. To keep a module, delete its lines from your copy.

When the install finishes, the Helm notes list the modules that aren't installed.

## Signing in

None of the optional modules is needed to sign in:

- **The admin login** works: the email in `admin.email` with the generated password.
- **SSO and LDAP** work.
- **Email sign-in links are the exception.** They are sent through the notifications service, so they need Notifications. They are off by default. If you turn them on (`nudgebee_secret.NEXTAUTH_MAGICLINK_CREDS_ENABLED`) with Notifications off, the Helm notes warn you.

## What users see

- **The AI chat and the Create ticket form** show a notice in place of their input. It says the module isn't installed and which Helm values turn it on. Past AI conversations stay readable.
- **Any other page that uses a module that isn't installed** shows the same message as a short notification. It shows at most once every 8 seconds per module, and each user can choose **Don't show again**.
- **The status page** (`/api/public/status`) leaves modules that aren't installed out, instead of reporting them as down.

## Running a module outside this chart

If you run a module yourself, switch its chart off and set its URL in your values. A module with a URL in values counts as installed. The URL keys are:

- `nudgebee_secret.LLM_SERVER_URL`
- `nudgebee_secret.LLM_GATEWAY_URL`
- `nudgebee_secret.WORKFLOW_SERVER_URL`
- `nudgebee_secret.TICKET_SERVICE_URL`
- `nudgebee_secret.NOTIFICATION_SERVICE_URL`

## Bringing your own Secret

With `global.existingNudgebeeSecretName`, the service URLs live in your Secret, and the chart can't read them. So it doesn't guess which modules are missing, and users see no "not installed" message. The same applies to a module URL you set through `app.extraEnvVarsCM`.

To get the message, list the modules you left out:

```yaml
modulesOff: [tickets, ai]
```

`modulesOff` also replaces the chart's own list on any install, and `modulesOff: []` says nothing is off. The names are `ai`, `ai_gateway`, `automations`, `tickets` and `notifications`. The chart rejects any other name.

## Switching a module on later

Set its values back to `true` and run `helm upgrade` with the same values files. The app restarts on every upgrade and picks up the new list. The module's menus already exist, so nothing else needs doing.

## Switching a module off after it has run

- **Automations:** pause or delete your automations first. Scheduled runs that were missed while it was off can fire when you switch it back on.
- **Notifications:** delete its RabbitMQ queue. Its messages don't expire, so they pile up with nothing to read them. With the bundled RabbitMQ:

  ```bash
  kubectl exec -n nudgebee statefulset/rabbitmq -- rabbitmqctl delete_queue notifications
  ```

- **AI and Automations queues** (`llm_server_event_investigate`, `llm_server_tasks`, `runbook_event_process`) can be deleted the same way. You don't have to, but it stops new messages collecting there.
- When you switch a module back on, it creates its queue again.
- **Accounts that still have automations can't be deleted** while Automations is off. Switch it back on, remove the automations, then delete the account.
