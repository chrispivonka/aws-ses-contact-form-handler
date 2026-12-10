# AWS SES Contact Form Handler

[![Pipeline](https://github.com/chrispivonka/aws-ses-contact-form-handler/actions/workflows/pipeline.yml/badge.svg?branch=main)](https://github.com/chrispivonka/aws-ses-contact-form-handler/actions/workflows/pipeline.yml)
[![Release](https://img.shields.io/github/v/release/chrispivonka/aws-ses-contact-form-handler?sort=semver)](https://github.com/chrispivonka/aws-ses-contact-form-handler/releases/latest)
[![Last commit](https://img.shields.io/github/last-commit/chrispivonka/aws-ses-contact-form-handler/main)](https://github.com/chrispivonka/aws-ses-contact-form-handler/commits/main)
[![Open PRs](https://img.shields.io/github/issues-pr/chrispivonka/aws-ses-contact-form-handler)](https://github.com/chrispivonka/aws-ses-contact-form-handler/pulls)
[![License: MIT](https://img.shields.io/github/license/chrispivonka/aws-ses-contact-form-handler)](LICENSE)

[![Python](https://img.shields.io/badge/python-3.15-3776ab?logo=python&logoColor=white)](pyproject.toml)
[![AWS SAM](https://img.shields.io/badge/AWS%20SAM-Lambda%20%2B%20API%20Gateway-ff9900?logo=amazonaws&logoColor=white)](template.yaml)
[![Amazon SES](https://img.shields.io/badge/email-Amazon%20SES-dd344c?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ses/)
[![Ruff](https://img.shields.io/badge/lint-ruff%20%2B%20mypy-d7ff64?logo=ruff&logoColor=black)](pyproject.toml)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025e8c?logo=dependabot)](.github/dependabot.yml)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-fe5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)

An AWS Lambda function that receives contact form submissions and emails them with Amazon SES. It
backs the contact form on [chrispivonka.com](https://chrispivonka.com).

| Site | What it is | Access |
| --- | --- | --- |
| `POST /contact` (API Gateway, stack `contact-form-handler-chrispivonka-com`) | The form endpoint chrispivonka.com posts to | Public, with CORS |

## Contents

- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [API](#api)
- [Testing](#testing)
- [CI/CD and releases](#cicd-and-releases)
- [Infrastructure](#infrastructure)
- [Contributing](#contributing)
- [License](#license)

## Architecture

```mermaid
flowchart LR
  site([chrispivonka.com form]) --> api[API Gateway<br/>POST /contact]
  api --> fn[Lambda<br/>src/handler.py, Python 3.15]
  fn --> ses[Amazon SES]
  ses --> inbox([RECIPIENT_EMAIL])
```

The handler validates the request (name, email, optional phone, message), then emails it through
SES from and to `RECIPIENT_EMAIL`. Everything is one SAM template.

## Repository layout

```
src/handler.py         The Lambda handler: validation, SES send, responses
tests/                 pytest suite (100% coverage)
template.yaml          SAM: the function and its API
pyproject.toml         Project metadata and tool settings (black, ruff, mypy, pytest)
requirements*.txt      Runtime and development dependencies
Makefile               Common tasks
.devcontainer/         VS Code Dev Container (Python 3.15)
```

## Getting started

### Prerequisites

| Tool | Version | Pinned in |
| --- | --- | --- |
| [Python](https://www.python.org) | 3.15 | `requires-python` in `pyproject.toml`, `Runtime` in `template.yaml` |
| [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html) | 1.x | only for `make build`, `make local` and manual deploys |
| [Docker](https://www.docker.com) | any recent | for `make local` |

### Set up

```sh
git clone git@github.com:chrispivonka/aws-ses-contact-form-handler.git
cd aws-ses-contact-form-handler
make install   # development environment
make setup     # optional: pre-commit hooks
cp .env.example .env
```

The Dev Container (`.devcontainer/`) has everything installed: reopen the folder in it, then run
`make install`.

### Run it locally

```sh
make build
make local
curl -X POST http://localhost:3000/contact \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe", "email": "jane@example.com", "message": "Hello"}'
```

## Scripts

| Command | What it does |
| --- | --- |
| `make install` / `make setup` | Install the development environment / the pre-commit hooks |
| `make test` / `make coverage` | pytest with coverage / a detailed coverage report |
| `make format-check` / `make format` | Check / apply black and ruff formatting |
| `make lint` | pylint, mypy and ruff |
| `make type-check` | mypy (strict) |
| `make security` | bandit |
| `make build` / `make local` | Build with SAM / run the API locally |
| `make deploy` | A guided `sam deploy` (production deploys come from the pipeline) |
| `make clean` / `make clean-all` | Remove build output / and the virtual environment |

## API

```
POST /contact
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "555-123-4567",      (optional)
  "message": "Your message here"
}
```

Success (200):

```json
{ "success": true, "message": "Thank you! Your message has been sent." }
```

Error:

```json
{ "success": false, "message": "Invalid email" }
```

## Testing

- **pytest** with a 100% coverage gate (`fail_under = 100`); SES is mocked in the tests.
- **Quality:** black, ruff, mypy in strict mode, pylint at 10.00/10, and bandit.

## CI/CD and releases

CI and deploys come from the shared
[`chrispivonka/github-actions`](https://github.com/chrispivonka/github-actions) pipeline
(`.github/workflows/pipeline.yml`), which detects the languages in the repo and runs the matching
checks.

| Event | What happens |
| --- | --- |
| Pull request | PR title check, secret and vulnerability scans, workflow lint, ruff format and lint, mypy, pytest, and cfn-lint on the template |
| Merge to `main` | CI, then a release; `feat`, `fix`, `perf`, `refactor`, `revert` or breaking changes also deploy the stack with SAM |
| Manual run | Redeploy a release tag to production (rollback) |

- **There are no preview environments.** Merging to `main` is what goes live.
- PR titles must follow [Conventional Commits](https://www.conventionalcommits.org); the title
  decides whether a merge deploys.
- Dependabot opens weekly updates for pip and GitHub Actions. Updates, majors included, merge
  themselves once the pipeline passes (`merge-when-green.yml`).

## Infrastructure

The pipeline runs `sam build` and `sam deploy` for the `contact-form-handler-chrispivonka-com`
stack in `us-west-2`, passing `RecipientEmailParameter` from the `RECIPIENT_EMAIL` secret in the
GitHub `production` environment. AWS access uses OIDC with a role that trusts only that
environment, so no AWS keys are stored.

`RECIPIENT_EMAIL` is both the sender and the recipient, so it must be a verified SES identity in
`us-west-2`.

## Contributing

Issues and pull requests are welcome. Branch from `main`, keep pull request titles in Conventional
Commit form, and run `make format-check lint type-check test` before pushing.

## License

[MIT](LICENSE)
