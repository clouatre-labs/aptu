<p align="center">
  <a href="https://crates.io/crates/aptu-cli"><img alt="crates.io" src="https://img.shields.io/crates/v/aptu-cli.svg?style=for-the-badge&logo=rust" height="28"></a>
  <a href="https://docs.rs/aptu-core"><img alt="docs.rs" src="https://img.shields.io/badge/docs.rs-aptu--core-66c2a5?style=for-the-badge&labelColor=555555&logo=docs.rs" height="28"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-Apache--2.0-blue.svg?style=for-the-badge" height="28"></a>
  <a href="https://api.reuse.software/info/github.com/clouatre-labs/aptu"><img alt="REUSE" src="https://img.shields.io/reuse/compliance/github.com/clouatre-labs/aptu?style=for-the-badge" height="28"></a>
  <a href="https://slsa.dev"><img alt="SLSA Level 3" src="https://img.shields.io/badge/SLSA-Level%203-green.svg?style=for-the-badge" height="28"></a>
  <a href="https://www.bestpractices.dev/projects/11662"><img alt="OpenSSF Best Practices" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwww.bestpractices.dev%2Fprojects%2F11662.json&query=%24.badge_level&label=OpenSSF%20Best%20Practices&style=for-the-badge" height="28"></a>
</p>

<h1 align="center">Aptu</h1>

> [!CAUTION]
> **Archived (December 2026, final release `v0.14.4`)**: This repository is no longer actively maintained and has been retired in favor of [furet.sh](https://github.com/clouatre-labs/furet.sh), a simplified, local-first deterministic code review CLI. The `aptu-dev` GitHub App and Cloudflare Worker have been undeployed. Existing crates (`aptu-core`, `aptu-cli`) remain on crates.io for reproducibility, and the Homebrew formula has been deprecated.

aptu is an AI SDLC review harness for coding agents on GitHub (GitHub App, CLI, and GitHub Action): it assembles structured context before every AI call, so review quality does not depend on which surface or agent harness you use.

<p align="center">
  <img alt="Architecture diagram: the CLI, GitHub App webhook, and GitHub Action surfaces feed aptu-core, which fans out to the GitHub API, AI providers, and the system keychain" src="docs/diagrams/architecture.svg" width="720">
</p>

*Figure 1: Entry surfaces converge on aptu-core, which fans out to GitHub, AI providers, and the keychain.*

The diagram convention is documented in [docs/diagrams/README.md](docs/diagrams/README.md): the diagram source (`docs/diagrams/architecture.mmd`) is committed alongside its rendered `.svg`; re-render the SVG in the same change as any source edit. Details live in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## GitHub App

Install the [Aptu GitHub App](https://github.com/apps/aptu-dev) and add the dispatch handler workflows to enable AI-powered issue triage and PR review across your repositories.

Grant the app access to a repository, then commit a `.github/aptu.yml` file to opt in:

```yaml
version: 1
triage:
  enabled: true
review:
  enabled: true
  paths:
    - "src/**"
    - "crates/**"
    - "!**/*.md"
ai:
  provider: openrouter
  model: google/gemma-4-26b-a4b-it
```

All installations must supply an `ai` block with `provider` and `model`. The provider determines which repository secret the dispatch handler resolves (`OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, or `GEMINI_API_KEY`).

Each repository must install the dispatch handler workflows from [aptu-github-app](https://github.com/clouatre-labs/aptu-github-app/blob/main/README.md#installation). The Worker mints an operation-scoped installation token and forwards it to the dispatch handlers; installers do not need `APP_ID` or `APP_PRIVATE_KEY` secrets.

**Mention commands:** Comment `@aptu` on an issue or PR to trigger the app manually. The commenter must be a repository collaborator. Mention commands work regardless of whether automatic dispatch is enabled in `.github/aptu.yml`.

**Automatic security scanning:** With `scan.enabled: true` in `.github/aptu.yml`, the app runs `aptu scan-security` on every PR push event, uploads SARIF results to GitHub Code Scanning, and posts a commit status. Scanning is local pattern matching only and does not require an `ai` block. See [docs/SECURITY_SCANNING.md](https://github.com/clouatre-labs/aptu/blob/main/docs/SECURITY_SCANNING.md#app-managed-scanning).

**Quotas:** The app enforces per-installation (50 events per event type per 24h) and global (500 per 24h) rate limits. When a quota is exceeded, the webhook returns `429 Too Many Requests` with a `Retry-After` header.

See [docs/GITHUB_APP.md](https://github.com/clouatre-labs/aptu/blob/main/docs/GITHUB_APP.md) for the permissions matrix and install walkthrough, or [docs/GITHUB_ACTION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/GITHUB_ACTION.md#aptu-dev-github-app) for the full configuration schema.

## Features

- **All surfaces** (App, CLI, Action): AI triage, PR analysis, multiple providers, prompt customization, permission-aware triage/review writes
- **CLI and Action only**: observability, model-tier routing
- **CLI only**: multiple outputs, Claude OAuth (via `~/.claude/credentials.json` written by the Claude desktop app; no API key required)
- **App only**: config-as-code (`.github/aptu.yml`)

CLI and Action support four providers: Anthropic, Gemini, OpenRouter (default), and Z.AI; the App is limited to Anthropic, Gemini, and OpenRouter (BYOK: the dispatch handler maps `ai.provider` to one of three fixed repository-secret names).

## Architecture Benchmark

Head-to-head comparison of `aptu+mercury-2` ([Mercury 2](https://openrouter.ai/inception/mercury-2), a small diffusion-based LLM by Inception Labs) vs a raw `claude-opus-4.6` call (no schema, no rubric, no AST context) across 6 fixtures (3 triage, 3 PR review).

| Arm | Quality (mean, /5) | Cost/call | Latency p50 |
|-----|----------------|-----------|-------------|
| aptu+mercury-2 | 4.8/5 | $0.0011 | 1,934 ms |
| raw claude-opus-4.6 | 2.2/5 | $0.0193 | 16,032 ms |

This compares a structured-harness call against an unstructured large-model call with no schema, rubric, or AST context; it illustrates the architecture pattern, not model capability.

aptu+mercury-2 is **17x cheaper** and **8x faster** than a raw `claude-opus-4.6` call, while scoring more than twice as high on the structured rubric. See [docs/BENCHMARKS.md](https://github.com/clouatre-labs/aptu/blob/main/docs/BENCHMARKS.md) for full methodology, fixture breakdown, and C1-C5 scores (n=1 per fixture).

## Demo

![Aptu Demo](https://raw.githubusercontent.com/clouatre-labs/aptu/main/assets/demo.gif)

## CLI and Action Installation

Install and configure the CLI and GitHub Action yourself. For a zero-setup, org-wide rollout, use the [GitHub App](#github-app) instead.

The full command reference is generated from the CLI definition in [docs/CLI_REFERENCE.md](docs/CLI_REFERENCE.md).

```bash
# Homebrew (macOS/Linux)
brew install clouatre-labs/tap/aptu

# Cargo-binstall (fast)
cargo binstall aptu-cli

# Cargo
cargo install aptu-cli
```

## Quick Start

```bash
aptu auth login            # Authenticate with GitHub
aptu issue triage block/goose#123    # Triage with AI
aptu issue triage block/goose#123 --dry-run  # Preview
```

## Observability

```bash
export APTU_METRICS_FILE=metrics.jsonl
aptu pr review owner/repo#123   # token usage appended to metrics.jsonl per run
```

See [docs/GITHUB_ACTION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/GITHUB_ACTION.md#observability) for full field reference.

The GitHub Action also has an opt-in `telemetry-rollup` input that folds a run's own review context into anonymized, aggregate-only counters; see [Telemetry Rollup](https://github.com/clouatre-labs/aptu/blob/main/docs/GITHUB_ACTION.md#telemetry-rollup).

## Security Scanning

Aptu includes built-in security pattern detection for PR reviews. Scanning is performed locally, and no code is sent to external services.

```bash
aptu pr review owner/repo#123                       # Review with security scanning
aptu scan-security . --sarif-output findings.sarif  # SARIF for GitHub Code Scanning
```

See [docs/SECURITY_SCANNING.md](https://github.com/clouatre-labs/aptu/blob/main/docs/SECURITY_SCANNING.md) for SARIF upload and GitHub integration.

## Prompt Customization

Aptu's built-in system prompts are compiled into the binary as defaults. You can override them per operation at runtime or append project-specific guidance globally.

See [docs/CONFIGURATION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/CONFIGURATION.md#prompt-customization) for file paths, operation names, and examples.

## GitHub Action

Auto-triage new issues with AI using any supported provider.

```yaml
- name: AI issue triage and PR review
  uses: clouatre-labs/aptu@ce21cb7277564d95108cdca60c2f4340dcd063e9  # v0.11.0
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    openrouter-api-key: ${{ secrets.OPENROUTER_API_KEY }}
```

Options: `apply-labels`, `no-comment`, `skip-labeled`, `dry-run`, `model`, `provider`.

See [docs/GITHUB_ACTION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/GITHUB_ACTION.md) for setup and examples.

## Configuration

See [docs/CONFIGURATION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/CONFIGURATION.md) for AI provider setup.

## Models

The interactive `aptu models list` command has been removed. To choose a model, see your provider's model catalog (Anthropic Console, Google AI Studio, openrouter.ai/models, or the Z.AI model docs at docs.z.ai) and set `provider` and `model` in the `[ai]` section of `~/.config/aptu/config.toml`:

```toml
[ai]
provider = "openrouter"
model = "mistralai/mistral-small-2603"
```

See [docs/CONFIGURATION.md](https://github.com/clouatre-labs/aptu/blob/main/docs/CONFIGURATION.md) for provider setup and task-specific model overrides.

## Security

Aptu ships with SLSA Level 3 build provenance, REUSE/SPDX license compliance, signed commits, and automated dependency scanning.

See [SECURITY.md](https://github.com/clouatre-labs/aptu/blob/main/SECURITY.md) for reporting, verification, and the full supply chain security details.

## Architecture

Aptu assembles structured context (security scanner output) before any AI call. A prompt-injection byte cap and local-only security scanning ensure no raw source code is sent to external services without explicit review. The GitHub App, CLI, and GitHub Action share a common `aptu-core` library; see [docs/ARCHITECTURE.md](https://github.com/clouatre-labs/aptu/blob/main/docs/ARCHITECTURE.md) for the full crate structure, data flow, and key dependencies.

For the governance model behind Aptu's harness design and further reading, see the author's [blog](https://clouatre.ca/blog/), starting with [AI SDLC Governance: Three Layers for Engineering Leaders](https://clouatre.ca/posts/ai-sdlc-governance-stack/).

## Roadmap

See [docs/ROADMAP.md](https://github.com/clouatre-labs/aptu/blob/main/docs/ROADMAP.md) for the project direction.

## Contributing

We welcome contributions! See [CONTRIBUTING.md](https://github.com/clouatre-labs/aptu/blob/main/CONTRIBUTING.md) for guidelines and [docs/REPO-STANDARDS.md](https://github.com/clouatre-labs/aptu/blob/main/docs/REPO-STANDARDS.md) for a full artifact map and rationale covering CI workflows, tooling, and security controls.

## License

Apache-2.0. See [LICENSE](https://github.com/clouatre-labs/aptu/blob/main/LICENSE).
