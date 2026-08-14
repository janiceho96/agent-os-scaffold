# Agent OS — API Specification

Base: `/api/v1`

## Agents

### GET `/agents`
List agents.

### POST `/agents`
Create draft agent.

### GET `/agents/{agentId}`
Get agent.

### GET `/agents/{agentId}/versions`
List versions.

### POST `/agents/{agentId}/versions`
Create new agent version.

### POST `/agents/{agentId}/versions/{versionId}/publish`
Publish immutable version.

## Runs

### POST `/runs`
Create run.

Request:
```json
{
  "agentId": "agent_123",
  "agentVersionId": "ver_4",
  "input": {},
  "context": {}
}
```

### GET `/runs`
List runs.

### GET `/runs/{runId}`
Get run summary.

### GET `/runs/{runId}/events`
Return historical events.

### GET `/runs/{runId}/stream`
SSE stream.

### POST `/runs/{runId}/pause`
Pause.

### POST `/runs/{runId}/resume`
Resume.

### POST `/runs/{runId}/cancel`
Cancel.

### POST `/runs/{runId}/retry`
Retry failed node or checkpoint.

## Approvals

### GET `/approvals`
List pending approvals.

### POST `/approvals/{approvalId}/approve`

### POST `/approvals/{approvalId}/reject`

## Evaluations

### GET `/runs/{runId}/evaluations`

### POST `/runs/{runId}/evaluations`
Trigger evaluation.

## Artifacts

### GET `/runs/{runId}/artifacts`

### GET `/artifacts/{artifactId}`

## Error Shape

```json
{
  "error": {
    "code": "RUN_NOT_FOUND",
    "message": "Run does not exist",
    "details": {}
  }
}
```
