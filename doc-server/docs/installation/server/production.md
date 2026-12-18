---
sidebar_position: 3
sidebar_label: Production checklist
---

# Production checklist

A default install runs every datastore inside the cluster, with one copy of most services. That suits a trial. Work through this page before your team depends on it.

| Area | Default install | For production |
| --- | --- | --- |
| [High availability](#high-availability) | One copy of most services, bundled datastores | Medium or Large tier, external PostgreSQL |
| [Backups](#backups-and-disaster-recovery) | None are scheduled | Scheduled, off-cluster, restore tested |
| [Encryption in transit](#encryption-in-transit) | Plain text inside the cluster | TLS at the edge and to PostgreSQL, an encrypted network for the rest |
| [Hardening](#hardening) | Admin password login on | SSO, secrets kept outside your values file, network limits |

## High availability

### Run more than one copy of each service

The [sizing tiers](./index.md#sizing-tiers) set the number of copies. At Small, most services have one, so losing its node takes a service down until it restarts elsewhere. Use **Medium** or larger to avoid that, even on a small estate. Services that have one copy in every tier still stop briefly.

:::caution[Set `QDRANT_URL` first]
With more than one copy of rag-server, set `QDRANT_URL` before you move up a tier. Otherwise each copy holds different knowledge base data. See [AI knowledge base vectors](#knowledge-base-vectors).
:::

| Copies | Services |
| --- | --- |
| Two or more from **Medium** | app, services-server, relay-server, llm-server, rag-server, workflow-server, ml-server, and Temporal's frontend, matching and worker |
| Two or more from **Large** | The above, plus cloud-collector-server, notifications, ticket-server and temporal-history |
| Two or more in **every** tier | llm-gateway, which autoscales between 2 and 20 |
| **One in every tier** | k8s-collector, cost-server, and the bundled PostgreSQL, Redis, RabbitMQ and Qdrant |

Keep Redis on when you run more than one copy. With an external Redis, set `CACHE_PROVIDER: "redis"`: without it, each copy keeps a cache of its own.

### Keep copies on different nodes

The chart doesn't spread copies across nodes and creates no PodDisruptionBudgets. Add both for each service that has two or more copies. For example, for services-server:

```yaml
# values.yaml
services-server:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            topologyKey: kubernetes.io/hostname
            labelSelector:
              matchLabels:
                app.kubernetes.io/name: services-server
```

```yaml
# kubectl apply -n nudgebee -f pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: services-server
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: services-server
```

- Don't add a `minAvailable: 1` budget to a service with one copy. It blocks node drains.
- ml-server's values key and label are `ml-k8s-server`.
- Temporal's four components share one name label. Select on `app.kubernetes.io/component` as well, with one budget per component.

### Datastores

The bundled datastores can't be made highly available. The chart refuses PostgreSQL replication, Redis replication and Redis Sentinel. `rabbitmq.replicaCount` adds brokers, but NudgeBee doesn't ask for replicated queues, so a queue still depends on one broker.

- [ ] **PostgreSQL:** use an external, multi-zone server. It holds NudgeBee's data and Temporal's. See [Externalizing Dependencies](./index.md#externalizing-dependencies-bring-your-own-databases).
- [ ] **PostgreSQL connections:** size `max_connections` for the worst case of 600 (Small), 925 (Medium) or 1,080 (Large). At the limit, every service fails together.
- [ ] **RabbitMQ and Redis:** a restart of RabbitMQ drops the messages waiting in most queues, even with its volume intact. Before you move them out of the cluster, check [Encryption in transit](#encryption-in-transit): NudgeBee can't connect to a RabbitMQ or Redis that only accepts TLS.
- [ ] **Storage:** use a StorageClass that can expand volumes and survives a node loss (`global.storageClass`). Set it before the first install; it can't be changed on an existing volume.

## Backups and disaster recovery

Nothing is backed up for you. The chart has no backup job and refuses `postgresql.backup.enabled`.

### What to back up

| What | Why | How |
| --- | --- | --- |
| **`NUDGEBEE_ENCRYPTION_KEY`** | Without it, every stored credential in a database backup is unreadable | Your secret manager, separate from the database backups |
| **PostgreSQL**, all databases | Application data, plus Temporal's `temporal` and `temporal_visibility` | External: automated snapshots and point-in-time recovery. Bundled: schedule the `pg_dumpall` command from [Database Pre-Upgrade Backup](./upgrade.md#database-pre-upgrade-backup) and copy the file off the cluster |
| **Kubernetes Secrets** | Session, service and datastore passwords | See the command below |
| **Values file and chart version** | Rebuilds the same install | Version control, without secrets in it |
| **Qdrant volume** | AI knowledge base vectors, if rag-server uses it (see [below](#knowledge-base-vectors)) | A volume snapshot |
| **ClickHouse** | Only if you enabled it | Its own backup tooling |

Redis holds caches and locks, so it needs no backup. RabbitMQ holds messages in flight, which a backup can't usefully restore.

```bash
# The output contains every secret in plain base64. Send it straight to your secret manager.
kubectl get secret --namespace nudgebee \
  nudgebee nudgebee-encryption nudgebee-bootstrap nudgebee-temporal postgresql redis rabbitmq -o yaml
```

Leave out the names you don't have, for example when a datastore is external. If you [manage the NudgeBee Secret yourself](./index.md#managing-secrets-externally), back that one up instead.

#### AI knowledge base vectors {#knowledge-base-vectors}

:::caution[Not on a volume by default]
Unless `QDRANT_URL` is set, rag-server keeps knowledge base vectors inside its own pod, not in the bundled Qdrant. They are lost when the pod restarts, which every `helm upgrade` causes, and each copy of rag-server has its own.

On a **new** install, set it before you add a knowledge base:

```yaml
additional_env_vars:
  QDRANT_URL: "http://nudgebee-qdrant-server:6333"
```

If you manage the NudgeBee Secret yourself, add `QDRANT_URL` to that Secret instead.

On an **existing** install, contact support first. Vectors already stored are not moved to the new location.
:::

### Set your targets

- [ ] **How much data you can lose.** With the bundled PostgreSQL, it's the time since the last dump. For less, use an external server with point-in-time recovery.
- [ ] **How long you can be down.** Measure it with a restore, as below.

### Test a restore

Do this before you go live, and again after each major upgrade.

:::caution[Block its outbound traffic before you start]
The restored copy has the same integrations and schedules as the original. As soon as its services start, it can send notifications and run automations for real.
:::

1. In a separate cluster or namespace, block outbound traffic to everything except your registries.
2. Install **the same chart version with the same `NUDGEBEE_ENCRYPTION_KEY`**. Set `agent.enabled: false`, so it doesn't connect the cluster as a new account. With the bundled PostgreSQL, also set the original `POSTGRES_PASSWORD`: the dump restores the old password, and a fresh install would generate a different one.
3. Restore PostgreSQL. For the bundled one, follow steps 1 to 3 of the [bundled restore](./upgrade.md#8-rollback--recovery-runbook), which first scales the services to zero. Skip its last step: a new install has no revision to roll back to.
4. Scale the services back up with `helm upgrade` and the same values, and check that every Deployment has its copies again.
5. Sign in and open an integration that stores a credential. An error about decrypting it means the key doesn't match.
6. Write down how long it took.

## Encryption in transit

| Connection | TLS | What to do |
| --- | --- | --- |
| Browsers, agents and webhooks to NudgeBee | **Yes**, at your ingress | [Add Ingress and SSL](./index.md#6-add-ingress-and-ssl-recommended-for-production) for the app, collector and relay. Use `https://` in `BASE_URL` and `wss://` for the relay |
| Services to an **external** PostgreSQL | **Yes** | `sslmode=require` in `APP_DATABASE_URL`, plus TLS on both Temporal datastores. `require` encrypts the connection but doesn't check the server's certificate |
| Services to the **bundled** PostgreSQL | No | The chart refuses `postgresql.tls.enabled` |
| Services to **RabbitMQ**, bundled or external | **No** | The chart refuses `rabbitmq.auth.tls.enabled`, and the services only speak plain AMQP |
| Services to **Redis**, bundled or external | **No** | The chart refuses `redis.tls.enabled`, and the services only speak plain Redis |
| NudgeBee services to each other | No | Plain HTTP inside the cluster |

A broker or cache that only accepts TLS doesn't work with NudgeBee. That rules out Amazon MQ for RabbitMQ and ElastiCache Serverless, for example.

If your policy needs these connections encrypted, do it below the application:

- [ ] Turn on your network plugin's node-to-node encryption (for example WireGuard), or use a platform that encrypts traffic between nodes.
- [ ] Keep the bundled RabbitMQ and Redis in the cluster, so that traffic never leaves the encrypted network.
- [ ] If they must be outside the cluster, reach them over a private network or tunnel only.

## Hardening

### Sign-in and secrets

- [ ] **Set up SSO or LDAP, sign in with it, then turn off the admin password login:** `nudgebee_secret.NEXTAUTH_DUMMY_CREDS_ENABLED: false`, **without quotes**. In quotes, `"false"` leaves the login on. If you manage the NudgeBee Secret yourself, set the key to `false` there. Check that the login page no longer offers it. Until then, make sure an admin address is set (`admin.email`, or the one in your license). Without one, the password signs in as **any** email address.
- [ ] **Use your own `NUDGEBEE_ENCRYPTION_KEY`** (`openssl rand -hex 32`). To keep it out of your values file, create a Secret that holds only this key and name it in `global.existingEncryptionSecretName`.
- [ ] **Keep secrets out of your values file.** See [Managing Secrets Externally](./index.md#managing-secrets-externally).
- [ ] **Check that no datastore is on a built-in password.** `helm upgrade` prints a warning that names any that are. Argo CD and other offline renders print no warning, and use the built-in passwords unless you set every one.
- [ ] **Don't change a datastore password in values alone.** PostgreSQL and RabbitMQ keep the password they were created with, so every service is locked out. Run `helm upgrade` with the new value, change it inside the datastore straight away, then restart the datastore and the services.
- [ ] **Encrypt Kubernetes Secrets at rest** in your cluster.

### Network

The chart adds network policies only for the pods that run AI workspace commands and automation scripts. It doesn't restrict the other services. Network policies, including those two, do nothing unless your network plugin enforces them.

- [ ] **Expose only these** outside the namespace. Network policies match the pod port, not the Service port:

  | Service | Service port | Pod port | Used by |
  | --- | --- | --- | --- |
  | `app` | 80 | 8080 | Browsers, webhooks, sign-in callbacks |
  | `k8s-collector` | 80 | 5000 | Agents |
  | `relay-server` | 8080 | 8080 | Agents. Publish only `/register` and `/status` |
  | `llm-gateway` | 8000 | 8000 | AI Gateway clients, only if you use it |

- [ ] **Add your own policies** that stop other namespaces reaching everything else. Several internal services don't ask callers inside the cluster to authenticate. Network policies add up, so a rule that allows traffic to every pod in the namespace also opens the sandboxed ones. Leave those out: they carry the label `app: workspace` or `nudgebee.io/workload: workflow-script`.
- [ ] **Limit outbound traffic** to your registries, your AI provider and the integrations you use.

### Pods and images

- [ ] **Enforce non-root.** NudgeBee's images already run as a non-root user, but the chart doesn't enforce it on NudgeBee's own services. Set it for each one:

  ```yaml
  services-server:
    podSecurityContext:      # the whole pod, including init containers
      runAsNonRoot: true
    securityContext:         # the main container
      allowPrivilegeEscalation: false
      capabilities:
        drop: ["ALL"]
  ```

- [ ] **Pin the chart version** in your release config. If policy requires it, pull images from your own registry: [Mirroring images](./helm_values.md#mirroring-images-air-gapped).
- [ ] **Turn off the support bundle** if you don't want it to read pod logs: set `nudgebee_secret.DIAGNOSTICS_ENABLED: false` and `services-server.diagnostics.rbac.create: false`.
- [ ] **Review what the agent can read** and **what is sent to AI providers:** [Security](../../features/security.md).

## Before you go live

- [ ] Delete one pod of each service that has two or more copies. The UI keeps working.
- [ ] Drain a node. Every pod comes back.
- [ ] Restore a backup in a separate install, and note how long it took.
- [ ] Alerts exist for failing pods, full volumes and failed backups. With the Prometheus Operator, the chart's `values-monitoring.yaml` adds alerts for the bundled PostgreSQL, RabbitMQ and Redis.
- [ ] Someone other than the installer can find the encryption key and the restore steps.
