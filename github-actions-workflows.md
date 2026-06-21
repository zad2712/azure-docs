# GitHub Actions — Features & Workflows

A reference guide to **GitHub Actions**, GitHub's built-in CI/CD and automation platform — its core concepts, workflow syntax, and how the pieces fit together.

## 1. What Is GitHub Actions?

**GitHub Actions** automates software workflows directly in your repository. It runs automated jobs (build, test, deploy, and more) in response to events like pushes, pull requests, or schedules.

- **CI/CD built-in** — Build, test, and deploy without external tooling.
- **Event-driven** — Triggered by repository events, schedules, or manual dispatch.
- **Runners** — GitHub-hosted or self-hosted machines that execute your jobs.
- **Reusable** — Share logic via Actions from the **Marketplace** or your own.
- **YAML-defined** — Workflows live as `.yml` files in `.github/workflows/`.

## 2. Core Concepts

| Concept | Description |
|---------|-------------|
| **Workflow** | An automated process defined in a YAML file (`.github/workflows/*.yml`). |
| **Event (trigger)** | What starts a workflow (`push`, `pull_request`, `schedule`, `workflow_dispatch`). |
| **Job** | A set of steps that run on the same runner. Jobs run in parallel by default. |
| **Step** | An individual task — runs a command or an action. |
| **Action** | A reusable unit of code (e.g., `actions/checkout`). |
| **Runner** | The server that executes a job (GitHub-hosted or self-hosted). |
| **Workflow run** | A single execution instance of a workflow. |

## 3. Common Triggers (Events)

| Trigger | Fires When |
|---------|-----------|
| **`push`** | Commits are pushed to a branch/tag. |
| **`pull_request`** | A PR is opened, updated, or merged. |
| **`schedule`** | On a cron schedule (e.g., nightly). |
| **`workflow_dispatch`** | Manually from the UI/API (with optional inputs). |
| **`workflow_call`** | Called by another workflow (reusable workflows). |
| **`release`** | A release is published/created. |
| **`issues` / `issue_comment`** | Issue activity (automation bots). |

## 4. Workflow Structure

```yaml
name: CI

on:                          # Event triggers
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:         # Manual trigger

env:                         # Workflow-level variables
  NODE_VERSION: '20'

jobs:
  build:                     # A job
    runs-on: ubuntu-latest   # Runner
    steps:
      - name: Checkout
        uses: actions/checkout@v4          # An action

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}

      - name: Install & test
        run: |                              # A shell command
          npm ci
          npm test

  deploy:
    needs: build             # Runs only after 'build' succeeds
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'     # Conditional
    environment: production  # Protected environment (approvals/secrets)
    steps:
      - run: echo "Deploying..."
```

## 5. Key Building Blocks

| Element | Purpose | Example |
|---------|---------|---------|
| **`runs-on`** | Selects the runner OS. | `ubuntu-latest`, `windows-latest` |
| **`uses`** | Runs a reusable action. | `uses: actions/checkout@v4` |
| **`run`** | Runs a shell command. | `run: npm test` |
| **`with`** | Passes inputs to an action. | `with: { node-version: 20 }` |
| **`needs`** | Job dependency/ordering. | `needs: build` |
| **`if`** | Conditional execution. | `if: github.ref == 'refs/heads/main'` |
| **`strategy.matrix`** | Run a job across combinations. | OS × language versions |
| **`env`** | Define environment variables. | `env: { ENV: prod }` |
| **`secrets`** | Access encrypted secrets. | `${{ secrets.AZURE_CREDENTIALS }}` |
| **`environment`** | Target a protected environment. | approvals, env-scoped secrets |

## 6. Secrets, Variables & Permissions

- **Secrets** — Encrypted values (`${{ secrets.NAME }}`) for tokens, credentials; set at repo/org/environment level.
- **Variables** — Non-sensitive config (`${{ vars.NAME }}`).
- **`GITHUB_TOKEN`** — Auto-generated token scoped to the run for repo operations.
- **`permissions`** — Restrict the token's scope (least privilege).
- **OIDC** — Federated, **secretless** auth to clouds (e.g., Azure) via short-lived tokens.

## 7. Matrix Strategy

Run a job across multiple configurations in parallel:

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ ubuntu-latest, windows-latest ]
        node: [ 18, 20, 22 ]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node }}
      - run: npm test
```

## 8. Workflow Anatomy — Diagram

```mermaid
flowchart TB
    Event["Event Trigger<br/>(push / PR / schedule / dispatch)"] --> WF["Workflow<br/>(.github/workflows/ci.yml)"]

    WF --> J1["Job: build<br/>runs-on: ubuntu-latest"]
    WF --> J2["Job: test<br/>(matrix)"]

    J1 --> S1["Step: checkout<br/>uses: actions/checkout"]
    J1 --> S2["Step: build<br/>run: npm run build"]

    J2 --> S3["Step: setup-node"]
    J2 --> S4["Step: test<br/>run: npm test"]

    J1 -. "needs" .-> J3["Job: deploy<br/>if: main branch"]
    J2 -. "needs" .-> J3

    classDef evt fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef wf fill:#24292e,stroke:#000,color:#fff;
    classDef job fill:#0078d4,stroke:#004578,color:#fff;
    classDef step fill:#107c10,stroke:#0b5a0b,color:#fff;
    class Event evt;
    class WF wf;
    class J1,J2,J3 job;
    class S1,S2,S3,S4 step;
```

## 9. CI/CD Pipeline Flow — Diagram

```mermaid
flowchart LR
    Dev["Developer<br/>git push"] --> Trigger["GitHub Actions<br/>(push / PR trigger)"]

    Trigger --> Build["Build"]
    Build --> Test["Test + Lint"]
    Test --> Scan["Security Scan"]
    Scan --> Gate{"Branch = main<br/>& checks pass?"}

    Gate -- "No" --> Stop["Stop / Report status"]
    Gate -- "Yes" --> Approve["Environment Approval<br/>(production)"]
    Approve --> Deploy["Deploy<br/>(e.g., Azure via OIDC)"]
    Deploy --> Notify["Notify / Status"]

    classDef ci fill:#0078d4,stroke:#004578,color:#fff;
    classDef gate fill:#7c4dff,stroke:#4a148c,color:#fff;
    classDef cd fill:#107c10,stroke:#0b5a0b,color:#fff;
    class Build,Test,Scan ci;
    class Gate,Approve gate;
    class Deploy,Notify cd;
```

## 10. Deploying to Azure (OIDC, secretless)

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write        # Required for OIDC
      contents: read
    steps:
      - uses: actions/checkout@v4
      - name: Azure Login (OIDC)
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - name: Deploy
        run: az webapp up --name myapp
```

## 11. Key Exam Takeaways

- A **workflow** (YAML in `.github/workflows/`) contains **jobs**, which contain **steps**; steps run **actions** (`uses`) or **commands** (`run`).
- **Jobs run in parallel** by default; use **`needs`** to order them and **`if`** for conditions.
- **Triggers** include `push`, `pull_request`, `schedule`, `workflow_dispatch`, and `workflow_call` (reusable workflows).
- **Runners** are GitHub-hosted or self-hosted; pick the OS with **`runs-on`**.
- Use **`strategy.matrix`** to test across OS/version combinations in parallel.
- Store credentials as **secrets**; prefer **OIDC** for **secretless** cloud auth; apply least-privilege **`permissions`**.
- Use **environments** for approvals and environment-scoped secrets before production deploys.
