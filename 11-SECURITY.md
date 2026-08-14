# Agent OS — Security Requirements

## Authentication
All users authenticated.

## Authorization
Use role-based access initially.

Suggested roles:
- owner,
- operator,
- reviewer,
- viewer.

## Secret Management
Secrets:
- never stored in agent prompts,
- never exposed to frontend,
- stored in encrypted secret manager,
- referenced by connection ID.

## Tool Permissions

Each agent declares allowed tools.

Each tool declares:
- action category,
- risk,
- required scope,
- approval behavior.

## Audit

Record:
- who ran agent,
- agent version,
- approvals,
- external writes,
- configuration changes,
- permission changes.

## Dangerous Operations

Require extra approval for:
- deletion,
- production deployment,
- sending bulk messages,
- purchases,
- irreversible database writes,
- permission expansion.

## Prompt Injection

For agents consuming untrusted content:
- separate data from instructions,
- mark external content untrusted,
- restrict available tools,
- do not allow retrieved content to change permissions,
- validate tool arguments.
