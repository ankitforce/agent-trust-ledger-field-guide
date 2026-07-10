# Operating Model

An agent trust ledger is a structured record of important agent work.

Use it when an agent changes code, edits content, updates configuration, touches customer-impacting workflows, or produces a decision artifact that others will rely on.

## Ledger Flow

1. Capture the task and intent.
2. Record the agent plan before execution when possible.
3. Record touched files, systems, tools, APIs, or data boundaries.
4. Summarize the resulting change.
5. Attach evidence: tests, screenshots, logs, source links, review notes, or manual checks.
6. State uncertainty and skipped checks.
7. Name required approval.
8. End with the smallest safe next action.

## Evidence Quality

Good evidence is reproducible, specific, and reviewable. Weak evidence is vague, unverifiable, or detached from the actual changed surface.

Prefer:

- exact commands run
- exact files or systems touched
- source URLs for factual claims
- before/after screenshots for UI changes
- test names and outcomes
- explicit skipped checks

Avoid:

- "looks good"
- "tested locally" without command details
- invented owner names
- hidden assumptions
- private credentials or local-only paths
