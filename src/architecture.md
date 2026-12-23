# Architecture

This page shows the platform at three levels: who uses it, what runs inside it, and where it runs. Then it follows
one prediction from start to finish. The dashed box is the cloud test server, which exists only during a test.

## Who uses it

```mermaid
flowchart LR
  scientist["Data scientist<br/>trains and registers models"]
  client["API client<br/>an app that asks for predictions"]
  admin["Platform admin<br/>runs and watches the platform"]
  platform["AI Platform Lab"]
  data[("Fashion-MNIST<br/>public dataset")]
  scientist --> platform
  client -->|"HTTPS with a token"| platform
  admin --> platform
  platform -->|downloads| data
```

A data scientist trains a model and registers it. An API client, such as another app, sends images and gets predictions
back. An admin starts the platform and watches it.

## What runs inside it

```mermaid
flowchart TB
  user["You or an API client"]
  subgraph vm["Lima VM, Docker Compose, platform network"]
    nginx["nginx<br/>HTTPS front door"]
    keycloak["Keycloak<br/>sign-in and tokens"]
    postgres[("Postgres<br/>Keycloak and MLflow data")]
    proxy["oauth2-proxy<br/>sign-in for MLflow"]
    mlflow["MLflow<br/>runs and models"]
    api["Model service<br/>FastAPI"]
    training["Training job<br/>PyTorch on CPU"]
    prometheus["Prometheus<br/>metrics"]
    grafana["Grafana<br/>dashboards"]
  end
  data[("Fashion-MNIST")]
  user -->|HTTPS| nginx
  nginx --> keycloak
  nginx --> proxy
  proxy -->|admins only| mlflow
  proxy -->|sign-in| keycloak
  nginx --> api
  nginx --> grafana
  keycloak --> postgres
  mlflow --> postgres
  training -->|downloads once| data
  training -->|logs and registers| mlflow
  api -->|loads the model| mlflow
  api -->|signing keys| keycloak
  prometheus -->|scrapes| api
  prometheus -->|scrapes| nginx
  grafana -->|reads| prometheus
  grafana -->|sign-in| keycloak
```

- nginx is the only way in. It serves HTTPS on port 8443 and picks the service by the request's host name. It sends
  `auth.localhost` to Keycloak, `mlflow.localhost` to MLflow, `api.localhost` to the model service and
  `grafana.localhost` to Grafana.
- Keycloak issues tokens to programs and signs people in to Grafana and MLflow. It keeps its data in Postgres.
- MLflow keeps each training run in Postgres, in its own database, and the model files in a Docker volume. It can't use
  Keycloak itself, so oauth2-proxy sits in front of its site and lets only Keycloak's `admins` group in.
- The training job trains a PyTorch model on CPU, logs the run to MLflow and registers the model as a new version.
- The model service loads the newest registered model when it starts. It answers a prediction only if the request
  carries a valid Keycloak token.
- Prometheus collects metrics from the model service and nginx every 15 seconds, and keeps them for 15 days.
- Grafana shows the metrics on dashboards. People sign in to it through Keycloak, and Keycloak's `admins` group
  decides who can change it.
- Every service runs as its own Docker Compose project. They reach each other by name over one Docker network,
  `platform`, and only nginx publishes a port.

Prometheus reads the model service's `/metrics`, which nginx hides from the site. nginx has no metrics endpoint, so an
exporter turns nginx's status page into metrics.

## Where it runs

```mermaid
flowchart LR
  subgraph computer["Your computer"]
    ansible["Ansible playbook<br/>from the infra repo"]
    browser["Browser and curl<br/>trust the mkcert certificate"]
    subgraph vm["Lima VM, Ubuntu 24.04"]
      compose["Docker Compose<br/>all services"]
    end
  end
  server["Cloud test server at Hetzner<br/>same services, deleted after each test"]
  ansible -->|SSH| compose
  ansible -.->|"same playbook, SSH over Tailscale"| server
  browser -->|"HTTPS, 127.0.0.1:8443"| compose
  classDef temporary stroke-dasharray: 5 5
  class server temporary
```

Everything runs in one Lima VM on a laptop. An Ansible playbook in the `infra` repo sets up the VM and the shared
services. You start training and the model service from their own repos, inside the VM. The same playbook also sets up a
[cloud test server](how-infra-is-built.md#cloud-test-server), so local and cloud run the same way.

mkcert makes a certificate that your computer trusts, so local HTTPS works without warnings.

## A prediction, step by step

```mermaid
sequenceDiagram
  participant client as API client
  participant keycloak as Keycloak
  participant api as Model service
  participant mlflow as MLflow
  api->>mlflow: At start: newest version of fashion-mnist?
  mlflow-->>api: Version number and model files
  client->>keycloak: Client ID and secret
  keycloak-->>client: Access token, valid for 5 minutes
  client->>api: POST /predict with an image and the token
  api->>keycloak: Public keys, fetched once and kept for 5 minutes
  api->>api: Check the token's signature, expiry, issuer and audience
  api-->>client: Class and model version
```

Every request from the client goes through nginx, which this diagram leaves out. The client gets its token with the
client credentials grant. It sends the `model-api-client` ID and secret, and Keycloak returns a token for the audience
`model-api`. The model service checks each token itself, against the realm's public keys. A request without a valid
token gets 401, and the service never looks at its image.

## Design choices

| Choice | Why |
|---|---|
| One Ansible playbook for every environment | The local VM and the cloud test server are set up the same way, so what works locally works on the server |
| nginx as the only way in | One place handles HTTPS, and no other service is reachable from outside the VM |
| Keycloak tokens for programs | Each API client gets its own ID and secret, and the model service checks every token |
| Secrets in Ansible Vault | Passwords sit in git, encrypted. The vault password stays in the computer's keyring, and the same playbook reads the secrets locally and for a server |
| OpenTofu for the GitHub settings | Each repo's rules change through a PR, and a plan shows any setting someone changed by hand |
| A cloud server only for tests | It proves the platform runs outside the laptop, for a few cents, with no server to patch afterwards |

[How the infra repo is built](how-infra-is-built.md) goes through each file, why it is built that way, and the
official docs it follows.
