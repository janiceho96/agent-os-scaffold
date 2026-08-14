# Agent OS — Guardrails

## Five Core Guardrails

### 1. Scope Guardrail
Defines what the agent is allowed to modify or access.

Example:
- allowed repo paths,
- permitted databases,
- permitted document collections.

### 2. Action / Permission Guardrail
Controls sensitive tools and external actions.

Risk tiers:
- read-only,
- reversible write,
- irreversible write,
- financial/external communication,
- destructive action.

### 3. Verification Guardrail
Agent cannot mark work complete without required checks.

Examples:
- schema validation,
- unit tests,
- citations,
- evaluator score,
- output contract.

### 4. Resource / Loop Guardrail
Prevents runaway execution.

Required limits:
- max iterations,
- max retries,
- max tokens,
- max cost,
- max runtime,
- max tool calls.

### 5. Human Escalation Guardrail
Requires human approval when:
- destructive action,
- high monetary cost,
- low confidence,
- policy conflict,
- permissions expansion,
- external send,
- evaluator below threshold.

## Policy Gateway

```text
Agent requests tool
↓
Identity
↓
Permission
↓
Risk classification
↓
Approval requirement
↓
Budget check
↓
Audit record
↓
Tool executor
```

## Default Rule

Read actions may run automatically if permitted.

External writes should require explicit policy and, for high-risk actions, human approval.
