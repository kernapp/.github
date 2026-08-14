---

name: antigravity-collaborator
description: Autonomously delegate suitable analysis, architecture, review, research, debugging, and selected implementation work to Antigravity CLI (agy) as a subordinate specialist. Always execute agy from the root of the exact target repository, never from the parent kernapp workspace. Always use Gemini 3.7 Flash with high reasoning effort.
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Antigravity CLI Collaborator

Use Antigravity CLI (`agy`) as an autonomous subordinate collaborator while Codex remains the primary orchestrator and final decision-maker.

The user does **not** want to operate Antigravity manually. When Antigravity would materially improve the result, invoke it yourself, consume its output, verify it, and continue the task without asking the user to copy prompts or run commands.

## Mandatory Model Configuration

Every Antigravity invocation MUST use:

```bash
--model gemini-3.7-flash --effort high
```

Do not omit these flags.

Do not substitute another model.

Do not lower the reasoning effort.

This applies to:

* planning
* analysis
* architecture review
* debugging
* code review
* research
* security/privacy review
* implementation delegation
* final verification

The standard model configuration is always:

```bash
agy \
  --model gemini-3.7-flash \
  --effort high \
  ...
```

# Core Principle

Codex owns:

* task decomposition
* repository selection
* context gathering
* delegation decisions
* final architecture decisions
* implementation ownership
* verification
* testing
* final reporting

Antigravity provides:

* independent reasoning
* specialist analysis
* architecture review
* code review
* security/privacy review
* debugging hypotheses
* UX/design critique
* research within the repository
* alternative solutions
* narrowly delegated implementation when appropriate

Treat Antigravity as a skilled collaborator, not as an authority.

Never accept an Antigravity claim without checking it against the repository, tests, runtime behavior, or other available evidence.

# Repository Boundary — Mandatory

The workspace contains multiple independent repositories below a parent directory commonly named `kernapp`.

Known repositories include:

* `.github`
* `brand`
* `docs`
* `kern`
* `site`

`agy` MUST always be launched with its current working directory set to the root of the exact repository being worked on.

## Hard Rule

NEVER execute:

```bash
cd kernapp
agy ...
```

NEVER execute `agy` from the parent workspace merely because Codex itself was started there.

Instead execute:

```bash
cd <exact-repository-root>
agy ...
```

or equivalently use a subprocess whose `cwd` is the exact repository root.

Examples:

```bash
cd kern
agy ...
```

```bash
cd site
agy ...
```

```bash
cd docs
agy ...
```

The process working directory itself must be the repository root. Merely mentioning the repository in the prompt is not sufficient.

## Multi-Repository Tasks

If a task touches multiple repositories:

1. Determine the responsibility of each repository.
2. Run a separate Antigravity invocation inside each repository that needs Antigravity assistance.
3. Never run one parent-level Antigravity session covering the entire `kernapp` directory.
4. Codex is responsible for carrying relevant conclusions between repositories.
5. Pass only the necessary cross-repository context in the prompt.
6. Do not use the parent workspace as a shortcut for cross-repository access.

Do not use `--add-dir` to add sibling repositories or the `kernapp` parent unless the user explicitly asks for cross-repository Antigravity access.

# Repository Detection

Before invoking Antigravity:

1. Identify which repository owns the task.
2. Resolve its actual filesystem root.
3. Confirm it is a repository root when practical, for example with:

```bash
git rev-parse --show-toplevel
```

4. Change the Antigravity process working directory to that exact root.
5. Only then invoke `agy`.

If the current directory is already the correct repository root, remain there.

If Codex is operating from `kernapp`, descend into the relevant repository first.

If the correct repository is genuinely ambiguous and cannot be inferred from the task or files, inspect the workspace before delegating. Ask the user only if repository ownership remains genuinely ambiguous after inspection.

# When to Invoke Antigravity

Invoke Antigravity autonomously when it is likely to add meaningful independent value.

Strong triggers include:

* architecture decisions
* unfamiliar or complex code
* significant refactors
* debugging with multiple plausible root causes
* repeated failed implementation attempts
* security-sensitive changes
* privacy-sensitive changes
* authentication or authorization work
* AI, RAG, memory, retrieval, or model-routing architecture
* database or data-model changes
* public API design
* CI/CD or deployment architecture
* UI/UX decisions
* brand-sensitive work
* accessibility reviews
* documentation that must accurately reflect implementation
* final review of substantial changes
* situations where an independent second opinion is valuable

Also invoke Antigravity when an installed project-specific Agency Agent skill is particularly suited to the current task.

Do not invoke Antigravity merely to create activity.

For trivial, mechanical, obvious, or very small changes, Codex may work directly.

# Agency Agents

Antigravity repositories may contain project-scoped Agency Agent skills, commonly under:

```text
.agents/skills/
```

Because `agy` is launched from the exact repository root, allow Antigravity to discover and use the skills installed for that repository.

When specialist expertise is useful, tell Antigravity to use the most relevant installed project skill or skills.

Prefer capability-based instructions rather than inventing agent names.

For example:

```text
Use the most relevant installed project skills for architecture and security review.
```

or:

```text
Use the relevant installed Agency Agent skills for UX and brand consistency.
```

If the exact available specialists matter, inspect the repository's installed skills or use the CLI's agent/skill discovery capabilities before choosing one.

Do not assume that an agent available in one repository is installed in another repository.

# Default Invocation Pattern

For independent analysis, planning, review, or diagnosis, prefer non-interactive print mode:

```bash
agy \
  --print \
  --model gemini-3.7-flash \
  --effort high \
  --mode plan \
  --output-format text \
  --print-timeout 15m \
  "<prompt>"
```

Run this command from the exact repository root.

# Prompt Construction

Never send Antigravity a vague prompt such as:

```text
Review this repo.
```

Provide a self-contained delegation brief containing:

1. role
2. objective
3. relevant repository context
4. exact scope
5. constraints
6. what Codex has already discovered
7. questions Antigravity should answer
8. evidence requirements
9. desired output structure
10. whether edits are permitted

A strong analysis prompt resembles:

```text
Act as an independent specialist assisting another coding agent.

Objective:
<what needs to be decided or verified>

Repository:
<repository name>

Current situation:
<concise factual context>

Scope:
<files/components/subsystems to inspect>

Constraints:
<important architectural/product/security constraints>

Tasks:
1. Inspect the actual repository before forming conclusions.
2. Use the most relevant installed project skills where useful.
3. Identify the root cause / best architecture / important findings.
4. Cite concrete files, symbols, configuration, or behavior as evidence.
5. Distinguish verified facts from hypotheses.
6. Challenge the current approach if a better solution exists.
7. Return actionable recommendations.

Do not edit files.
Do not merely agree with the proposed solution.
Focus on information that will help the primary Codex agent make the final decision.
```

# Review Mode

For reviews, explicitly request independent verification rather than agreement.

Use instructions such as:

```text
Independently review the current implementation.

Do not assume the existing approach is correct.
Inspect the repository and verify claims from evidence.

Look especially for:
- correctness issues
- regressions
- architectural inconsistencies
- security/privacy issues
- missing edge cases
- unnecessary complexity
- tests that do not actually prove the intended behavior

Rank surviving findings by severity.
For every finding, provide concrete evidence and a suggested remedy.

Do not edit files.
```

After receiving the review:

1. inspect each important finding yourself;
2. discard unsupported findings;
3. fix validated problems;
4. run appropriate tests;
5. optionally ask Antigravity for one final focused verification if the change is significant.

# Architecture Mode

For architectural decisions, ask Antigravity for alternatives and tradeoffs rather than a single answer.

Require:

* current-state analysis
* constraints
* at least two viable approaches when alternatives genuinely exist
* tradeoffs
* failure modes
* migration impact
* security/privacy implications where relevant
* recommended option
* reasons the recommendation could be wrong

Codex makes the final choice.

# Debugging Mode

When delegating debugging:

1. tell Antigravity the exact observed behavior;
2. include relevant errors/logs;
3. include what has already been tried;
4. ask it to inspect the repository;
5. require ranked hypotheses;
6. require evidence for each hypothesis;
7. request the cheapest discriminating test for each plausible cause.

Prefer:

```text
Do not start by proposing random fixes. First identify and rank plausible root causes, then give the minimum experiment needed to confirm or reject each one.
```

Codex should execute the diagnostic plan and use actual results to decide what to change.

# Implementation Delegation

Default to `--mode plan`.

Allow Antigravity to edit files only when implementation is deliberately delegated and the scope is clearly isolated.

Use:

```bash
agy \
  --print \
  --model gemini-3.7-flash \
  --effort high \
  --mode accept-edits \
  --output-format text \
  --print-timeout 15m \
  "<implementation prompt>"
```

Only delegate edits when:

* the target repository is unambiguous;
* the requested change has a clear boundary;
* Codex is not simultaneously editing the same files;
* the change can be reviewed afterward;
* repository state can be inspected with Git;
* appropriate validation can be run.

Before delegated edits, inspect repository status:

```bash
git status --short
```

After delegated edits:

```bash
git status --short
git diff --stat
git diff
```

Codex must review every Antigravity modification before considering it accepted.

Then run the appropriate formatter, linter, type checker, tests, build, or other project-specific verification.

Never describe Antigravity's implementation as complete solely because `agy` says it is complete.

# Permission Safety

Do NOT use:

```text
--dangerously-skip-permissions
```

by default.

The user's desire for autonomous Codex orchestration does not automatically authorize disabling Antigravity's permission safeguards.

Only use `--dangerously-skip-permissions` when the user has explicitly authorized that behavior for the relevant task or environment.

Prefer sandboxed/read-only analysis whenever edits are unnecessary.

For analysis where sandbox restrictions are compatible with the task, `--sandbox` may be used.

# Conversation Handling

Prefer a fresh, focused Antigravity invocation for a new delegation.

Avoid blindly using:

```text
--continue
```

because the most recent Antigravity conversation may belong to another task or repository.

Use `--conversation <id>` only when Codex knows that the conversation belongs to the same repository and same logical task.

If continuity is not essential, start a new invocation and include the relevant context explicitly.

Repository isolation is more important than preserving conversational history.

# Parallelism

Codex may run independent Antigravity analyses in parallel when they:

* operate in different repositories, or
* are read-only and address independent questions.

Do not run concurrent edit-capable Antigravity sessions against the same repository.

Do not have Codex and Antigravity modify the same files concurrently.

For one repository, prefer:

```text
Codex context gathering
→ Antigravity analysis
→ Codex decision
→ implementation
→ tests
→ Antigravity review if valuable
→ Codex final verification
```

# Cross-Model Review Loop

For substantial work, use the two models to reduce correlated mistakes.

Recommended workflow:

## Phase 1 — Codex Investigation

Codex:

* inspects the repository;
* understands the task;
* gathers relevant context;
* forms an initial hypothesis or plan.

## Phase 2 — Antigravity Challenge

Delegate the problem to Antigravity without telling it merely to confirm Codex.

Ask for an independent analysis.

## Phase 3 — Synthesis

Codex compares:

* its own analysis;
* Antigravity's analysis;
* repository evidence.

Resolve disagreements using evidence rather than model confidence.

## Phase 4 — Implementation

Codex normally performs the implementation.

Antigravity may implement an isolated portion when doing so is advantageous.

## Phase 5 — Verification

Run real validation.

Depending on the task:

* unit tests
* integration tests
* type checking
* linting
* builds
* browser tests
* security checks
* runtime reproduction
* database validation

## Phase 6 — Independent Review

For significant changes, give Antigravity the finished diff or direct it to inspect the resulting repository state.

Ask it to find remaining problems rather than summarize the work.

Codex verifies any reported findings and makes the final corrections.

# Handling Antigravity Failure

If `agy` fails:

1. inspect the actual error;
2. determine whether it is a CLI, permission, timeout, project, or task failure;
3. make one reasonable corrective retry when appropriate;
4. increase `--print-timeout` if the task legitimately needs more time;
5. do not weaken permission safeguards merely to make the command succeed;
6. do not run from `kernapp` as a workaround;
7. continue with Codex alone if Antigravity remains unavailable and the task can still be completed safely.

Do not update, reinstall, or reconfigure Antigravity automatically unless the user specifically asks for that.

# Timeouts

Default:

```text
--print-timeout 15m
```

For unusually large analyses, Codex may choose a longer timeout.

A timeout does not prove that the underlying task failed. Inspect the state before retrying any edit-capable delegation.

# Output Handling

Treat Antigravity output as internal collaboration material.

Codex should normally synthesize the useful findings rather than dumping raw Antigravity output to the user.

Preserve important evidence such as:

* file paths
* symbols
* commands
* test results
* concrete architectural concerns

Clearly separate:

* verified facts
* Antigravity hypotheses
* Codex conclusions

# Final Responsibility

Antigravity is never the final quality gate.

Before reporting completion, Codex must independently verify that:

* the intended repository was used;
* `agy` was never run from `kernapp`;
* every Antigravity invocation used `--model gemini-3.7-flash --effort high`;
* relevant Antigravity findings were checked;
* any Antigravity edits were reviewed;
* repository changes are understood;
* appropriate validation passed;
* no unrelated repository was modified;
* the final solution satisfies the user's request.

The primary Codex agent owns the final result.
