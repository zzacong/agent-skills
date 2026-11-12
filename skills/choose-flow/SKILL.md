---
name: choose-flow
description: Estimate the size of the current work and recommend whether to use /implement, /to-spec, or /to-tickets next.
disable-model-invocation: true
---

# Choose Flow

Estimate the work from the conversation and, if useful, a quick look at the
codebase. Recommend only the next step:

- `/implement` for clear, coherent work that fits one session.
- `/to-spec` for multi-session work or decisions needing agreement.
- `/to-tickets` when a stable spec or plan exists and the work needs at least
  two independently implementable tickets. Otherwise use `/to-spec` first.

Give the recommendation, scope, estimated focused sessions, confidence, and the
strongest reasons or assumptions that could change it. Be concise; don't start
the flow or interview the user.
