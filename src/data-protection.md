# Data protection

The platform learns from a public dataset and keeps no images that clients send. It handles personal data only if you
turn on [sign-in with Microsoft Entra
ID](https://github.com/njanagaraj-ai-platform/infra#sign-in-with-microsoft-entra-id): it then stores the name and email
address of each person who signs in. This page lists what it keeps, where, and for how long.

## The data

The model learns from [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist): 70,000 small greyscale
pictures of clothes, published by Zalando Research under the MIT licence. It holds no people and no personal data.

The API takes one 28 by 28 image per request, answers with a class, and keeps nothing of the image.

Keycloak has three accounts: the `admin` user, the service account of the `model-api-client` client, and the test user
`alice`, whose address is `alice@example.com`. Nobody can sign up.

With Entra ID on, Keycloak also makes an account for each person from the tenant at their first sign-in. It holds their
user name, name, email address and Entra user ID. Microsoft checks the password, so Keycloak never sees it, and Keycloak
doesn't keep Microsoft's tokens. Microsoft keeps its own sign-in records in the tenant.

## What the platform keeps

Everything lives in the Lima VM on your computer. `limactl delete platform` deletes all of it.

| What | Where | Kept for |
|---|---|---|
| Fashion-MNIST download | The training repo's `training_data` Docker volume | Until you delete the volume |
| Training runs: settings, loss and accuracy per epoch, run name | MLflow's Postgres database | Until you delete the run in MLflow |
| Model files | MLflow's `mlflow_artifacts` Docker volume | Until you delete the model version in MLflow |
| Keycloak's realm, clients, groups and users | Keycloak's Postgres database | Until you delete them in Keycloak |
| Keycloak's users: user name, name and email address, and the Entra user ID of people who sign in through Entra ID | Keycloak's Postgres database | Until you delete the user in Keycloak |
| Grafana's users: user name, name, email address and role, created at their first sign-in | Grafana's `grafana_data` Docker volume | Until you delete the user in Grafana |
| Container logs | Docker's log files on the VM's disk | Until the container is recreated, at most 100 MB per container |
| The API's request counts and times | The model service's memory | Until the service restarts |
| Metrics: the API's request counts and times, and nginx's connection counts | Prometheus's `prometheus_data` Docker volume | 15 days, or less once they take 1 GB |
| Images sent to `/predict` | Not kept | |
| Access tokens | Not kept by the API | Each token expires after 5 minutes |

MLflow records the user who started a run as `unknown`, because the training container has no user name.

The metrics hold counts and times by path and status. They hold no client addresses, tokens or images.

## What the logs hold

Each service writes its log to Docker, which keeps it in a file per container.

- nginx logs one line per request: the client's address, the time, the method and path, the status, the size of the
  answer and the client's user agent, such as `curl/8.7.1`. On the local VM the client's address is always the Docker
  network's gateway, `172.18.0.1`. nginx never logs the `Authorization` header, so tokens stay out of its log.
- The model service logs one line per request, with nginx's address, the path and the status. When it refuses a
  token, it also logs why, such as `Signature has expired`, but never the token. It never logs the image.
- Keycloak logs each failed sign-in, with the client ID, the user name that was tried and the address it came from. It
  saves no sign-in events in its database. Keycloak's
  [event storage](https://www.keycloak.org/docs/latest/server_admin/#auditing-and-events) is off unless a realm turns it
  on, and the `platform` realm doesn't.
- Grafana logs each request it redirects or refuses, with the path, the status, the client's address and, once
  someone has signed in, their name. Gravatar is off, so Grafana sends no hash of anyone's email address out.
- oauth2-proxy logs each sign-in to MLflow, with the person's user name, Keycloak ID and groups. For someone who signs
  in through Entra ID, the user name is usually an email address. nginx logs the requests, so oauth2-proxy doesn't.
- MLflow and Postgres log their own start-up and errors, not who called them.

The infra playbook sets Docker's [`local` log driver](https://docs.docker.com/engine/logging/drivers/local/), which
keeps at most 100 MB of logs per container and drops the oldest lines first. It sets no age limit, so a quiet
container keeps old lines until it is recreated. [Next steps](next-steps.md) lists an age limit.

## Secrets

Passwords and client secrets live in the infra repo's vault file, encrypted with [Ansible
Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html). The vault password stays in the Mac's
Keychain, or the keyring on Linux. In the VM, each secret is a file that only root and the user its service runs as can
read.

`scripts/get-token.sh` takes the client secret on stdin, so it never shows in the process list or the shell history.
The API checks tokens but never stores them.

## On a server

On a public server, the client addresses in nginx's log would be real people's IP addresses, which the GDPR counts as
personal data. Before the platform goes online, every log needs an age limit as well as its size limit, and each thing
the platform keeps needs a written reason. Prometheus already deletes metrics after 15 days, so its disk can't fill
up.
