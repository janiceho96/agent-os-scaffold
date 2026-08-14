# Agent OS — UX Flows

## Flow 1: Find an Agent

Home → Agents → Search/filter → Agent card → Agent profile

User should understand:
- purpose,
- best use cases,
- expected input,
- expected output,
- health,
- quality.

## Flow 2: Run an Agent

Agent profile
→ Run
→ Input form
→ Attach context
→ Review configuration
→ Run
→ Live execution page
→ Output

## Flow 3: Approve an Action

Run
→ approval.requested
→ approval inbox
→ inspect proposed action
→ approve / reject / modify
→ runtime resumes

## Flow 4: Recover Failure

Run failed
→ inspect failed node
→ error summary
→ retry node / change input / resume from checkpoint / cancel

## Flow 5: Inspect Context

Run
→ Context Inspector
→ system instructions
→ user inputs
→ attached files
→ retrieved chunks
→ memory
→ external data
→ provenance

## Flow 6: Compare Versions

Agent
→ Versions
→ choose v3 and v4
→ compare:
- instructions,
- tools,
- model,
- evaluation results,
- cost,
- latency,
- success rate.

## UX Principle

Default view = human-readable.

Technical trace is available through an expandable "Developer" view.
