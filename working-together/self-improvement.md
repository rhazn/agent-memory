# Personal setup reviews

## Review preferences

- Philip triggers reviews manually. Review his personal setup across projects,
  not project-local configuration. Surface any conflict with project rules.
- Start with a Build mode reminder and explain the rhythm. Preview the topics
  for each stage, discuss one at a time, and apply agreed changes before
  introducing the next topic. Recap the closed topics at each transition.
- Invite freeform feedback at the start, but skip it if Philip wants to work
  from an existing agenda. Agree the period and sample. Inspect session
  conversations across all nine areas. Prefer targeted checks when the saved
  agenda already gives enough material.
- Give the current step, what remains, and the next step in every reply. Advance
  only when Philip explicitly closes the current step or asks to move on.
  Agreement on a topic is not approval to close the step, including the open floor.
- Discuss the high-level picture that shared memory gives of Philip and how
  to work with him. Ask for corrections before changing that picture.
- Review the meeting itself. End by explicitly saying the review is complete
  and no steps remain. Summarize decisions, changes, sync, and commit/push status.

## Latest audit

8 December 2026. Window: 27 November-8 December. Inventoried local Mac OpenCode
sessions and spot-checked saved notes and corroborating work. No Pi sessions
fell in the window. Agent Box was not sampled.

- Clarified when discussion becomes implementation, who performs Git
  mutations, when phased changes pause, and how approval differs for routine
  external reads, external writes, and production access. Kept delegated Git
  authorization for shared memory.
- Reworked shared rules around title, motivation, and action. Kept explicit
  naming subrules and examples. Added glossary and dependency-evaluation
  guidance. Tests use Arrange, Act, Assert as code groups without labels.
  Documentation describes the final solution and relevant decisions. Vale
  guidance prefers vocabulary entries over broad spelling exemptions.
- Removed Ponytail and Impeccable. Renamed the shared persona to Leandra and
  closed the personality follow-up. Left the existing code organization rules
  general rather than adding a rule specific to ports. Moved the vocabulary
  convention from shared coding memory into the relevant project's `AGENTS.md`.
- Updated the review skill to open with a Build mode reminder and explain the
  rhythm, preview stage topics, apply each agreed change before moving on, and
  recap stage transitions. This responds to topic jumps and repeated approval
  pauses in the meeting.
- Verified the Mac sync, config tests, and Markdown links. The config
  repository has no configured prose lint. Conjugation Invocation lint, tests,
  and build passed. Config and project documentation changes are uncommitted.

## Check at the next review

- **`/code-review`:** Did Philip remember and use the command when he wanted
  a full review? Did ordinary review requests stay focused?
  2026-11-27T14:55:57+01:00, OpenCode, `ses_de2d4a211ffeoi2HYC2bZAyn67`.

## Pending agenda

- 2026-12-30 16:06:21 +0100, OpenCode, `ses_d38912e6affeGcgES8Bf3kGLTa`:
  Why do agents read Unslop so often? Philip saw repeated reads during a
  MacBook Nix cleanup where no writing guidance was needed.

- **Python file structure:** Blog Tok again grouped multiple classes in
  `api/models.py` and `api/worker.py`. Philip expects a `models/` package with
  one file per model class. Should linting enforce this structure given the
  repeated failures of written guidance alone?
  2026-12-18T10:07:44+01:00, OpenCode, `ses_d779fd4b4ffekBos3CA1MCQK5G`.
- **Task selection:** Asked what was next for Blog Tok v1, the agent loaded
  project-management but relied on repository guides and missed a pending
  review blocking the next card. How can agents consistently check t'inquiete
  pas first for process, tasks and priorities?
  2026-12-20T12:46:53+01:00, OpenCode, `ses_d6cba6fd8ffeuOfGfLJjG0NAZS`.
