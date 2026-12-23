# Next steps

The platform does its core job today: it trains a model, tracks it, and serves it to signed-in programs. This page
lists the gaps in what exists, then the parts parked for later.

## Gaps in what exists

- Logs have no age limit. Docker keeps at most 100 MB of logs per container, but a server needs an age limit too, as
  [Data protection](data-protection.md) explains.
- A new model version needs a restart. The model service loads the newest version only when it starts. It could check
  MLflow for a newer version now and then, or an MLflow alias could name the version to serve.
- MLflow has no sign-in. That is safe locally, because nginx listens only on your computer, and on the cloud test
  server, which only Tailscale can reach. On a public server, MLflow needs Tailscale or a sign-in in front of it.
- [How the infra repo is built](how-infra-is-built.md#known-gaps) lists the smaller gaps in the infra repo.

## Parked

Each of these adds something a real platform team would need:

| Part | What it would add |
|---|---|
| A public cloud server | A server that stays, with only port 443 public. The [test server](how-infra-is-built.md#cloud-test-server) has no open ports and is deleted after each test |
| DNS | Real names, kept as OpenTofu code, and a public certificate in place of mkcert's |
| Entra ID | People sign in to Keycloak with a company account, and an Entra group decides who is a Grafana admin ([infra#43](https://github.com/njanagaraj-ai-platform/infra/issues/43)) |
| Tailscale on the public server | Admin pages, such as Keycloak's console and MLflow, and SSH stay reachable only over a private network, as on the test server |
| Kubernetes | Only once the platform outgrows one server. kubeadm would build the cluster, and ArgoCD would deploy to it from git |
| JupyterHub | Notebooks for data scientists, signed in through Keycloak |
| Airflow | Runs training on a schedule |
| Loki | Collects every service's logs in one place, with a time limit, and shows them in Grafana |
| GPUs | Train bigger models faster. Serving this small model stays on CPU |
