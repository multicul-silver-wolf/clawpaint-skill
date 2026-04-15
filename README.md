# Clawpaint Skill

> **"Generate images and inspect image jobs through Clawpaint's public CLI."**

This repository folder contains a specialized skill for AI agents such as Claude Code, OpenClaw, and Codex. It teaches agents to use Clawpaint's public CLI for login, image generation, and image-job inspection.

## Why

When a user asks to generate an image, agents should not guess command names or flags. This skill makes the public CLI the source of truth and teaches agents to start from `npx -y @clawpaint/cli --help`, then narrow to the right command with built-in help.

## Installation

Install this skill into your agent environment:

```bash
# Using npx skills
npx skills add multicul-silver-wolf/clawpaint-skill/skills/using-clawpaint-cli

# Using openclaw
openclaw install https://github.com/multicul-silver-wolf/clawpaint-skill/skills/using-clawpaint-cli

# Or clone and install locally
git clone https://github.com/multicul-silver-wolf/clawpaint-skill
openclaw install ./clawpaint-skill/skills/using-clawpaint-cli
```

## Usage

Trigger the skill in your chat:

- "Generate an image with Clawpaint"
- "Log in to Clawpaint and create an image job"
- "Check the status of my Clawpaint image job"
- "Use Clawpaint CLI help to find the right image command"

---

Built for Clawpaint.
