# Agent OS — Observability

## Three Views

### Human View
Readable execution narrative.

Example:
- Received request
- Built research plan
- Searched 12 sources
- Verified 8 sources
- Drafted report
- Evaluation score 88
- Completed

### Developer Trace
Detailed:
- node inputs,
- node outputs,
- model calls,
- tool calls,
- retries,
- latency,
- errors.

### Operations View
Aggregated:
- active runs,
- failure rate,
- agent health,
- cost,
- latency,
- queue depth.

## Metrics

Per run:
- start/end,
- duration,
- tokens,
- model cost,
- tool cost,
- number of tool calls,
- retries,
- evaluator score.

Per agent:
- success rate,
- average quality,
- average latency,
- average cost,
- recent regression,
- approval rate.

## Logging Rule

Never log:
- plaintext secrets,
- access tokens,
- passwords,
- raw sensitive credentials.

## Trace Correlation

Every log/event should include:
- run_id
- agent_id
- agent_version_id
- node_id where applicable
- trace_id
