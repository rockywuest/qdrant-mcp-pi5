# AGENTS.md

Instructions for AI coding agents and contributors. Details: `README.md`.

## Purpose

Persistent semantic memory for AI agents on a Raspberry Pi 5: local Qdrant vector storage exposed via
MCP (mcporter), plus an OpenClaw plugin that injects memories automatically.

## Layout

- `openclaw-plugin/` — OpenClaw hard-enforcement plugin (TypeScript sources + compiled `.js`)
- `drift-memory-plugin/` — legacy plugin (drift-memory deprecated Feb 2026)
- `mcporter.json` — MCP client configuration example
- `seed-memory.sh` — seeds example memories
- `k8s/` — deployment manifest

## Setup

```bash
pip3 install mcp-server-qdrant
npm install -g mcporter
```

## Checks

CI (`.github/workflows/ci.yml`) validates JSON files, syntax and imports of the JavaScript files and the
shell script. Run the same locally:

```bash
node --check openclaw-plugin/src/index.js
node -e "require('./openclaw-plugin/src/index.js')"
node -e "require('./drift-memory-plugin/index.js')"
bash -n seed-memory.sh
```

If you change a `.ts` file, keep the committed compiled `.js` in sync.

## Pull requests

- Work on a feature branch, open a pull request against `main`, CI must be green.

## Never

- Commit secrets, API keys (e.g. Gemini), private data from memory stores or personal paths.
