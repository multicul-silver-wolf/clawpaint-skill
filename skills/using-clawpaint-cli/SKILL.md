---
name: using-clawpaint-cli
description: Use when a user wants to generate images, inspect image jobs, or work with Clawpaint's public CLI, especially when login, prompts, command names, flags, auth state, or image-job workflows are unclear. Start by checking `npx -y @clawpaint/cli --help`.
---

# Using Clawpaint CLI

## Overview

Clawpaint is an agent-first image generator with one CLI entry point. Use the public npm CLI as the default surface, and let the CLI help output define the current commands and flags.

Start with the public entry point:

```bash
npx -y @clawpaint/cli --help
```

## Quick Start

```bash
# Top-level discovery
npx -y @clawpaint/cli --help

# Topic and command discovery
npx -y @clawpaint/cli help image
npx -y @clawpaint/cli help image:create
npx -y @clawpaint/cli help image:retrieve
npx -y @clawpaint/cli help auth:status

# Safe inspection first
npx -y @clawpaint/cli auth status
npx -y @clawpaint/cli image check
```

## Command Map

| Command | Use it for |
| --- | --- |
| `npx -y @clawpaint/cli login` | Log in with device approval. |
| `npx -y @clawpaint/cli logout` | Clear local auth from this machine. |
| `npx -y @clawpaint/cli auth status` | Check local authentication state. |
| `npx -y @clawpaint/cli image check` | Run a real preflight readiness check before image work. |
| `npx -y @clawpaint/cli image create` | Create a job. Requires `--prompt`. Supports repeated `--image`, plus `--dry-run` and `--json`. |
| `npx -y @clawpaint/cli image list` | List recent jobs. Use `--status`, `--limit`, `--cursor`, `--dry-run`, or `--json`. |
| `npx -y @clawpaint/cli image retrieve JOBID` | Inspect one job. Add `--wait`, `--poll-interval`, and `--max-wait` when waiting for completion. |

## Working Rules

1. Prefer `--help` over memory.
2. Prefer `help <topic>` or `help <command>` over reading source code.
3. Treat `npx -y @clawpaint/cli ...` as the canonical entry point.
4. Treat login and image generation as the primary product workflow.
5. Prefer `auth status` and `image check` before debugging auth or API failures.
6. Prefer `--dry-run` before state-changing image requests when available.
7. Prefer `--json` for automation, scripting, or structured inspection.
8. Quote or summarize help output only after checking it in the current environment.

## Common Mistakes

- Assuming a repo-local install or linked binary is required.
- Guessing flags instead of running `npx -y @clawpaint/cli help <command>`.
- Creating image jobs before checking auth or readiness.
- Parsing human-readable output when `--json` is available.
