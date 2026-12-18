# Learning roadmap

The classic path is Linux → Docker → Terraform → Kubernetes. I'm following it
with real projects instead of tutorials. Order matters more than dates.

Each phase lists the skills I want to come away with. The tasks to get there live
in the project repos (the homelab's infrastructure roadmap covers the first
project).

| Phase | Skills | Cert checkpoint |
|---|---|---|
| 0. Get your bearings | Reading a running Linux system; Docker introspection (`docker inspect`); networking basics; backing up before touching anything | |
| 1. Make it rebuildable | Docker Compose; Ansible (inventories, playbooks, roles, idempotency); Linux hardening | |
| 2. Cloud edges | Terraform end to end (providers, plan/apply, state, variables); cloud object storage; encryption at rest; zero-trust networking; disaster recovery thinking | **HashiCorp Terraform Associate** |
| 3. The big rebuild | Virtualization and hypervisors (Proxmox); snapshots; proving infrastructure as code by rebuilding from the repo | |
| 4. Watch it and ship it | Observability (Prometheus, Grafana, alerting); CI/CD with GitHub Actions; GitOps | |
| 5. Kubernetes | How Kubernetes works under the hood: pods, deployments, services, ingress, config, storage; GitOps with Argo CD or Flux; self-healing | **CKA** |
| 6. Cloud companion app (optional) | Back-end development; databases; serverless; cost control | |

## Along the way

- Learn local and free first, then get to the cloud quickly and cheaply.
- Lead with joy. Résumé, portfolio and cert wins are a byproduct.
- Write it down: journal entries, and blog posts when something is worth explaining.
