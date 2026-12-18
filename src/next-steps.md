# Next steps

The platform does its core job today: it trains a model, tracks it, and serves it to signed-in programs. This page
lists what comes next, from the parts already planned to the ones parked for later.

## Planned next

Grafana comes next, in the infra repo ([infra#5](https://github.com/njanagaraj-ai-platform/infra/issues/5)). It will
show the metrics Prometheus collects on dashboards, and admins will sign in to it through Keycloak.

After that, [OpenTofu](https://opentofu.org/) will manage the GitHub org's settings as code
([infra#40](https://github.com/njanagaraj-ai-platform/infra/issues/40)): two-factor sign-in for members, each repo's
settings and rulesets, and secret scanning. OpenTofu is the open-source fork of Terraform, and it keeps its state
encrypted.

## Gaps in what exists

- Logs have no age limit. Docker keeps at most 100 MB of logs per container, but a server needs an age limit too, as
  [Data protection](data-protection.md) explains.
- A new model version needs a restart. The model service loads the newest version only when it starts. It could check
  MLflow for a newer version now and then, or an MLflow alias could name the version to serve.
- MLflow has no sign-in. That is safe locally, because nginx listens only on the Mac. On a server, MLflow needs
  Tailscale or a sign-in in front of it.
- [How the infra repo is built](how-infra-is-built.md#known-gaps) lists the smaller gaps in the infra repo.

## Parked

These wait until the planned parts are done. Each adds something a real platform team would need:

| Part | What it would add |
|---|---|
| A cloud server | The same playbook on a small Hetzner server, with its own vault file. Only port 443 is public |
| OpenTofu for the server | Creates the server, its firewall and its DNS records as code ([infra#39](https://github.com/njanagaraj-ai-platform/infra/issues/39)) |
| DNS | Real names, and a public certificate in place of mkcert's |
| Tailscale | Admin pages, such as Keycloak's console and MLflow, and SSH reachable only over a private network |
| Kubernetes | Only once the platform outgrows one server. kubeadm would build the cluster, and ArgoCD would deploy to it from git |
| JupyterHub | Notebooks for data scientists, signed in through Keycloak |
| Airflow | Runs training on a schedule |
| Loki | Collects every service's logs in one place, with a time limit, and shows them in Grafana |
| GPUs | Train bigger models faster. Serving this small model stays on CPU |
