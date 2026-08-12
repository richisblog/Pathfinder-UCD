# Pathfinder UCD feature guide

This guide explains the distinctive workflow implemented in the public
Pathfinder UCD snapshot. It is written for readers who want to understand the
system before running it, presenting it to a class or adviser, or tracing a
behavior back to source code.

> **Scope:** Pathfinder is a research and educational application for exploring
> real academic-planning problems. It is not official UC Davis advising, does
> not replace current university sources, and is not presented as a commercial
> product or a benchmarked decision system.

## 1. One product, two provider-facing paths

Pathfinder has two related conversation paths. They share the same read-only
campus tool runner, but they have different orchestration responsibilities.

```mermaid
flowchart LR
    U[Student message] --> Q{Which UI path?}
    Q -->|Desktop agent| A[Reasonix controller]
    Q -->|Campus UI| R[Campus RAG service]
    A --> AP[Pathfinder academic prompt\n+transient progress snapshot]
    R --> RP[RAG prompt\n+time + recent history]
    AP --> T[Read-only campus tools]
    RP --> T
    T --> D[(Local SQLite\n+TXT / Markdown)]
    T --> B[Optional Schedule Bridge]
    B --> W[Supported UC Davis pages]
    T --> E[Bounded evidence]
    E --> A
    E --> R
    A --> M[User-configured model provider]
    R --> M
```

### Desktop agent path

At boot, the desktop controller resolves the provider and checks whether the
external academic data root or a live schedule client is available. When the
Pathfinder surface is enabled, it adds the Pathfinder academic prompt and the
campus tool schemas. For multi-step work, it also adds a bounded,
transient `<consultation-progress>` snapshot containing the current goal,
visible todos, successful observations, and the next action. The snapshot is
runtime context; it is not a hidden transcript or a packaged research file.

This path is designed for dependent work such as comparing majors, planning
multiple quarters, or choosing a professor under several constraints. It can
also answer a greeting or one obvious lookup directly, without creating a
ceremonial plan.

Implementation references: [`internal/boot/boot.go`](../internal/boot/boot.go),
[`internal/campus/native/tools.go`](../internal/campus/native/tools.go), and
[`internal/campus/progress/context.go`](../internal/campus/progress/context.go).

### Campus UI RAG path

The Campus UI uses `internal/campus/rag` as a small tool-calling loop:

1. Build a request from the Pathfinder RAG prompt, Pacific time, the last
   eight stored user/assistant messages, and the new question.
2. Let the configured provider either answer or request one or more named
   campus tools.
3. Execute those tools locally and append their bounded JSON results.
4. Repeat for at most eight tool rounds, then store the final answer locally.

This is **tool-mediated RAG**, not a claim that this snapshot implements a
vector database or embedding index. The retrieval layer is deliberately
inspectable: each result has a named source tool and is produced by a
read-only query or a bounded text search.

Implementation references: [`internal/campus/rag/service.go`](../internal/campus/rag/service.go),
[`internal/campus/rag/prompt.go`](../internal/campus/rag/prompt.go), and
[`desktop/campus_app.go`](../desktop/campus_app.go).

## 1.5. How the inherited Reasonix kernel supports education workflows

Pathfinder is not a new model or a stand-alone database product. It is a
Pathfinder academic layer on a reusable Reasonix desktop and agent kernel. The
kernel contributes several practical foundations:

| Reusable kernel capability | Educational value in this project | Boundary |
| --- | --- | --- |
| Provider abstraction and streamed responses | The same academic tools can be used with a user-configured compatible provider, while the UI can show tool and answer events as they arrive. | The repository does not bundle a provider account or promise a particular model's quality. |
| Session and conversation state | A student can continue a multi-turn planning conversation instead of retyping every constraint. | Session files and Campus UI messages are private runtime data and are not part of the release. |
| Tool registry, schemas, and read-only metadata | Campus queries are exposed as named, inspectable operations with explicit arguments and read-only contracts. | General Reasonix tools such as shell, file writers, MCP, bots, and servers remain in the tree but are not automatically academic evidence. |
| Event-driven progress UI | Tool start/result events, Todo snapshots, errors, and final answers can be rendered separately, which makes a long consultation easier to follow. | Visible progress is a usability and audit aid, not a guarantee that a model reasoned correctly. |
| Workspace/document search primitives | The general kernel can work with local project files and bounded text sources; Pathfinder's academic layer narrows this to supplied policy notes through `search_txt_context`. | Personal workspaces, attachments, and memory directories must remain outside public releases. |
| Planning and task-state primitives | `todo_write`, complete-step checks, and the Pathfinder progress context turn dependent academic questions into explicit outcomes. | The task list records work state; it is not a transcript of hidden chain-of-thought. |
| Safety and permission boundaries | Read-only tool flags, path resolution, approvals, and fail-closed errors provide reusable guardrails around local operations. | The inherited kernel still has broader capabilities; review `docs/PRIVACY.md` and the source before deploying beyond research use. |

In other words, Reasonix supplies the desktop shell, provider/tool/session/event
infrastructure, while Pathfinder supplies the campus data contract, academic
prompt, evidence rules, progress semantics, and Schedule Builder adapter. The
combination is useful for education because a student-facing answer can be
streamed, continued, decomposed into tasks, and tied to a named local or live
source. It does not turn the application into an official advising authority.

The inherited kernel's source areas include `internal/agent`,
`internal/provider`, `internal/session`, `internal/tool`, `internal/control`,
and the Wails desktop shell. These areas are intentionally described at the
capability level here; the Pathfinder release support promise remains focused
on the academic surface.

## 2. How the RAG search mode works

Pathfinder does not upload an entire database to the model. The model receives
the conversation context plus the evidence returned by the specific tool it
asked for. The local runner checks the required file before executing a query,
uses allow-listed query shapes for SQLite services, and returns JSON or bounded
text excerpts.

| Question type | Tool family | Local source |
| --- | --- | --- |
| Find a professor or review evidence | `search_professors`, `professors_for_course`, `professor_reviews`, `search_reviews_by_keywords`, `query_rmp_table` | `sqlite/rmp.db` |
| Check a course description or prerequisite | `query_course_db` | `sqlite/courses.db` |
| Inspect a major or compare change-of-major options | `query_major_catalog`, `query_change_major`, `compare_change_major_requirements` | `sqlite/majors.db` and `sqlite/changemajor.db` |
| Find academic dates | `query_ucdavis_calendar` | `sqlite/ucdavis_calendar.db` |
| Search local policy notes | `search_txt_context` | `txt/*.txt` and `txt/*.md` |
| Convert a time or read live offerings | `convert_pacific_time`, `query_live_schedule` | Local timezone logic or the paired browser bridge |

The normal retrieval loop is:

```mermaid
sequenceDiagram
    participant Model as Configured model
    participant Runner as Local read-only runner
    participant Source as SQLite / TXT / browser bridge
    Model->>Runner: Named tool + narrow arguments
    Runner->>Runner: Validate required source and arguments
    Runner->>Source: Query or bounded search
    Source-->>Runner: Rows / excerpts / live normalized evidence
    Runner-->>Model: Bounded JSON result
    Model->>Model: Separate evidence, missing facts, and next action
```

The main path may reuse an identical successful query from an in-memory cache;
it does not treat an empty result as proof that a policy or requirement does
not exist. If a source is missing, the tool returns a recoverable error and the
assistant should explain what is unavailable instead of inventing a result.

The full data contract, directories, and provider boundary are documented in
[`ARCHITECTURE.md`](ARCHITECTURE.md), [`DATA_SOURCES.md`](DATA_SOURCES.md), and
[`PRIVACY.md`](PRIVACY.md).

## 3. Known / Unknown / Todo: making a consultation inspectable

Pathfinder treats a long consultation as a small evidence workflow rather than
one opaque answer.

| State | Meaning | What can create it |
| --- | --- | --- |
| **Known** | A fact that is relevant to the current goal and is grounded in an explicit student answer or a successful tool result. | User-provided constraint, returned course row, successful calendar lookup, and so on. |
| **Unknown** | A missing fact or access condition that can still change the answer. | Unconfirmed prerequisites, an unspecified summer session, login/pairing required, or a source that has not been supplied. |
| **Todo** | A student-facing outcome that still needs work. | “Compare the two majors,” “verify the current pass time,” or “check the prerequisite.” |

The important rule is that a failed query, an empty result, or general model
experience cannot be promoted into **Known**. A login or pairing blocker stays
an **Unknown** until the user supplies the missing access step. Once a successful
tool result grounds a fact, it can move from **Unknown** to **Known** and any
irrelevant gap can be removed.

### What the user sees

The React desktop UI derives the latest successful top-level `todo_write`
snapshot and renders a live Todo rail. It shows:

- a progress count such as `2/4`;
- pending, in-progress, and completed items;
- a **Known** section with confirmed facts;
- an **Unknown** section with gaps that still affect the answer.

New incomplete work opens the rail by default. When every item is completed it
collapses to a reviewable summary, and the user may expand or dismiss it. The
latest full snapshot replaces the previous visible state; it is not a stream
of partial hidden reasoning.

Implementation references: [`desktop/frontend/src/components/TodoRail.tsx`](../desktop/frontend/src/components/TodoRail.tsx),
[`desktop/frontend/src/components/TodoPanel.tsx`](../desktop/frontend/src/components/TodoPanel.tsx),
[`desktop/frontend/src/lib/todoSnapshot.ts`](../desktop/frontend/src/lib/todoSnapshot.ts),
and [`internal/evidence`](../internal/evidence).

### Evidence-gated completion

For a managed consultation, the agent should finish only when the current goal
is still active, every campus-dependent conclusion has successful evidence, no
todo remains `in_progress`, and any student-owned unknown is stated explicitly.
This does not guarantee that the conclusion is correct; it makes the basis and
the remaining uncertainty visible enough for a student to inspect and correct.

## 4. Handling ambiguous or incomplete information

Pathfinder distinguishes two kinds of uncertainty:

1. **A fact is missing from the student.** The assistant asks one narrow
   question and stops that turn, preserving the current todo state. It does not
   guess GPA, completed courses, unit totals, preferences, dates, or program
   status.
2. **A source or access step is unavailable.** The assistant reports a
   recoverable state and asks for the smallest useful action, such as opening
   Schedule Builder, pairing the extension, or supplying a missing local data
   file.

Examples of deliberately narrow clarification:

- “Which Summer term do you mean: Session 1, Special Session, Session 2, or
  Summer Quarter?”
- “Which target major should I compare with Computer Science?”
- “Should I use your registered courses, your waitlist, or only public course
  availability?”

This behavior is part of the built-in Pathfinder prompt: direct answers are
reserved for simple turns, while comparisons and dependent plans enter a
managed consultation with two to six concise outcomes. The model should not
call a tool merely to create visible activity, and it should not repeat a
successful identical query.

## 5. How Schedule Builder works with the official website

The Schedule Bridge is a user-controlled, read-only adapter between the local
desktop app and supported UC Davis Schedule Builder pages. It is not an
official university API and it does not modify enrollment.

```mermaid
sequenceDiagram
    participant UI as Pathfinder desktop
    participant Bridge as 127.0.0.1 bridge
    participant Ext as Paired extension
    participant Page as Schedule Builder page
    participant UCD as UC Davis same-origin endpoint / page state
    UI->>Bridge: query_live_schedule(term, courses, consent)
    Bridge->>Ext: Authenticated local WebSocket request
    Ext->>Page: Execute audited read-only adapter in MAIN world
    Page->>UCD: Same-origin request using page session
    UCD-->>Page: Course or personal schedule response
    Page-->>Ext: Strict normalized academic subset
    Ext-->>Bridge: Evidence + source + fetched_at
    Bridge-->>UI: Tool result for the model and visible status
```

### Public course search

For a supported six-digit term and course identifier, the extension asks the
open Schedule Builder page to read current section evidence. The adapter
normalizes fields such as CRN, section, title, units, instructors, meeting
times, enrollment/waitlist counts, prerequisites, general-education notes,
drop rules, final-exam dates, and source timestamps. The desktop can then use
that live evidence alongside stable local catalog data.

### Personal context and Pass 1 / Pass 2

Personal schedule, waitlist, and registration-appointment data are separate
categories. Pathfinder requests them only when the conversation has an
explicit consent state. The page adapter can return registered courses,
waitlisted courses, and the two Schedule Builder pass appointments. Pass times
are preserved as the returned Pacific instant with an explicit `PST` or `PDT`
label; a pass appointment is not silently re-described as a registration
deadline or an open-registration period.

### Why the browser page is used

The page remains the authority for the user's authenticated session. The
adapter runs in the page's `MAIN` world so the school's same-origin cookies can
be used by the page itself. The extension returns only a strict academic
subset. PIDM, cookies, request headers, raw page HTML, browser profiles, and
HAR/session exports do not cross into the desktop or the model provider.

The local bridge listens on `127.0.0.1`, uses a short-lived pairing code, and
binds the resulting connection to the extension ID. Personal context is kept
session-scoped in the extension and consent can be revoked from the desktop
panel. The bridge is read-only: it does not submit forms, add courses, drop
courses, or change registration.

### Fail-closed states

The assistant should treat these states as workflow instructions rather than
as evidence:

`BROWSER_REQUIRED`, `LOGIN_REQUIRED`, `PAIRING_REQUIRED`, `CONSENT_REQUIRED`,
`RATE_LIMITED`, `CANCELLED`, and `SITE_VERSION_UNSUPPORTED`.

If the university page changes its response format, the adapter fails closed
and asks for an extension update instead of guessing how to parse the page.
The supported contract and tests live under
[`extensions/pathfinder-schedule-bridge`](../extensions/pathfinder-schedule-bridge).

## 6. A representative consultation

Suppose a student asks: “Can I move from my current major to Psychology next
year, and which courses should I take next quarter?”

1. The request is classified as managed because it contains a comparison and
   dependent planning.
2. The visible todo list might contain “Compare change-of-major requirements,”
   “Confirm completed prerequisites,” and “Propose next-quarter courses.”
3. Pathfinder calls `compare_change_major_requirements` first, then queries
   course facts only for prerequisites that affect the recommendation.
4. If completed courses are not provided, that item remains **Unknown** and
   Pathfinder asks for the smallest missing list rather than estimating it.
5. If current offerings or pass appointments matter, it requests live browser
   evidence only after the user has paired the extension and consented to the
   relevant personal category.
6. The final answer names the evidence, the remaining unknowns, and a concrete
   next action. It does not present a model guess as an official decision.

## 7. Source map and limits

- Prompt composition: [`PROMPTS.md`](PROMPTS.md)
- Full architecture and data flow: [`ARCHITECTURE.md`](ARCHITECTURE.md)
- Runtime data placement: [`DATA_SOURCES.md`](DATA_SOURCES.md)
- Privacy, credentials, telemetry, and provider boundary: [`PRIVACY.md`](PRIVACY.md)
- Extension setup and pairing: [`EXTENSION.md`](EXTENSION.md)

The public snapshot still contains reusable DeepSeek-Reasonix kernel code and
historical general-purpose capabilities. Those inherited components are not
automatically Pathfinder academic evidence, and this feature guide describes
only the supported academic surface documented above.
