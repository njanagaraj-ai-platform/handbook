# User guide

This guide takes you through the whole platform once. You start it, train a model, ask the API for a prediction with
a token, and look at the run and the API's metrics. Each repo's README has more detail on its own part.

## Before you start

You need a Mac or a Linux computer with [Homebrew](https://brew.sh/). Clone the infra and model-service repos into the
same folder. The commands below assume they sit side by side:

```bash
git clone https://github.com/njanagaraj-ai-platform/infra.git
git clone https://github.com/njanagaraj-ai-platform/model-service.git
```

Then do the one-time setup in the infra README's
[Run it locally](https://github.com/njanagaraj-ai-platform/infra#run-it-locally) section: install Lima, Ansible and
mkcert, trust mkcert's certificates, and keep a vault password in your Keychain. On Linux, its
[On Linux](https://github.com/njanagaraj-ai-platform/infra#on-linux) section lists what differs.

The vault file in git, `inventory/group_vars/local/vault.yml`, is encrypted with the repo owner's password. In a fresh
clone, make your own, as the infra README's
[Working on it](https://github.com/njanagaraj-ai-platform/infra#working-on-it) section says.

## 1. Start the platform

From the `infra` folder, create the VM and set it up. The first run downloads Ubuntu and every image, so it takes a
while:

```bash
cd infra
limactl start --name platform lima/platform.yaml
ansible-galaxy collection install -r requirements.yml
ansible-playbook site.yml
```

Open https://localhost:8443. You should see a test page and no certificate warning.

The playbook starts nginx, Postgres, Keycloak, MLflow, Prometheus and Grafana. Run it again whenever you change
something in `infra`. It only changes what differs.

## 2. Train a model

Training runs inside the VM. Open a shell there, clone the training repo, and run one training job:

```bash
limactl shell platform
git clone https://github.com/njanagaraj-ai-platform/training.git
cd training
sudo docker compose run --rm train
```

The first run downloads Fashion-MNIST, about 30 MB. Then it trains for 5 epochs, in about a minute, and prints the
accuracy after each one. It ends at about 87%.

Open https://mlflow.localhost:8443 on your computer. Keycloak asks you to sign in: use `alice`, the realm's test user.
This copies her password to your clipboard. Run it in the infra folder:

```bash
ansible-vault view inventory/group_vars/local/vault.yml \
  | awk -F'"' '/^vault_keycloak_test_user_password:/ {printf "%s", $2}' | pbcopy
```

In MLflow, look at:

- **Experiments, `fashion-mnist`**: the run, with its settings and its loss and accuracy per epoch.
- **Models, `fashion-mnist`**: a new version of the model, which this run registered.

## 3. Start the model service

Still in the VM shell, clone the model-service repo and start it:

```bash
cd ~
git clone https://github.com/njanagaraj-ai-platform/model-service.git
cd model-service
sudo docker compose up --detach --build
exit
```

`exit` takes you back to your computer. Check that the service has loaded the model:

```bash
curl https://api.localhost:8443/health
```

```json
{"model_loaded":true,"model_version":1}
```

`model_version` is the newest version in MLflow. Until the service has loaded it, `/health` answers
`{"model_loaded":false,"model_version":null}`. That takes a few seconds after the start.

## 4. Ask for a prediction

The API needs a token from Keycloak. Without one it answers 401. From the `model-service` folder on your computer:

```bash
cd ../model-service
curl --json @examples/ankle-boot.json https://api.localhost:8443/predict
```

```json
{"detail":"Send a Keycloak access token: Authorization: Bearer <token>"}
```

Get a token with the `model-api-client` client. Its secret is in the infra vault, and `scripts/get-token.sh` sends it
to Keycloak without showing it. Then send the token with the image:

```bash
TOKEN=$(cd ../infra && ansible-vault view inventory/group_vars/local/vault.yml \
  | awk -F'"' '/^vault_keycloak_model_api_client_secret:/ {printf "%s", $2}' \
  | ../model-service/scripts/get-token.sh)
curl --json @examples/ankle-boot.json --oauth2-bearer "$TOKEN" \
  https://api.localhost:8443/predict
```

```json
{"label":9,"class":"Ankle boot","model_version":1}
```

`examples/ankle-boot.json` is the first image in Fashion-MNIST's test set: 28 rows of 28 grey values. A token lasts 5
minutes. After that, the API answers 401 again, and you get a new token with the same command.

To try the API in a browser, open https://api.localhost:8443/docs, choose **Authorize**, and paste the token.

## 5. Look at the metrics

The model service counts its requests by route and status, and times them. Prometheus collects these numbers every
15 seconds, with nginx's connection counts, and Grafana shows them.

Open https://grafana.localhost:8443 and choose **Sign in with Keycloak**. If Keycloak asks, sign in as `alice` again, as
in step 2.

`alice` is in Keycloak's `admins` group, so Grafana makes her an admin. Everyone else can only view. People can also
sign in with [Microsoft Entra ID](https://github.com/njanagaraj-ai-platform/infra#sign-in-with-microsoft-entra-id), if
you set it up.

Open **Dashboards**, then **Model API**. It shows requests by path, errors by status, how long predictions take, and
nginx's open connections. The 401 from step 4 shows under errors.

To ask Prometheus directly, run the query inside its container. Prometheus publishes no port:

```bash
limactl shell platform sudo docker exec prometheus-prometheus-1 \
  promtool query instant http://localhost:9090 \
  'sum by (path, status) (http_requests_total)'
```

```text
{path="/health", status="200"} => 12 @[1797589220.867]
{path="/predict", status="401"} => 1 @[1797589220.867]
{path="/predict", status="200"} => 1 @[1797589220.867]
```

The counts include the service's own health checks, and start again from zero when the service restarts.

## 6. Serve a new version

Each training run registers a new version. The service loads the newest one when it starts, so train again and
restart it:

```bash
limactl shell platform
cd ~/training
sudo docker compose run --rm train
cd ~/model-service
sudo docker compose restart
exit
```

`curl https://api.localhost:8443/health` now shows the new `model_version`, and so do the predictions.

## Stop or remove it

`limactl stop platform` stops the VM, and `limactl start platform` starts it again with everything as it was. The
services start by themselves.

`limactl delete platform` deletes the VM, with every run, model, log and secret file in it. The repos and the vault on
your computer stay.
