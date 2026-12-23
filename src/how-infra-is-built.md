# How the infra repo is built

This page goes through [the infra repo](https://github.com/njanagaraj-ai-platform/infra) one part at a time. For each
part it names the files, says what they do and why they are built that way, and links the official docs they follow.
The last section lists the gaps we know about.

## The VM

`lima/platform.yaml` describes the VM. Lima starts it on your computer from Ubuntu 24.04, with 4 CPUs, 8 GiB of memory
and a 40 GiB disk. Lima runs a real Ubuntu server, so the playbook sets up the VM the same way it sets up a cloud
server.

- `mounts: []` shares none of your folders with the VM. mkcert's root key sits in your home folder, and the VM
  can't see it. See [Filesystem mounts](https://lima-vm.io/docs/config/mount/).
- `containerd` is off. The playbook installs Docker, as it would on a server.
- A `provision` script adds the VM's own name to `/etc/hosts` at every boot, as Debian's installer does. sudo looks up
  that name, and without the line the lookup goes to DNS, which can hang for over 10 seconds and time out Ansible's
  `become`. The script deletes any old line first, so it is safe to run again, as
  [Lima's default template](https://github.com/lima-vm/lima/blob/master/templates/default.yaml) asks of provisioning
  scripts.
- `portForwards` sends port 8443 in the VM to 127.0.0.1:8443 on your computer, and a catch-all rule ignores every other
  port. nginx is the only way in. macOS lets only root use ports below 1024 on 127.0.0.1, so the lab uses 8443 instead
  of 443. See [Port forwarding](https://lima-vm.io/docs/config/port/).
- The catch-all rule sets `guestIPMustBeZero: false`. Since Lima 2.0, a rule for guest address 0.0.0.0 otherwise
  matches only ports bound to 0.0.0.0, and Lima would still forward a port bound to 127.0.0.1 in the VM.
- Lima copies the file when it creates the VM. To change a VM that already exists, stop it, make the same change with
  `limactl edit platform`, then start it.

## Ansible

Ansible runs on your computer and sets up the VM over SSH. The VM needs only SSH and Python, which Ubuntu already has.

| File | What it does |
|---|---|
| `ansible.cfg` | Points Ansible at the inventory and at the vault password script |
| `inventory/hosts.yml` | Lists the one host, `lima-platform`, in the group `local`. It uses the SSH settings Lima writes to `~/.lima/platform/ssh.config` |
| `inventory/cloud.yml` | Lists only the [cloud test server](how-infra-is-built.md#cloud-test-server), in the group `cloud`. The playbook runs on every host in an inventory, so two files keep the VM and the server apart |
| `site.yml` | The playbook. It runs the `docker`, `nginx`, `postgres`, `keycloak`, `mlflow`, `prometheus` and `grafana` roles, in that order. nginx's Compose project creates the `platform` network, and Postgres creates Keycloak's and MLflow's databases |
| `requirements.yml` | Pins the `community.docker` collection, which the roles use to run Docker Compose |
| `roles/` | One role per service. Each role holds its tasks, its defaults and the files it deploys |

Ansible reads `ansible.cfg` from the folder you run it in, so run every command from `infra/`. A second run with no
changes reports `changed=0`, and `--check --diff` shows what a run would change without changing it.

Docs: [the configuration
file](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html#the-configuration-file),
[inventory](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html),
[roles](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html), [installing
collections](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_installing.html), [check
mode and diff mode](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_checkmode.html).

## Docker

`roles/docker/tasks/main.yml` follows
[Docker's install guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/), one task per step:

1. Remove `docker.io`, `docker-compose-v2` and the other Ubuntu packages that the guide calls unofficial. 2. Add
Docker's apt repository and its signing key, with
[`deb822_repository`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/deb822_repository_module.html).
3. Install `docker-ce`, `docker-ce-cli`, `containerd.io` and the Buildx and Compose plugins. 4. Start Docker, and start
it at every boot.

## nginx

nginx is the only way in. It serves HTTPS on 127.0.0.1:8443 and passes each request to the right container on the
`platform` Docker network. The role is in `roles/nginx/`. Its `files/` folder holds the Compose file, the config in
`conf.d/` and the test page.

- The image is `nginxinc/nginx-unprivileged`, pinned by digest. It is NGINX's own image that runs nginx as a normal
  user, and the digest stops the image changing under the same tag. See
  [docker-nginx-unprivileged](https://github.com/nginx/docker-nginx-unprivileged).
- The container has a read-only filesystem, a `tmpfs` for `/tmp`, no Linux capabilities and `no-new-privileges`. A
  compromised nginx can't change its own files or gain privileges. See the
  [Compose container spec](https://docs.docker.com/reference/compose-file/container-spec/).
- mkcert makes the certificate on your computer, for `localhost`, `auth.localhost`, `mlflow.localhost`,
  `grafana.localhost` and `api.localhost`. The browser trusts it, so HTTPS works without warnings, and only the site
  certificate and key go to the VM. `*.localhost` names always point to your own machine. See
  [mkcert](https://github.com/FiloSottile/mkcert) and [RFC 6761, section
  6.3](https://www.rfc-editor.org/rfc/rfc6761.html#section-6.3).
- The config and certificates are mounted as folders, not single files. Ansible replaces a changed file with a new
  one, and a single-file mount would keep showing the old one.
- A changed config or certificate reloads nginx instead of restarting it. A reload keeps serving while nginx swaps in
  the new config. See [nginx's beginner's guide](https://nginx.org/en/docs/beginners_guide.html).
- Every run checks the config with `nginx -t` in a throwaway container, before Compose starts nginx. The beginner's
  guide says nginx rolls back a reload with a broken config and carries on, so a mistake would go unnoticed. A check
  inside a [handler](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html) would run
  only when a file changes, so the retry of a failed run would pass. The check uses
  [`docker_compose_v2_run`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_run_module.html).
- The role deletes any config in `conf.d` that it no longer has. `copy` never deletes files, and nginx loads every
  file in `conf.d`.
- `conf.d/http.conf` holds the settings every server shares: the certificate, the TLS session cache, Docker's DNS server
  and the forwarded headers. Each service then has a short file with its name and paths: `auth.conf` for Keycloak,
  `mlflow.conf` for MLflow, `api.conf` for the model service and `grafana.conf` for Grafana. The TLS session cache lets
  returning clients skip the full handshake. See
  [Configuring HTTPS servers](https://nginx.org/en/docs/http/configuring_https_servers.html).
- `api.conf` passes `api.localhost` to the model service at `model-service:8000`, which the
  [model-service repo](https://github.com/njanagaraj-ai-platform/model-service) starts. It answers 404 for `/metrics`,
  because only Prometheus reads the metrics, inside Docker. nginx matches the decoded path, so `/%6Detrics` gets the
  404 too. See [`location`](https://nginx.org/en/docs/http/ngx_http_core_module.html#location).
- `status.conf` serves nginx's [status page](https://nginx.org/en/docs/http/ngx_http_stub_status_module.html) on port
  8080, for the Prometheus exporter. Compose doesn't publish port 8080, so only containers on the `platform` network
  reach it.
- The test page's server is the `default_server`. A request for a name no server has lands there, not on Keycloak.
  Keycloak's reverse proxy guide warns against making Keycloak the default when services share one certificate.
- `proxy_pass` uses a variable, so nginx looks the service's container up on each request, through Docker's DNS server
  at 127.0.0.11. nginx then starts and passes its config check while a service is down, and answers 502 for that
  service only. With a plain name, nginx would refuse to start. See
  [`proxy_pass`](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass) and
  [`resolver`](https://nginx.org/en/docs/http/ngx_http_core_module.html#resolver).
- nginx overwrites the `X-Forwarded-*` headers instead of appending to them, and drops other headers that name a
  client, such as `X-Real-IP`. A client can't forge them. Keycloak's
  [reverse proxy guide](https://www.keycloak.org/server/reverseproxy) lists these headers.
- A health check runs in the container, and the playbook waits for it, so a run fails if nginx doesn't answer. See
  [`healthcheck`](https://docs.docker.com/reference/compose-file/workload-spec/#healthcheck) and
  [`docker_compose_v2`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_module.html).

NGINX also publishes an Ansible role, but it installs nginx as a package on the server. Every service here runs as a
container on the `platform` network, so nginx does too, and reaches the other services by name.

## Postgres

Postgres holds Keycloak's and MLflow's data, each in its own database. The role is in `roles/postgres/`, and it
follows the [Postgres image docs](https://hub.docker.com/_/postgres).

- The image is `postgres:18.7-alpine`, pinned by digest.
- It runs as the image's `postgres` user, uid 70, from the start, instead of starting as root and switching. The image
  docs cover this under "Arbitrary `--user` Notes".
- It has a read-only filesystem, with a `tmpfs` for `/tmp` and for `/var/run/postgresql`, where it keeps its socket.
  It has no Linux capabilities and `no-new-privileges`.
- It publishes no port. Other containers reach it at `postgres:5432` on the `platform` network. nginx's Compose project
  creates that network, so Postgres joins it as `external`. See
  [networks](https://docs.docker.com/reference/compose-file/networks/).
- Its data is in a Docker volume at `/var/lib/postgresql`, the folder the image docs name from Postgres 18 on.
- The password reaches Postgres as a [Compose secret](https://docs.docker.com/compose/how-tos/use-secrets/), a file at
  `/run/secrets/postgres_password`. The image reads it through `POSTGRES_PASSWORD_FILE`, as its "Docker Secrets"
  section describes.
- The health check runs [`pg_isready`](https://www.postgresql.org/docs/18/app-pg-isready.html) over TCP. While the
  image creates the database, a temporary server listens only on the socket, so a socket check could pass too early.
- Postgres reads the password only on the first start, when it creates the database. To change it later, use
  [`ALTER ROLE`](https://www.postgresql.org/docs/18/sql-alterrole.html) as well as the vault.
- Each service gets its own login role and a database that role owns, so it can't reach another service's data.
  `postgres_databases` in `vars.yml` lists them. The image creates only the superuser, so the role runs `psql` in the
  container with
  [`docker_compose_v2_exec`](https://docs.ansible.com/projects/ansible/latest/collections/community/docker/docker_compose_v2_exec_module.html).
  The SQL goes in on stdin, so the password doesn't show in a process list. It checks before it creates, so a second run
  changes nothing.

## Keycloak

Keycloak signs people and programs in. It runs at `https://auth.localhost:8443`, behind nginx, and keeps its data in
Postgres. The role is in `roles/keycloak/`. It follows Keycloak's guides on
[containers](https://www.keycloak.org/server/containers), [reverse
proxies](https://www.keycloak.org/server/reverseproxy) and [the hostname](https://www.keycloak.org/server/hostname).

- Keycloak runs in production mode, with `start`. The container guide says `start-dev` has insecure defaults.
- The role builds its own image from `quay.io/keycloak/keycloak:26.8.2`, pinned by digest. The Dockerfile runs
  `kc.sh build` with the build-time options: Postgres as the database, and health checks on. The container then runs
  `start --optimized`, which skips that build. This is what the container guide recommends. Without it, Keycloak
  would rebuild itself at every start, which is slower and needs a writable filesystem.
- Compose builds the image on every run, with `build: always`. Docker's cache makes that quick, and the task reports
  a change only when the image changes.
- It runs as the image's `keycloak` user, uid 1000 in group root. Its filesystem is read-only, with a `tmpfs` for
  `/tmp` and one for `/opt/keycloak/data`, where Keycloak writes transaction logs and temporary files. Without the
  second one, each start takes 30 seconds longer. It has no Linux capabilities and `no-new-privileges`.
- Memory is capped at 1 GiB. The JVM's heap grows to 70% of the container's memory, so the container guide says to
  always set a limit.
- `KC_HOSTNAME` is the full URL, `https://auth.localhost:8443`. Keycloak builds every link and token issuer from it,
  never from a request's headers, so a forged `Host` header can't change them.
- nginx ends TLS and sends plain HTTP to Keycloak's port 8080, over the `platform` network. The reverse proxy guide
  calls this edge termination. `KC_PROXY_HEADERS=xforwarded` lets Keycloak read nginx's `X-Forwarded-*` headers, to
  learn the client's address and that the request came over HTTPS.
- nginx passes only the paths the guide says to expose: `/realms/`, `/resources/` and `/.well-known/`. It also passes
  `/admin/`, the admin console, and doesn't block `/realms/master/`, where admins sign in. The guide says to keep both
  internal. Locally they are, because nginx listens only on your computer. `/health` and `/metrics` stay on Keycloak's
  management port, 9000, which nginx never reaches.
- The database and admin passwords reach Keycloak in a config file, mounted as a Compose secret at
  `/run/secrets/keycloak.conf`. Keycloak reads options from this file as well as from the environment, so the
  passwords stay out of `docker inspect`. See [configuring Keycloak](https://www.keycloak.org/server/configuration).
  The file is `root:root 0440` on the host, so only root there can read it.
- Keycloak starts with `--import-realm` and creates the `platform` realm from `templates/platform-realm.json.j2`.
  Ansible fills in the client secrets and `alice`'s password from the vault and writes the file to the secrets folder,
  so the file in git holds no secret. Compose mounts it as a secret in `/opt/keycloak/data/import/`, the folder
  `--import-realm` reads. See
  [importing a realm during startup](https://www.keycloak.org/server/importExport#_importing_a_realm_during_startup).
- Programs get a token for the model API with the `model-api-client` client, using the client credentials grant, so the
  client has a service account and every browser sign-in flow is off. An audience mapper adds `model-api` to each
  token's audience, so the model API can check that a token was made for it. See
  [service accounts](https://www.keycloak.org/docs/latest/server_admin/index.html#_service_accounts) and
  [audience support](https://www.keycloak.org/docs/latest/server_admin/index.html#audience-support).
- People sign in to Grafana with the `grafana` client, using the authorization code flow with PKCE. A group mapper
  puts the user's groups in a `groups` claim, which Grafana turns into roles. The realm has one group, `admins`, and
  one test user, `alice`, in it. See
  [group mappers](https://www.keycloak.org/docs/latest/server_admin/index.html#_protocol-mappers).
- People can also sign in with Microsoft Entra ID, through Keycloak's [identity
  brokering](https://www.keycloak.org/docs/latest/server_admin/index.html#_identity_broker_oidc). A mapper puts members
  of one Entra group in `admins`, and Keycloak checks it at every sign-in. The app is registered for a single tenant, so
  Microsoft refuses everyone else. The tenant's details come from the vault, and a vault without them leaves Entra ID
  off. `alice` works either way.
- Keycloak skips the import when the realm already exists, so a change to the file doesn't reach a running realm.
  The [infra README](https://github.com/njanagaraj-ai-platform/infra#working-on-it) says how to apply one.
- The health check asks for `/health/ready` on port 9000. The image has no curl, so the check uses bash's `/dev/tcp`,
  as the [health guide](https://www.keycloak.org/observability/health) shows.
- Keycloak creates the `admin` user on its first start, from the bootstrap admin options. Later starts leave it alone.

## MLflow

MLflow tracks the training runs and holds the models the API serves. It runs at `https://mlflow.localhost:8443`,
behind nginx, and other containers reach it at `http://mlflow:5000` on the `platform` network. The role is in
`roles/mlflow/`. It follows MLflow's guides on
[the tracking server](https://mlflow.org/docs/latest/self-hosting/architecture/tracking-server/),
[network security](https://mlflow.org/docs/latest/self-hosting/security/network/) and
[the backend store](https://mlflow.org/docs/latest/self-hosting/architecture/backend-store/).

- The role builds its own image from `ghcr.io/mlflow/mlflow:v3.18.1`, pinned by digest. MLflow's image has no Postgres
  driver, so the Dockerfile installs `psycopg`, the driver SQLAlchemy uses for `postgresql://` addresses. See
  [SQLAlchemy's psycopg
  dialect](https://docs.sqlalchemy.org/en/21/dialects/postgresql.html#module-sqlalchemy.dialects.postgresql.psycopg).
  Compose builds it on every run, as for Keycloak.
- MLflow's image runs as root. The Dockerfile switches to uid 10001, which no user on the host has, so no host user
  can read MLflow's files. Its filesystem is read-only, with a `tmpfs` for `/tmp`, which is also its `HOME`. It has
  no Linux capabilities and `no-new-privileges`.
- Runs go in the `mlflow` database in Postgres. Model files go in the `mlflow_artifacts` Docker volume, at
  `/mlartifacts`. With `--artifacts-destination`, clients send and fetch model files through MLflow, so they need
  no access to the volume.
- The Dockerfile creates `/mlartifacts` and gives it to uid 10001. A new volume takes the owner of the folder it mounts
  over, so MLflow can write to it. See [populate a volume using a
  container](https://docs.docker.com/engine/storage/volumes/#populate-a-volume-using-a-container).
- The database password is in a [libpq password file](https://www.postgresql.org/docs/18/libpq-pgpass.html), mounted
  as a Compose secret at `/run/secrets/pgpass`, which `PGPASSFILE` names. The database address in
  `--backend-store-uri` has no password, so neither MLflow's command line nor `docker inspect` shows it. libpq
  ignores the file unless only its owner can read it, so on the host it belongs to uid 10001, with mode `0400`.
- MLflow can't use Keycloak itself, so nginx sends its site to
  [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/openid_connect), in the same Compose
  project. The proxy has people sign in through Keycloak with the `mlflow` client, using the authorization code flow with
  PKCE, and lets only the `admins` group through. MLflow has no read-only role, so whoever gets in can delete and
  register models. After an hour the proxy asks Keycloak again.
- `--allowed-hosts` lists the `Host` headers MLflow accepts: `mlflow.localhost` from the site, and `mlflow:5000` from
  other containers. `--cors-allowed-origins` names the site's own address, which the browser sends as the `Origin` of
  the UI's requests. Without it, MLflow blocks every POST from the UI.
- MLflow runs one web worker instead of 4, and its background jobs are off with `MLFLOW_SERVER_ENABLE_JOB_EXECUTION`.
  One person uses it, and each worker holds a full copy of MLflow in memory. The background jobs run GenAI features the
  platform doesn't use, and they use about 2 GiB. See [MLflow's environment
  variables](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.environment_variables.html#mlflow.environment_variables.MLFLOW_SERVER_ENABLE_JOB_EXECUTION).
- `MLFLOW_DISABLE_TELEMETRY` stops MLflow sending usage data to its developers, which MLflow 3 does by default. See
  [usage tracking](https://mlflow.org/docs/latest/community/usage-tracking/).
- The image has no curl, so the health check asks for `/health` with Python. It uses `mlflow:5000`, one of the
  allowed hosts.
- A new MLflow version can change its database tables, and MLflow then won't start until you upgrade them. The
  [infra README](https://github.com/njanagaraj-ai-platform/infra#working-on-it) has the command.

## Prometheus

Prometheus collects metrics from nginx and the model service. It publishes no port, and Grafana reaches it at
`http://prometheus:9090` on the `platform` network. The role is in `roles/prometheus/`. It follows Prometheus's guides
on [installation](https://prometheus.io/docs/prometheus/latest/installation/),
[configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) and
[storage](https://prometheus.io/docs/prometheus/latest/storage/).

- The image is `prom/prometheus`, pinned by digest. It runs as `nobody`, with a read-only filesystem, no Linux
  capabilities and `no-new-privileges`. Its data goes in the `prometheus_data` Docker volume.
- `files/config/prometheus.yml` names two targets, which Prometheus finds by name on the `platform` network:
  `model-service:8000` and `nginx-exporter:9113`. It collects from both every 15 seconds.
- nginx has no Prometheus endpoint of its own. NGINX's official
  [Prometheus exporter](https://github.com/nginx/nginx-prometheus-exporter) reads nginx's status page and serves the
  numbers as metrics. It runs in the same Compose project, as uid 1001, with a read-only filesystem. Its image holds
  only the exporter, so it has no health check. Prometheus's target health shows whether it answers.
- Prometheus deletes data after 15 days, or sooner once it takes 1 GB, so it can't fill the disk. The
  `--storage.tsdb.retention.time` and `--storage.tsdb.retention.size` flags set this. See
  [operational aspects](https://prometheus.io/docs/prometheus/latest/storage/#operational-aspects).
- Every run checks the config with `promtool check config` in a throwaway container, as for nginx. A changed config
  then reloads Prometheus with SIGHUP, so it keeps collecting.
- Prometheus has no page of its own. Grafana shows its metrics, and the
  [infra README](https://github.com/njanagaraj-ai-platform/infra#layout) has a command that lists the targets and
  their health.

## Grafana

Grafana shows the metrics on dashboards. It runs at `https://grafana.localhost:8443`, behind nginx, and people sign in
to it through Keycloak. The role is in `roles/grafana/`. It follows Grafana's guides on [Keycloak
sign-in](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/keycloak/),
[Docker](https://grafana.com/docs/grafana/latest/setup-grafana/configure-docker/) and
[provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).

- The image is `grafana/grafana`, pinned by digest. It runs as uid 472 in group root, with a read-only filesystem, a
  `tmpfs` for `/tmp`, no Linux capabilities and `no-new-privileges`. Its users and settings go in the `grafana_data`
  Docker volume.
- Settings come from `GF_` variables in the Compose file. A variable whose name ends in `__FILE` names a Compose
  secret, so the client secret and the admin password stay out of `docker inspect`.
- People sign in only through Keycloak. Grafana's login form, sign-up and basic auth are off. Grafana's own `admin`
  gets a random password from the vault, so it never keeps the default password `admin`.
- The browser goes to Keycloak through nginx. Grafana exchanges the sign-in code and reads the user's details at
  `keycloak:8080`, over the `platform` network.
- Members of Keycloak's `admins` group get the Admin role, and everyone else gets Viewer. Grafana sets the role at
  every sign-in, so a change in Keycloak applies the next time the person signs in.
- Signing out of Grafana signs out of Keycloak too. The `grafana` client accepts only Grafana's own address as the
  place to return to.
- The Prometheus connection and the **Model API** dashboard load from `files/`. Grafana checks the dashboard folder
  every 10 seconds. It can't save changes made in the browser back to the file, so it doesn't let you save them.
- Usage reports, update checks, the news feed, plugin installs, Gravatar, Grafana Live and Grafana's own `/metrics`
  are off. Gravatar would get a hash of each person's email address.

## Secrets

```mermaid
flowchart LR
  keychain["Keychain or keyring<br/>vault password"]
  script["vault-pass-client.sh"]
  vault[("vault.yml<br/>encrypted, in git")]
  ansible["ansible-playbook"]
  file["Secret files on the VM<br/>root and the container only"]
  postgres["Postgres container<br/>/run/secrets/postgres_password"]
  keycloak["Keycloak container<br/>/run/secrets/keycloak.conf<br/>platform-realm.json"]
  mlflow["MLflow container<br/>/run/secrets/pgpass"]
  grafana["Grafana container<br/>/run/secrets/client_secret<br/>/run/secrets/admin_password"]
  keychain --> script --> ansible
  vault --> ansible
  ansible -->|"writes them, with no_log"| file
  file -->|"Compose secret"| postgres
  file -->|"Compose secret"| keycloak
  file -->|"Compose secret"| mlflow
  file -->|"Compose secret"| grafana
```

- Secrets live in `inventory/group_vars/local/vault.yml` for the VM and `inventory/group_vars/cloud/vault.yml` for the
  cloud test server, encrypted with
  [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html). The two share no passwords.
  Only encrypted secrets go in git.
- Each secret's name starts with `vault_`. `inventory/group_vars/all/vars.yml` maps each one to the name the roles use,
  so you can search for a variable without decrypting anything. This is close to the layout the [Ansible
  tips](https://docs.ansible.com/projects/ansible/latest/tips_tricks/ansible_tips_tricks.html#keep-vaulted-variables-safely-visible)
  suggest.
- `ansible.cfg` sets `vault_password_file` to `vault-pass-client.sh`. Ansible runs the script on every command and uses
  what it prints as the vault password. The script reads it from the Keychain item `ai-platform-lab-vault`, or on Linux
  from the desktop's keyring with `secret-tool`. See [vault password client
  scripts](https://docs.ansible.com/projects/ansible/latest/vault_guide/vault_managing_passwords.html#storing-passwords-in-third-party-tools-with-vault-password-client-scripts).
- Each password is made with `openssl rand -hex 32`. Keycloak's config file reads a backslash as an escape, and a
  libpq password file reads a backslash or a colon as special. Hex has neither, so no file needs escaping.
- Tasks that handle a secret set `no_log`, so `-v` and `--diff` don't print it. See the
  [Ansible FAQ](https://docs.ansible.com/projects/ansible/latest/reference_appendices/faq.html).
- CI has no keyring, so it gives Ansible a dummy password. ansible-lint's syntax check doesn't decrypt the vault, so
  CI never needs the real one.
- A fresh clone can't decrypt the vault files. Make your own: delete the file, run `ansible-vault create` on the same
  path, and set each `vault_` variable that `vars.yml` uses.

A Vault file sits in git, encrypted, and the same playbook reads it everywhere. A git-ignored `.env` file would have to
be copied to each machine by hand, and SOPS would be a second tool for the same job. Each group of hosts has its own
folder with its own Vault file and its own passwords, as in the
[sample Ansible setup](https://docs.ansible.com/projects/ansible/latest/tips_tricks/sample_setup.html).

## GitHub settings

`tofu/github/` holds the settings of the org's public repos, as code for [OpenTofu](https://opentofu.org/docs/), the
open-source fork of Terraform. A setting changes through a PR, and `tofu plan` shows any setting someone changed by
hand. The [README](https://github.com/njanagaraj-ai-platform/infra#github-settings) has the commands.

- `main.tf` lists the five public repos once, with the checks a PR must pass in each. From that list it sets how PRs
  merge, Dependabot, secret scanning with push protection, and the ruleset that protects each `main`.
- The repos existed before this code. [Import blocks](https://opentofu.org/docs/language/import/) bring in what is
  there, so OpenTofu doesn't create anything twice. The import changed nothing on GitHub.
- `prevent_destroy` makes OpenTofu refuse any plan that would delete a repo.
- OpenTofu records what it manages in a state file. The file stays on the laptop and git ignores it. OpenTofu
  [encrypts it](https://opentofu.org/docs/language/state/encryption/) with the vault password, and `enforced` stops it
  from ever writing plain text. If the file is lost, the next `tofu apply` imports everything again.
- The GitHub token is the one `gh` signs in with. OpenTofu reads it from `GITHUB_TOKEN`, so none of its files hold it.
- GitHub's API shows the org's two-factor rule but can't change it. A
  [check block](https://opentofu.org/docs/language/checks/) warns on each plan if the rule is off.
- `versions.tf` pins the GitHub provider, and `.terraform.lock.hcl` holds its checksums.
- Two things are left out. `planning` is private, and rulesets on a private repo need a paid plan. The org-wide
  settings need the org's billing email, which doesn't belong in a public repo.

## Cloud test server

`tofu/hetzner/` creates a small server at [Hetzner](https://www.hetzner.com/cloud) for a test, and deletes it
afterwards. The [README](https://github.com/njanagaraj-ai-platform/infra#cloud-test-server) has the commands.

- **No open ports.** The firewall has no rules, so Hetzner blocks every connection from the internet. On first boot the
  server joins [Tailscale](https://tailscale.com/kb/1293/cloud-init), a private network, and Ansible reaches it only
  there. An SSH tunnel over Tailscale opens the sites, at the same addresses as on the VM.
- **Tested in CI.** `tofu test` runs against a fake Hetzner. It fails if the firewall gets a rule or the server loses
  its firewall.
- **Encrypted state.** It works the same way as in `tofu/github/`.

The first test was on 22 December 2026, on a `cpx32` server with 4 x86 cores and 8 GB of memory:

| Step | Result |
|---|---|
| Ports 22, 80, 443 and 8443 on the public address | All blocked |
| Playbook | About 5 minutes, no errors. A second run reported `changed=0` |
| Training | 51 seconds, 86.9% accuracy |
| Prediction through the tunnel | The right answer with a token, and 401 without one |
| `tofu destroy` | Nothing left in the project, about 15 minutes after the server was created |

Two shortcuts are fine for a server that lives for minutes, but not for one that stays:

- Ansible signs in as root. A server that stays needs an admin user with sudo, and SSH that listens only on Tailscale.
- The Tailscale key is in the server's setup data, which the server's containers may be able to read. The key works once
  and expires after a day, so a copy is no use.

## Checks

[pre-commit](https://pre-commit.com/) runs these before each commit, and CI runs them again on every push and pull
request. Each hook is pinned to a commit SHA, and KICS to an image digest.

| Tool | What it checks |
|---|---|
| [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) | Whitespace, YAML syntax, merge markers, large files and private keys |
| [yamllint](https://yamllint.readthedocs.io/en/stable/) | YAML style, in strict mode |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Secrets in each commit. CI also scans the whole git history |
| [ansible-lint](https://docs.ansible.com/projects/lint/) | Ansible syntax and good practice |
| [zizmor](https://docs.zizmor.sh/) | Security problems in the workflows and the Dependabot config |
| [KICS](https://docs.kics.io/latest/running-kics/) | Security problems in the Ansible, Compose and OpenTofu files |

CI also runs `tofu fmt -check`, `tofu validate` and `tofu test` on the OpenTofu files. Those jobs have no tokens, so
they can't change GitHub's settings or create a server.

KICS skips these findings, each with a comment that says why:

- One wants `no_log` for every task in `ansible.cfg`, which would hide all output. Tasks that handle secrets set
  `no_log` themselves instead.
- [Shared Volumes Between
  Containers](https://docs.kics.io/latest/queries/dockercompose-queries/8c978947-0ff6-485c-b0c2-0bfca6026466/) flags the
  Postgres, MLflow, Prometheus and Grafana volumes, although only one service uses each. Those four Compose files switch
  off that one rule, and KICS still checks the rest of each file.
- [Healthcheck Instruction
  Missing](https://docs.kics.io/latest/queries/dockerfile-queries/b03a748a-542d-44f4-bb86-9199ab4fd2d5/) wants a
  `HEALTHCHECK` in each Dockerfile. Keycloak's and MLflow's Dockerfiles switch it off, because their health checks are
  in their Compose files.
- Healthcheck Not Set wants a health check for the nginx exporter. Its image has nothing to run one with, and
  Prometheus shows whether the exporter answers.
- [GitHub Repository Set To
  Public](https://docs.kics.io/latest/queries/terraform-queries/15d8a7fd-465a-4d15-a868-add86552f17b/) wants every repo
  private. These repos are public on purpose.

The CI workflow's token is read-only, and every action is pinned to a commit SHA, as GitHub's
[secure use guide](https://docs.github.com/en/actions/reference/security/secure-use) and
[GITHUB_TOKEN guide](https://docs.github.com/en/actions/tutorials/authenticate-with-github_token) advise.

Dependabot checks the actions, the Compose images, the Dockerfiles' base images and the OpenTofu providers every week.
It waits 7 days before it proposes a new release, so a hijacked release is likely caught first. Security updates don't
wait. Images from `ghcr.io` and `quay.io` don't either, because Dependabot has no verified release dates for them. That
covers MLflow and Keycloak, so check the release date before you merge those. See the [Dependabot
options](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference).
GitHub's [push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection) also
blocks a push that contains a known type of secret.

## Known gaps

- The Docker role doesn't handle a VM that already has Ubuntu's `docker.io`. Removing it can leave `docker.socket`
  marked as running with no socket file, and Docker then fails to start. `systemctl restart docker.socket` fixes
  it. A fresh VM or server never has `docker.io`.
- When the nginx config check fails, the broken file stays on the VM until you fix it. nginx keeps serving the last good
  config, but it would fail to start if the VM rebooted first. Checking a staged copy before it replaces the live one
  would close this.
- Changing a password in the vault doesn't change it where it is already set. Postgres's superuser and each
  service's role need `ALTER ROLE` as well, and Keycloak's `admin` needs a change in Keycloak. A new client secret
  reaches Keycloak only when it imports the realm again.
- nginx sends plain HTTP to Keycloak. Keycloak's reverse proxy guide prefers re-encrypt, where nginx opens a second
  TLS connection to Keycloak, which needs a second certificate. Here the hop never leaves the VM, and Keycloak
  publishes no port. Revisit this for a public server.
- Any container on the `platform` network can reach Keycloak directly and set its own `X-Forwarded-*` headers. The
  reverse proxy guide suggests letting Keycloak accept connections only from the proxy.
- The playbook can't change a realm that exists. A change to the realm file needs you to delete the realm by hand
  and restart Keycloak.
- `admin` is Keycloak's temporary bootstrap admin. Keycloak suggests making a permanent admin and deleting the
  temporary one. The admin lives in the `master` realm, and the realm file covers only `platform`, so nothing does
  this yet.
- MLflow's site asks for a sign-in, but any container on the `platform` network can still reach MLflow directly, without
  one. Training and the model service rely on that. A separate network for them would keep the other containers out.
- Nothing runs `tofu plan` on a schedule, so a GitHub setting changed by hand shows up only when an admin runs it. CI
  would need a token that can administer the repos.
