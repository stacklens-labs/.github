<p align="center">
  <a href="https://stacklens.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/stacklens-labs/stacklens-cli/main/.github/assets/stacklens-cli-banner-dark.png">
      <img alt="Stacklens: know what companies actually use" src="https://raw.githubusercontent.com/stacklens-labs/stacklens-cli/main/.github/assets/stacklens-cli-banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://stacklens.ai"><b>Website</b></a> ·
  <a href="https://docs.stacklens.ai"><b>Docs</b></a> ·
  <a href="https://docs.stacklens.ai/en/api/cli"><b>CLI</b></a> ·
  <a href="https://app.stacklens.ai"><b>Sign up free</b></a> ·
  <a href="https://www.linkedin.com/company/stacklens-ai"><b>LinkedIn</b></a>
</p>

## Stacklens Labs

Open-source tools for [Stacklens](https://stacklens.ai), the multi-source technographics platform. Stacklens tells you
which companies use which technologies, software and vendors. Every detection is cross-checked across 9 independent
sources and comes with a confidence score and the evidence behind it.

| Hiring and code | Infrastructure | Web and legal pages |
|---|---|---|
| Job postings | DNS records | Subprocessor lists |
| Website code | SaaS instances | Cookie declarations |
| GitHub | Uptime signals | Tag managers |

## Projects

| Project | What it does | |
|---|---|---|
| **[stacklens-cli](https://github.com/stacklens-labs/stacklens-cli)** | Stacklens from your terminal and your AI agent: search, company stacks, exports, and one-command setup of the Stacklens MCP server for Claude Code, Codex, Cursor, VS Code, Windsurf and Gemini CLI | [![npm](https://img.shields.io/npm/v/@stacklens/cli?style=flat-square&color=2353FE)](https://www.npmjs.com/package/@stacklens/cli) |

## Get started

```bash
curl -fsSL https://stacklens.ai/install.sh | sh      # macOS and Linux
irm https://stacklens.ai/install.ps1 | iex           # Windows PowerShell
npx -y @stacklens/cli init                           # with Node.js 18 or newer
```

`stacklens init` signs you in, finds the AI agents on your machine and connects them to Stacklens.

Every release is built by GitHub Actions from the tagged source and published to npm with provenance.
