# Personal setup reviews

## Review preferences

- Philip triggers reviews manually. Review his personal setup across projects,
  not project-local configuration. Surface any conflict with project rules.
- Invite freeform feedback at the start, but skip it if Philip wants to work
  from an existing agenda. Agree the period and sample. Inspect session
  conversations and discuss findings in small batches across all nine areas.
- Give the current step, what remains, and the next step in every reply. Advance
  only when Philip explicitly closes the current step or asks to move on.
  Agreement on a topic is not approval to close the step, including the open floor.
- Discuss the high-level picture that shared memory gives of Philip and how
  to work with him. Ask for corrections before changing that picture.
- Review the meeting itself. End by explicitly saying the review is complete
  and no steps remain. Summarize decisions, changes, sync, and commit/push status.

## Latest audit

27 November 2026. Window: 21-27 November, plus linked 20 November notes.
Sampled local Mac OpenCode conversations around saved notes and corroborating
work. Pi and Agent Box sessions were out of scope.

- Kept the budget agent on explicit request after a successful handoff. Kept
  `/improvement` after checking saved notes against OpenCode turns. Neither
  needs a standing follow-up.
- Required coding guidance before coding; added rules and standalone examples
  for named files, functions, constants, records, and data variants. Clarified
  test levels, public contracts, and independent controllable clocks.
- Added first-draft personal blog voice guidance and examples to the shared
  writing directory. Added automated verification defaults. Vale preserves
  upstream severity, fails the check on warnings or errors, and disables E-Prime.
- Required reporting of all remaining check failures and direct requests for
  help with user-resolvable blockers. Removed the superseded Ruff memory rule.
- Made full multi-agent review explicit via `/code-review`. Named the shared
  agent L (she/her). Shortened skill and knowledge-base prose.
- Retrospective: working through saved notes one by one helped. Updated the
  review skill to prioritize improving first attempts through reusable
  guidance. Read the relevant revisions and Philip's corrections before
  generalizing from an artifact.
- Synced and checked installed Mac config. Config tests and isolated Vale
  examples passed; this repository has no configured prose lint. Local
  configuration changes were not committed or pushed.

## Check at the next review

- **`/code-review`:** Did Philip remember and use the command when he wanted
  a full review? Did ordinary review requests stay focused?
  2026-11-27T14:55:57+01:00, OpenCode, `ses_de2d4a211ffeoi2HYC2bZAyn67`.
- **Ponytail and Impeccable:** Ponytail loaded in the coding sample, but its
  added value was unclear. Look for one decision it improved beyond Programming
  Best Practices. Reconsider requiring it if none appears. Keep Impeccable
  opt-in; assess it after a real design session.
- **Shorter guidance:** Sample a coding or writing task. Did the agent find and
  follow the guidance? Repair a missing instruction or link if needed.
- **L's name and personality:** Look for sessions where Philip used the name
  or treated L as a personality, and ask whether it changed the interaction.
  Discuss a swarm of small, helpful creatures as an alternative.
  2026-11-27T16:00:30+01:00, OpenCode, `ses_de2d4a211ffeoi2HYC2bZAyn67`.

## Pending agenda

- **Answer the explicit question first.** Philip asked whether the time field
  used a native HTML input and commented on its behavior. The agent changed
  the input without answering. Philip wanted a direct answer before treating
  the comment as an implementation request.
  2026-11-27T20:04:29+01:00, OpenCode, `ses_de224be20ffeoCfkZw722suYkf`.
- **Require explicit approval for Git actions.** The agent read "one commit" as
  permission to commit the port and later removed that commit at Philip's request.
  Philip meant to prepare one coherent change for him to review and commit.
  Committing is a separate step after review, even when Philip explicitly asks
  the agent to do it. Pushing and other Git actions also need explicit approval.
  2026-12-01T10:08:19+01:00, OpenCode, `ses_dcf3a31aeffeuoqybXDUGZGavR`.
- **Review why the TypeScript port ignored code organization guidance.** The
  port introduced `workflows.test.ts`, grouped distinct operations in
  `incident-activities.ts`, and folded named lifecycle steps into one loop.
  The existing Python implementation and shared examples already showed how
  to split and name files and functions by responsibility. Find out why
  that guidance did not shape the first pass.
  2026-12-01T10:15:53+01:00, OpenCode, `ses_dcf3a31aeffeuoqybXDUGZGavR`.
- **Pause after the first phase of a multi-commit plan.** The agent proposed
  separate phases for incident detail pages and notification links, then did
  both after "go". Philip meant to approve implementation of the first phase
  only and wanted to review it before the agent continued.
  2026-12-01T10:38:54+01:00, OpenCode, `ses_dcf14a5eeffeg7G3FDJOQ02fIW`.
- **Documentation describes facts rather than giving instructions.** A README
  stated license obligations as orders to future readers. Philip wanted the
  documentation to state the applicable terms and attribution as facts.
  2026-12-01T14:54:12+01:00, OpenCode, `ses_dce3e6548ffeN0f4URQLXhadhy`.
- **Documentation describes the final state.** Philip wanted the text to explain
  what exists and how it works now, without recounting the work or the steps
  that produced it.
  2026-12-01T14:54:12+01:00, OpenCode, `ses_dce3e6548ffeN0f4URQLXhadhy`.
- **Ask before adding valid terms to the prose-lint vocabulary.** A README
  disabled Vale spelling for a section because Vale flagged one proper name.
  Philip wants the agent to ask to add legitimate terms to the vocabulary and
  avoid broad exemptions, especially file-wide rules. Discuss whether this
  belongs in prose-linting guidance, writing guidance, or both.
  2026-12-01T15:04:27+01:00, OpenCode, `ses_dce3e6548ffeN0f4URQLXhadhy`.
- **Distinguish project guidance from personal memory.** The agent saved a
  Conjugation Invocation vocabulary convention in shared coding memory.
  Philip meant it for that project only. Prefer the project's `AGENTS.md` or
  equivalent; if personal memory is appropriate, use a linked, explicitly
  project-specific entry.
  2026-12-03T09:19:56Z, OpenCode, `ses_dc4d2134effeUkfY6Q8JtDDlCV`.
- **Require explicit approval before interacting with external services.**
  During a deployment walkthrough, the agent accessed GitHub and the production
  host, then interpreted "you do the rest" after local edits as approval to push
  a branch and open a PR. Philip wants external services such as GitHub and
  production hosts off-limits by default, including read-only access, unless he
  explicitly approves the interaction.
  2026-12-03T14:26:08Z, OpenCode, `ses_dc3c387c1ffeTjIjBIxN1Ll3FU`.
- **Repository glossary.** Discuss adapting Matt Pollock's glossary skill
  into a default practice for setting up new repositories and working in
  existing ones. A `Glossary.md` should make new or changed concepts easy to
  spot in a Git diff.
  2026-12-03T17:13:12+01:00, OpenCode, `ses_dc3528910ffeRObar8mzr1wx1F`.
- **Choosing and reporting dependencies.** Discuss how the coding standards
  should guide finding and evaluating dependencies. Check recent activity,
  active maintainer count, commercial backing, and whether the license is
  acceptable for the intended use. When adding a dependency, name it and
  explain why it was chosen, citing the stats or other evidence behind the
  judgment about its long-term maintenance and suitability.
  2026-12-03T17:13:12+01:00, OpenCode, `ses_dc3528910ffeRObar8mzr1wx1F`.
- **Arrange, Act, Assert.** Discuss using these three labels in every test
  function, in that order. Separate setup, the action under test, and the
  assertions with blank lines so each part is easy to scan.
  2026-12-03T17:13:12+01:00, OpenCode, `ses_dc3528910ffeRObar8mzr1wx1F`.
