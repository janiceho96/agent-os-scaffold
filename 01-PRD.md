# Agent OS — Product Requirements Document

## 1. Product Summary

Agent OS is a centralized UI for managing AI agents throughout their lifecycle.

## 2. Primary User

Builder/operator who owns multiple AI agents and needs a simple way to:
- identify them,
- run them,
- monitor them,
- review outputs,
- intervene when required,
- improve them.

## 3. Jobs To Be Done

### Agent Discovery
"When I open Agent OS, tell me which agents exist and what each one is for."

### Execution
"When I need work done, let me run the right agent with the right context."

### Supervision
"While an agent runs, show me meaningful progress."

### Intervention
"If an agent becomes stuck or risky, let me intervene."

### Improvement
"Help me identify whether an agent is improving or regressing."

## 4. MVP Features

### 4.1 Agent Catalog
Each agent card displays:
- name,
- description,
- category,
- status,
- version,
- tools,
- model,
- average quality,
- average cost,
- success rate,
- last run.

### 4.2 Agent Identity Page
Display:
- purpose,
- use cases,
- accepted inputs,
- outputs,
- workflow,
- tools,
- context sources,
- permissions,
- model,
- evaluator,
- versions.

### 4.3 Run Workspace
Allow:
- manual inputs,
- context/file attachment,
- presets,
- dry run,
- execute.

### 4.4 Live Execution
Show state-based progress:
- queued,
- planning,
- retrieval,
- tool execution,
- generation,
- evaluation,
- revision,
- complete,
- failed,
- waiting for approval.

Avoid fake percentage progress unless real progress is measurable.

### 4.5 Run Controls
- pause,
- resume,
- cancel,
- retry failed node,
- retry from checkpoint,
- approve,
- reject.

### 4.6 Approval Inbox
Centralize:
- external actions,
- destructive actions,
- high-cost requests,
- low-quality outputs,
- permission escalation.

### 4.7 Run History
Store:
- run ID,
- agent version,
- inputs,
- context snapshot,
- events,
- output,
- evaluations,
- token/cost usage,
- errors.

### 4.8 Output Workspace
Support:
- text,
- JSON,
- tables,
- files,
- reports,
- links,
- version comparison.

### 4.9 Evaluation
Basic metrics:
- completion,
- accuracy,
- relevance,
- format compliance,
- tool success,
- latency,
- cost.

### 4.10 Agent Health
States:
- Healthy
- Degraded
- Needs Review
- Broken
- Disabled

## 5. Post-MVP

- visual agent builder,
- scheduled agents,
- agent teams,
- replay,
- A/B prompt testing,
- regression suite,
- shared context packs,
- marketplace/templates,
- billing,
- role-based permissions.

## 6. Success Metrics

MVP success means:
- user can identify an agent in <10 seconds,
- launch a run in <30 seconds,
- understand current run state without raw logs,
- recover a failed run without restarting everything,
- inspect why an agent produced an output,
- compare agent versions.

## 7. Non-Goals for MVP

- full no-code replacement for LangGraph,
- enterprise billing,
- public marketplace,
- autonomous production deployment,
- complex multi-tenant governance.
