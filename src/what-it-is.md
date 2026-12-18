% The PDF template numbers chapters 0.1, 0.2 by default. This makes them 1, 2. It must stay above the first heading.
```{raw:latex}
\renewcommand{\thesection}{\arabic{section}}
```

# What AI Platform Lab is

AI Platform Lab is a small AI platform built as code. It trains an image model, tracks every training run, and serves
the model through an API that only signed-in clients can call.

Everything runs on one laptop for now. The same setup can move to a cloud server later.

## The parts

| Part | Repo | What it does |
|---|---|---|
| Shared services | `infra` | nginx, Keycloak, Postgres, MLflow, Prometheus and Grafana, set up by Ansible in a Lima VM. It also holds the repos' GitHub settings, as OpenTofu code |
| Training | `training` | Trains a small PyTorch model on Fashion-MNIST and logs each run to MLflow |
| Model service | `model-service` | Serves the latest model with FastAPI and accepts only Keycloak tokens |
| Handbook | `handbook` | This handbook |

The platform uses only public data. The model learns from
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist), a public set of small clothing images.

## Status

The first version works end to end. You can start the platform, train a model, and get predictions from the API with
a Keycloak token. Prometheus collects metrics from nginx and the model service, and Grafana shows them on dashboards,
with sign-in through Keycloak. OpenTofu manages the settings of the public repos on GitHub.

- [Architecture](architecture.md) shows how the parts fit together.
- The [user guide](user-guide.md) walks through the whole platform once.
- [Data protection](data-protection.md) says what the platform keeps, and for how long.
- [How the infra repo is built](how-infra-is-built.md) explains each file in the infra repo.
- [Next steps](next-steps.md) lists what comes next.
