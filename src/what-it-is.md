% Two fixes for the PDF, which must stay above the first heading. The template numbers chapters 0.1 and 0.2, and the
% first line makes them 1 and 2. Its code font turns -- into one long dash and ' into a curly quote, so the second line
% picks a font that keeps both.
```{raw:latex}
\renewcommand{\thesection}{\arabic{section}}
\DeclareRobustCommand{\ttfamily}{\fontencoding{TU}\fontfamily{lmtt}\selectfont}
```

# What AI Platform Lab is

AI Platform Lab is a small AI platform built as code. It trains an image model, tracks every training run, and serves
the model through an API that only signed-in clients can call.

Everything runs on one laptop. The same setup has also run on a cloud server, for a short test.

## The parts

| Part | Repo | What it does |
|---|---|---|
| Shared services | `infra` | nginx, Keycloak, Postgres, MLflow, Prometheus and Grafana, set up by Ansible in a Lima VM. It also holds the repos' GitHub settings and a cloud test server, as OpenTofu code |
| Training | `training` | Trains a small PyTorch model on Fashion-MNIST and logs each run to MLflow |
| Model service | `model-service` | Serves the latest model with FastAPI and accepts only Keycloak tokens |
| Handbook | `handbook` | This handbook |

The platform uses only public data. The model learns from
[Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist), a public set of small clothing images.

## Status

The first version works end to end. You can start the platform, train a model, and get predictions from the API with a
Keycloak token. Prometheus collects metrics from nginx and the model service, and Grafana shows them on dashboards, with
sign-in through Keycloak or, if you set it up, Microsoft Entra ID. MLflow asks for the same sign-in. OpenTofu manages
the settings of the public repos on GitHub. On 22 December 2026 the platform also ran on a [cloud test
server](how-infra-is-built.md#cloud-test-server), which was then deleted.

- [Architecture](architecture.md) shows how the parts fit together.
- The [user guide](user-guide.md) walks through the whole platform once.
- [Data protection](data-protection.md) says what the platform keeps, and for how long.
- [How the infra repo is built](how-infra-is-built.md) explains each file in the infra repo.
- [Next steps](next-steps.md) lists what comes next.
