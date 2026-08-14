# Agent OS — Evaluation Specification

## Goal

Every agent should be measurable.

## Evaluation Types

### 1. Deterministic
- JSON schema valid
- required fields present
- source count
- tests pass
- no forbidden tool call

### 2. Model-Based
- relevance
- completeness
- reasoning quality
- factual consistency
- writing quality

### 3. Human
- accepted/rejected
- edited heavily/lightly
- useful/not useful

### 4. Operational
- latency
- cost
- retries
- failure rate
- tool errors

## Agent Scorecard

Example:

```text
Accuracy       92
Completeness   87
Source Quality 95
Format         100
Cost Efficiency 82

Overall        91
```

## Regression Testing

Maintain a golden dataset per important agent.

Before publishing a new version:
1. run golden dataset,
2. compare against current production version,
3. block release if critical metrics regress.

## Minimum Publish Gate

Suggested:
- no critical safety regression,
- no deterministic failures,
- overall score >= 85,
- task success >= baseline,
- cost increase explained if >20%.
