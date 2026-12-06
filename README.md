# spec-guard-mcp

> A local Model Context Protocol (MCP) server that exposes Spec-Driven Development (SDD) context and deterministic repository guardrails to MCP clients.

`spec-guard-mcp` runs as a Node.js process over MCP's standard input/output (STDIO) transport. It provides read-only project context, tools for checking staged changes and specification tasks, a feature-spec scaffolder, and a pre-commit audit prompt.

## Contents

- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Connect an MCP client](#connect-an-mcp-client)
- [Capabilities](#capabilities)
- [Workspace selection and expected files](#workspace-selection-and-expected-files)
- [Development commands](#development-commands)
- [Architecture and runtime behavior](#architecture-and-runtime-behavior)
- [Troubleshooting](#troubleshooting)

## Requirements

- **Node.js 20 or newer** and npm.
- **Git** for staged-diff checks and branch-aware feature selection. Some context resources can still return information from a workspace initialized with `.specify` but without Git.
- An MCP-compatible client to use the server's tools, resources, and prompt. The MCP Inspector can be used for local verification.

The server runs locally and does not require a paid API, cloud database, or background service.

## Quick start

From a terminal, clone the repository and run the setup commands from its root:

```bash
git clone <repository-url>
cd Architecture-Guardrail-MCP
npm ci
npm run build
npm test
```

Replace `<repository-url>` with the clone URL for your copy of this repository. `npm ci` installs the locked dependencies, `npm run build` compiles the TypeScript into `dist/`, and `npm test` runs the automated test suite.

The server communicates over STDIO, so starting it directly does not provide an interactive terminal interface. Use an MCP client or the [Inspector](#verify-the-connection-with-mcp-inspector) to connect:

```bash
node dist/index.js
```

Stop a directly launched server with `Ctrl+C` (SIGINT) or by sending SIGTERM. The server handles both signals and attempts a graceful shutdown.

## Connect an MCP client

The server is launched as a local STDIO process. For a VS Code-style `mcp.json`, add a server entry like the following and replace the example absolute path with the path to your checkout:

```json
{
  "servers": {
    "spec-guard-mcp": {
      "type": "stdio",
      "command": "node",
      "args": [
        "/absolute/path/to/Architecture-Guardrail-MCP/dist/index.js"
      ],
      "env": {
        "SPEC_GUARD_WORKSPACE": "${workspaceFolder}"
      }
    }
  }
}
```

Save this entry in the MCP configuration location used by your client, then start or restart the server using that client's MCP controls. Other MCP clients may use a different configuration-file location or JSON shape; keep the same launch command, built entry point, and appropriate workspace value.

`SPEC_GUARD_WORKSPACE` selects the default workspace for resources and the audit prompt. Tools that accept a `workspacePath` argument require that argument to be supplied in the tool call; provide an absolute path to the target workspace.

### Verify the connection with MCP Inspector

Build the project first, then run:

```bash
npm run inspector
```

The script launches the MCP Inspector with `node dist/index.js`. In the Inspector, connect to the server and call `ping_spec_guard`. A successful response includes:

```json
{
  "status": "ok",
  "server": "spec-guard-mcp",
  "version": "0.1.0",
  "timestamp": "<current ISO-8601 timestamp>"
}
```

The timestamp changes on each call.

## Capabilities

### Tools

| Tool | Inputs | What it does |
|---|---|---|
| `ping_spec_guard` | None | Returns a health response with status, server name, version, and timestamp. Use it to confirm that the MCP connection is responsive. |
| `validate_staged_diff` | Required: `workspacePath` (absolute path). Optional: `strictMode` (strict by default). | Checks staged additions for forbidden stdout output, architectural boundary violations, and constitution rules. In strict mode, warnings also fail validation. Requires a valid workspace; meaningful diff checks require Git and staged changes. |
| `verify_spec_tasks` | Required: `workspacePath` (absolute path). Optional: `featureId`. | Reads the selected feature's `tasks.md`, checks task completion and referenced files, and reports the result. Without `featureId`, it tries to match the current Git branch and falls back to the latest feature directory. |
| `init_feature_spec` | Required: `workspacePath`, `featureName`, and `summary`. Optional: `overwrite` (false by default). | Creates a sequential feature directory under `specs/` containing `spec.md` and `tasks.md`. It writes files in the selected workspace and refuses to overwrite existing files unless `overwrite` is true. |

### Resources

| Resource URI | What it provides |
|---|---|
| `spec://project/constitution` | The cleaned project constitution, read from `.specify/memory/constitution.md` or `constitution.md`. Returns a diagnostic if neither file is available. |
| `spec://branch/current` | The selected feature's `spec.md`, `plan.md`, and `tasks.md` from `specs/`. It matches the Git branch where possible and otherwise selects the latest feature directory. |

Both resource families accept an optional `workspacePath` query value. Without an explicit workspace, they use `SPEC_GUARD_WORKSPACE` and then the server process's current working directory.

### Prompt

| Prompt | Inputs | What it does |
|---|---|---|
| `audit-implementation` | Optional: `workspacePath`, `featureId`. | Builds a pre-commit/pre-PR audit request from the constitution, active feature context, staged-diff validation, task verification, and staged unified diff. The staged diff is limited to 15,000 characters. Missing context is reported in the prompt rather than treated as available. |

The prompt asks the host LLM to review constitutional compliance, specification alignment, task completion, and diff quality, then return a `READY TO COMMIT` or `CHANGES REQUIRED` recommendation.

## Workspace selection and expected files

Resources and the audit prompt select a workspace in this order:

1. An explicit `workspacePath` argument or resource query value, when supported.
2. The `SPEC_GUARD_WORKSPACE` environment variable.
3. The server process's current working directory.

Tools that require `workspacePath` do not use that fallback; pass the absolute workspace path in each call. A workspace is considered initialized when it contains a `.git` marker or a `.specify` directory.

Capabilities look for these repository artifacts:

- **Constitution**: `.specify/memory/constitution.md`, with `constitution.md` at the workspace root as an alternative.
- **Feature specifications**: Feature folders under `specs/`. The active-feature resource can include `spec.md`, `plan.md`, and `tasks.md`; task verification requires a feature `tasks.md`.
- **Git changes**: `validate_staged_diff` and the audit prompt inspect staged changes. Stage only the files you intend to check.

Resources and the audit prompt can return diagnostics or partial context when artifacts are unavailable. Task verification reports an error when the specifications directory, selected feature directory, or required `tasks.md` is missing. Git-dependent checks cannot evaluate staged changes when the target workspace is not a Git repository. The audit prompt truncates staged diff context at 15,000 characters.

## Development commands

Run these commands from the repository root:

| Command | Purpose |
|---|---|
| `npm ci` | Install the exact dependency versions recorded in `package-lock.json`. |
| `npm run build` | Compile TypeScript into `dist/` and mark the CLI entry point executable. |
| `npm test` | Run the complete Vitest test suite once. |
| `npm run test:watch` | Run Vitest in watch mode while developing. |
| `npm run dev` | Run the TypeScript compiler in watch mode. |
| `npm run inspector` | Launch MCP Inspector with the built server; build first. |
| `npm run prepublishOnly` | Run the build and test commands used for the package's pre-publish check. |

The package exposes the `spec-guard-mcp` executable and includes `dist/` and `README.md` in its package file list. Local setup above uses the repository checkout and does not depend on a published package.

## Architecture and runtime behavior

```text
src/
├── index.ts       # CLI entry point, STDIO transport, signal handling
├── server.ts      # MCP server and capability registration
├── config/        # Server defaults and limits
├── resources/     # Constitution and active-feature resources
├── tools/         # Health, staged-diff, task-verification, and scaffolding tools
├── prompts/       # Pre-commit audit prompt
├── types/         # Shared TypeScript types
└── utils/         # Workspace, Git, Markdown, validation, and logging helpers
tests/
├── unit/          # Unit and integration coverage
└── fixtures/      # Mock workspaces and specification artifacts
specs/             # Feature specifications and implementation artifacts
dist/              # Generated by npm run build
```

Key runtime guarantees:

- **STDIO purity**: stdout is reserved for MCP JSON-RPC protocol frames. Runtime notices and errors go to stderr; do not add ordinary stdout logging.
- **Local execution**: The server reads the selected workspace locally and communicates with its MCP host over STDIO.
- **Graceful shutdown**: SIGINT and SIGTERM trigger server cleanup, with a two-second shutdown timeout.
- **Context limits**: Resource content is bounded, and staged-diff context in the audit prompt is limited to 15,000 characters.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `node` or `npm` is unavailable, or the runtime version is rejected | Node.js is missing or older than the supported version. | Check `node --version`; install Node.js 20 or newer, then reopen the terminal and retry. |
| `dist/index.js` cannot be found | The project has not been built, or the client is pointing to a different checkout. | From the repository root run `npm ci` and `npm run build`; correct the absolute path in the MCP client configuration. |
| The MCP client fails to start or connect | The command, entry-point path, or client-specific config shape is incorrect. | Confirm `command` is `node`, `args` points to the built `dist/index.js`, and the configuration matches your client's format. Check client diagnostics and verify with `npm run inspector`. |
| Resources show the wrong project | The process working directory or workspace setting points elsewhere. | Set `SPEC_GUARD_WORKSPACE` to the intended workspace. For tools, pass the intended absolute `workspacePath` on each call. |
| Constitution context is unavailable | The workspace does not contain a recognized constitution file. | Add `.specify/memory/constitution.md` or `constitution.md` at the workspace root. |
| Feature context or task verification is unavailable | `specs/` or the selected feature's required files are missing. | Create a feature directory under `specs/` with the applicable `spec.md`, `plan.md`, and `tasks.md`; task verification specifically requires `tasks.md`. |
| Staged-diff validation or audit has no Git diff | The workspace is not a Git repository or no changes are staged. | Use a Git workspace and stage only the intended changes with `git add <path>`. The health check and read-only resources do not require staged changes. |
| The audit omits part of a large staged diff | The audit prompt caps staged diff context at 15,000 characters. | Review a smaller set of staged changes at a time; the prompt indicates when context is unavailable or limited. |

If a command still fails, capture the exact command, client diagnostic, and stderr output. Do not copy secrets or private workspace content into public issue reports.
