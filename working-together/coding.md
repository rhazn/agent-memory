# Working on Code

- When a pinned dependency lacks required functionality, discuss an upgrade
  before building a custom workaround.
- Agree before expanding implementation beyond the requested scope.
- For learning, Philip likes to explore how an approach works and what the data
  means before implementing it.
- For repeatable data transformations, he prefers using AI to write a small,
  reviewable script that he can rerun and verify.
- He values clear, early failures. For example, fail startup when a required
  environment variable is missing so deployment can stop or roll back.

Keep project-specific constraints in their project context. Do not generalize a
single task's restrictions on tests, runtime, or operations into global rules.
