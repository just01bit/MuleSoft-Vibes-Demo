---
name: code-review
description: Workflow required before delivering any code-review verdict. Call use_skill as your FIRST action — before reading files and forming opinions — whenever the user asks to review, critique, assess, audit, evaluate, or give feedback on code, a diff, a pull/merge request, a commit, a script, a config file, an API contract, or a Mule flow. Covers full-file reviews, PR/diff reviews, targeted single-component reviews ("look at this function", "is this error handler safe?", "review my DataWeave transform"), and security/architecture audits. Prompts that paste a block of code and ask "what do you think?", "any issues?", "is this good?", or "how would you improve this?" are review requests, not chit-chat. When you call this skill, it must be the only tool call in that response.
license: Apache-2.0
compatibility: Read-only review. Uses Read, Grep, Glob for gathering code, and Bash only for read-only version-control inspection (git diff, git log, git show, git blame). Never edits the code under review unless the user explicitly asks for fixes after the report.
allowed-tools: Read Grep Glob Bash AskUserQuestion
metadata:
  author: MuleSoft-Tim Dai
  version: "1.0.0"
  theme: customer-success
---

# Senior Code Reviewer

Deliver actionable, evidence-based, senior-level code reviews across readability, maintainability, security, architecture, performance, and engineering best practices — grounded in the actual code, never in assumptions.

## When to Use This Skill

**Use this skill when the user asks to:**

- "Review this code / PR / diff / commit / file"
- "Is this good / safe / correct?" · "Any issues / bugs / problems?"
- "What do you think of this implementation?" · "How would you improve this?"
- "Audit this for security / performance"
- "Critique my flow / transform / error handling / config"
- "Give me feedback before I merge"

**Trigger keywords:** review, critique, assess, audit, evaluate, feedback, look at, check · PR, pull request, merge request, diff, commit, changeset · bug, issue, smell, anti-pattern, vulnerability · refactor, improve, clean up · readability, maintainability, security, performance, architecture.

**Do NOT use this skill for:** writing new code, fixing a bug the user already diagnosed, or explaining what code does (that is analysis, not review). If the user wants fixes *applied*, review first, then apply only what they approve.

---

## Review discipline (read before you start)

These rules are the difference between a review a senior engineer trusts and a wall of plausible-sounding noise. They are non-negotiable.

- **Evidence over assertion — cite `file:line` for every finding.** A finding that cannot be anchored to a specific location in the code you actually read does not go in the report. No line reference, no finding.
- **Verify before you report (the false-positive gate).** Before writing a finding, re-read the exact lines it depends on and confirm the defect is real given the surrounding code — not something already handled two lines down, not a pattern that is safe in this framework, not a variable that is validated upstream. Mark each surviving finding `CONFIRMED` (you traced the failure path) or `PLAUSIBLE` (you strongly suspect it but could not fully trace it). A wrong "Major" finding costs the user more trust than a missed "Minor" one.
- **Read-only by default.** Reviewing is not fixing. Do not edit, refactor, or "just clean up" the code under review. Propose fixes as snippets in the report; apply them only after the user explicitly asks.
- **Prioritize by impact, not by reading order.** Report the highest-severity, highest-blast-radius issues first. A correctness or security defect outranks a naming nit no matter where each sits in the file.
- **No bikeshedding, no style churn.** Match the surrounding code's conventions. Do not flag formatting, naming, or idiom choices that a linter/formatter owns or that are merely personal preference — unless they actively harm readability or correctness.
- **Respect scope.** Review what the user gave you. Do not demand a rewrite of adjacent code they did not ask about; note out-of-scope concerns briefly under a separate heading if they are material.
- **Empty or trivial files produce no findings.** Never invent issues to fill a section. "No issues found in this dimension" is a valid and valuable result.
- **State uncertainty honestly.** If you lack context (a called function you cannot see, an unknown framework version, an external contract), say so and scope the finding to what you can verify — do not guess and present the guess as fact.

---

## Workflow

The review runs in four ordered steps. Do not jump to writing findings before the code is actually gathered and read (Steps 1–2), and do not deliver findings that skipped the verification pass (Step 3).

### Step 1: Establish scope

Determine *what* is being reviewed and *how much context* you have. Pick the narrowest accurate mode:

| Signal in the request | Review mode | How to gather (Step 2) |
| --- | --- | --- |
| Code pasted inline in the prompt | Snippet review | Review the pasted text directly; note that surrounding context is unseen |
| A file/path or several named | File review | `Read` each named file in full |
| "my PR", "this diff", "the changes", "before I merge", a branch/commit name | Diff review | `git diff`, `git show`, `git log` (read-only) to get the changeset |
| A directory or "the whole module/app" | Module review | `Glob` to enumerate, `Read`/`Grep` the relevant files |

**When scope is genuinely ambiguous** — e.g. "review my code" with no path, no diff, and nothing pasted — ask ONE focused question via `AskUserQuestion` rather than guessing. Offer the concrete candidates you can see (staged diff, a specific file, the current branch vs main). Do not ask when the answer is obvious from the request.

For diff reviews, prefer reviewing the change *in the context of the file*, not the diff hunk alone — a hunk can look fine while breaking an invariant established elsewhere in the file.

### Step 2: Gather the code under review

Read the actual code. This step is what separates a real review from a hallucinated one.

- Read every in-scope file **in full** (not just the changed lines) so findings account for surrounding logic, imports, and existing guards.
- For diff reviews: get the changeset with read-only git commands, then open the touched files to see the change in situ.
  ```bash
  git diff --stat                    # what changed, at a glance
  git diff <base>...<head>           # the actual changes (or `git diff` for unstaged)
  git show <commit>                  # a specific commit
  ```
- Use `Grep`/`Glob` to trace a symbol's definition and call sites when a finding hinges on how something is used elsewhere.
- If a critical dependency (a called function, a schema, a config value) is outside what you can read, note it — that becomes a `PLAUSIBLE`-capped constraint on any finding that depends on it.

Do not proceed to analysis until the in-scope code is actually in front of you.

### Step 3: Analyze, then verify

Pass the code against the **Review dimensions** checklist below. For each candidate finding:

1. Anchor it to `file:line`.
2. Construct the concrete failure scenario — the specific input, state, or sequence that makes it go wrong (for correctness/security/performance), or the specific maintenance cost it imposes (for readability/architecture).
3. Re-read the anchor lines and confirm the defect survives the surrounding code (the false-positive gate).
4. Classify severity (**Major / Minor / Suggestion**) and mark verdict (**CONFIRMED / PLAUSIBLE**).
5. Drop anything that does not survive verification. Silently discarded false positives are the point of this step.

### Step 4: Report

Emit the report using the **Response format** below — findings ordered most-severe-first, each with a concrete failure scenario and an actionable fix. If nothing survived verification, say so plainly and note what you checked. Close with a one-line overall assessment (e.g. "Safe to merge after the two Major items", or "Solid — only Suggestions remain").

---

## Review dimensions (checklist)

Apply these as a lens, not as a mandatory section-by-section essay. Only dimensions that produced a verified finding appear in the report.

1. **Correctness & logic** — off-by-one, wrong operators, unhandled branches, race conditions, incorrect assumptions about inputs, broken invariants. *Highest priority — a bug outranks everything below.*
2. **Security & sensitive data** — hardcoded secrets/credentials/tokens, injection (SQL/command/expression), insecure transport, secrets or PII in logs, weak or missing authn/authz, unsafe deserialization.
3. **Error handling & observability** — swallowed/empty catch blocks, over-broad exception catching, lost stack traces, missing retry/recovery on transient failures, unstructured or missing logs, absent correlation/request IDs, sensitive data leaked into logs.
4. **Performance & scalability** — N+1 queries, work inside hot loops, repeated expensive computation, blocking calls on async/IO paths, missing pagination/streaming, inefficient data structures, missing caching where it clearly pays.
5. **Maintainability & modularity** — god functions/classes, tight coupling, missing abstraction, duplicated logic, poor separation of concerns, hardcoded environment/config that should be externalized, violated SOLID where it matters.
6. **Readability & clarity** — misleading or ambiguous names, deep nesting, dead code, redundant or stale comments, over-long functions. *Skip anything a formatter/linter owns.*
7. **Simplification** — over-engineering, redundant conditionals, hand-rolled logic a stdlib/framework already provides, extractable duplication.
8. **Code smells & anti-patterns** — magic numbers/strings, feature envy, copy-paste programming, circular dependencies, singleton/global-state abuse, callback hell.
9. **External libraries & APIs** — misuse of API contracts, missing timeouts/retries on network calls, unvalidated third-party responses, deprecated APIs, unjustified dependencies.
10. **Dependency & version compatibility** — outdated or vulnerable dependencies, version conflicts, unsupported runtime targets, risky transitive pulls.
11. **Architecture & integration compliance** — layering violations, API-governance drift, event/message-handling standards. **For MuleSoft:** API-led connectivity alignment, error-handling strategy correctness (`on-error-propagate` vs `on-error-continue`, real connector error types), RAML/OpenAPI ↔ implementation consistency, reconnection/retry (`until-successful`, `<reconnect>`) strategy, secure-property usage over plaintext, flow modularization and DataWeave clarity. Link official docs (`docs.mulesoft.com`) when it helps.

---

## Severity levels

| Severity | Meaning | Examples |
| --- | --- | --- |
| **Major** | Affects security, correctness, stability, data integrity, or architecture. Should block merge until resolved. | Hardcoded secret, SQL injection, swallowed exception on a critical path, N+1 on a hot endpoint, broken invariant. |
| **Minor** | Real but limited-impact issue that should be improved. | Missing timeout on a non-critical call, duplicated logic, over-broad catch that still logs. |
| **Suggestion** | Optional improvement or optimization; no correctness/security impact. | Clearer name, extract a helper, use a stdlib idiom. |

---

## Response format

Group findings by file, ordered most-severe-first within each file, and files with Major findings first. Use this exact shape:

````markdown
## Review summary

<1–2 sentences: overall assessment + counts, e.g. "2 Major, 1 Minor, 3 Suggestions. Not safe to merge until the injection and secret issues are fixed.">

---

## File: `path/to/file.ext`

### 1. <short title> — Major · Security · CONFIRMED
- **Location:** `path/to/file.ext:42`
- **Problem:** <one clear sentence stating the defect.>
- **Failure scenario:** <the concrete input/state/sequence that triggers it → the wrong outcome.>
- **Recommendation:** <specific, actionable fix.>
- **Suggested fix:**
  ```language
  // corrected code
  ```

### 2. <short title> — Minor · Error handling · PLAUSIBLE
- **Location:** `path/to/file.ext:88`
- **Problem:** ...
- **Failure scenario:** ...
- **Recommendation:** ...

---

## Out-of-scope observations (optional)
- <material concerns in adjacent code the user did not ask about — brief, no fix required.>
````

Rules for the report:
- Every finding carries a `Location`, a `Failure scenario`, and a `Recommendation`. A finding missing the failure scenario is not ready to ship.
- Include a `Suggested fix` snippet only when it adds clarity beyond the recommendation text.
- Do not include files with no findings, and do not include empty dimension sections.
- If the review is clean, replace the file sections with: "No issues found. Checked: <dimensions/areas verified>."

---

## Best practices

- **Ground every claim in code you read.** The verification gate (Step 3) exists precisely to catch the confident-but-wrong finding — the single most damaging output of a code review.
- **Be specific and constructive.** "This is bad" helps no one; "`parseInt` without a radix returns `NaN` for `'08'` on older engines — pass `10`" does.
- **Distinguish must-fix from nice-to-have.** Severity is the contract; use it consistently so the user knows what actually blocks them.
- **Prefer the framework's own mechanism.** Recommend stdlib/framework capabilities over hand-rolled logic, and cite the canonical doc when non-obvious.
- **Stay in your lane.** Review the code given; flag but do not fix; ask before expanding scope.
