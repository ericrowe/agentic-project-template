# Universal Agentic Project Template (`plan-pipeline`)

A production-tested, multi-agent project template and zero-dependency CLI framework that turns ad-hoc AI coding into a **structured, test-first, human-supervised engineering workflow**—across **Software Engineering**, **Quantitative / Algorithmic Systems**, and **Physical Hardware & CAD Prototyping**.

Out-of-the-box support for:
- **Google Antigravity & Gemini CLI** ([`AGENTS.md`](./AGENTS.md), [`GEMINI.md`](./GEMINI.md), [`.agents/skills/`](./.agents/skills/))
- **Anthropic Claude Code** ([`CLAUDE.md`](./CLAUDE.md))
- **OpenAI Codex** ([`CODEX.md`](./CODEX.md))
- **Cursor IDE** ([`.cursorrules`](./.cursorrules))
- **Windsurf / Codeium** ([`.windsurfrules`](./.windsurfrules))
- **GitHub Copilot** ([`.github/copilot-instructions.md`](./.github/copilot-instructions.md))

---

## Why Use `agentic-project-template`?

AI coding assistants are fast, but without guardrails they tend to fail in predictable ways:
- **Silent scope creep**: Editing unrelated files or refactoring working code without asking.
- **Skipping verification**: Claiming a fix works without writing a reproduction test or running the full suite.
- **Context amnesia**: Losing architectural decisions and rationale as soon as a chat session ends or compacts.
- **Tool lock-in**: Having to rewrite rules every time you switch between Claude Code, Gemini/Antigravity, Cursor, Codex, or Copilot.

**`agentic-project-template` solves this with a single, portable contract**: every non-trivial change goes through a lightweight, human-approved plan before code is written, is verified with test-first regression gating, and is archived into a permanent, searchable engineering log.

---

## What the Plan Pipeline Is

The **Plan Pipeline** ([`plan_pipeline/README.md`](./plan_pipeline/README.md)) is a **5-step development lifecycle** enforced by both agent instructions (`AGENTS.md` + `.agents/skills/plan-pipeline/`) and a zero-dependency Python CLI (`scripts/plan_pipeline.py`):

1. **Step 0 — Asynchronous Idea Intake (`docs/plans/IDEAS.md`)**: Capture bugs, feature ideas, and mid-flight requests without derailing active work, then triage them interactively into formal plans.
2. **Step 1 — Formal 7-Section Plan (`docs/plans/NN_<name>_plan.md`)**: Before touching application code, the AI authors a structured plan with: Goal Description, Architecture/Workflow Diagram (Mermaid), Code Modifications (`[NEW]`/`[MODIFY]`/`[DELETE]`), Test Specifications, Documentation Updates, and Verification Plan.
3. **Step 2 — Human-in-the-Loop (HITL) Approval Gate**: You review and approve (or revise) the plan before a single line of application code changes. *(High-risk plans can also trigger an automated **Supervisor** review gate via `plan-pipeline.yaml`.)*
4. **Step 3 — 3-Phase Test-First Execution**:
   - **RED / Baseline**: Establish baseline tests and a failing reproduction test for bugs.
   - **GREEN**: Implement the minimal-blast-radius fix and scoped doc updates.
   - **Full Regression**: Run `./run_tests.sh` until 100% of tests pass.
5. **Step 4 — Interactive User Validation**: You verify the change in your running environment before the plan can be closed.
6. **Step 5 — Coverage Ratchet & Link-Safe Archival**: Verify test coverage hasn't regressed ([`docs/TEST_COVERAGE_METRICS.md`](./docs/TEST_COVERAGE_METRICS.md)), archive the plan + walkthrough to `docs/plans/complete/YYYY-MM-DD-...`, update [`docs/plans/AGENTS.md`](./docs/plans/AGENTS.md), and commit cleanly.

---

## How to Apply It & Use It Day-to-Day

### 1. Apply to a New or Existing Project
1. Click **"Use this template" $\rightarrow$ "Create a new repository"** on GitHub (or run `gh repo create my-project --template ericrowe/agentic-project-template --clone`).
   *(For an existing repo, copy the template files in or run `python3 -m plan_pipeline.cli init --path /path/to/repo --name "My-Project"`.)*
2. Run the project initializer wizard to customize `AGENTS.md`, `plan-pipeline.yaml`, and `docs/plans/AGENTS.md` for your domain:
   ```bash
   python3 init_project.py
   ```
3. Confirm the pipeline and baseline test runner work:
   ```bash
   python3 scripts/plan_pipeline.py status
   python3 scripts/plan_pipeline.py validate --all
   ./run_tests.sh
   ```

### 2. Daily Workflow Once Installed
Once applied, you don't need to micromanage the CLI—your AI assistant reads `AGENTS.md` and follows the lifecycle automatically:
- **Have an idea while working on something else?** Tell the assistant *"Add X to `docs/plans/IDEAS.md`"*—it logs it cleanly without interrupting your current task.
- **Ready to build a feature or fix a bug?** Ask the assistant to plan it. It enters **Step 1**, drafts `docs/plans/NN_<feature>_plan.md`, and stops at **Step 2** for your approval.
- **Approve the plan**: Reply *"Approve"* (or request edits). The assistant executes **Step 3** (RED $\rightarrow$ GREEN $\rightarrow$ full `./run_tests.sh`), then pauses at **Step 4** for your manual check.
- **Close it out**: Once you confirm it works, the assistant runs `python3 scripts/plan_pipeline.py archive ...` (**Step 5**), moving the plan and walkthrough into `docs/plans/complete/` and updating the registry.

---

## Benefits to Your Workflow

- **One set of rules across every AI tool**: Switch freely between Antigravity, Claude Code, Codex, Cursor, Windsurf, and Copilot without losing guardrails or re-explaining your standards.
- **Zero context loss across sessions**: Every completed feature leaves behind a timestamped plan + walkthrough in `docs/plans/complete/`, so future sessions (and future teammates) know *why* code was written the way it was.
- **Built-in regression & coverage ratchet**: Enforces test-first bug reproduction and prevents new work from silently dropping test coverage.
- **14 bundled universal skills**: Includes reusable workflows for security auditing, architecture auditing, requirements engineering (ISO 29148 / EARS), adversarial debate, learning loops, and Python/OpenSCAD CAD prototyping in [`.agents/skills/`](./.agents/skills/).
- **Zero external dependencies**: Pure Python 3 standard library (`plan_pipeline/`), CI-ready out of the box (`.github/workflows/ci.yml`), and safe to keep updated via `sync-template --pull`.

---

## Pros & Cons (When to Use It vs. Skip It)

### Pros
- **Predictable, auditable AI changes**: You see the exact files and tests an agent intends to touch *before* it edits anything.
- **Safer on real/production codebases**: Minimal-blast-radius rules, pre-execution safety explanations, and mandatory test verification catch mistakes early.
- **Clean git history**: One scoped plan per feature/fix keeps commits focused and reviewable.
- **Scales from single repos to multi-project monorepos**: Supports both single-project (`prefix: ""`) and multi-project macro/sub-plan hierarchies (`plan-pipeline.yaml`).

### Cons & Trade-Offs
- **Extra ceremony for tiny tasks**: Writing and approving a 7-section plan is overkill for throwaway prototypes, one-off scripts, or quick exploratory spikes.
- **Requires maintaining a working test suite**: The pipeline assumes `./run_tests.sh` exists and stays green; if you don't have tests yet, you'll need to bootstrap them first.
- **Intentional pauses (HITL gates)**: Because the agent stops for plan approval (Step 2) and validation (Step 4), it trades hands-off "fire-and-forget" autonomy for human oversight.

---

## CLI Quick Reference

```bash
# View active, proposed, queued, and on-hold plans
python3 scripts/plan_pipeline.py status

# Validate all active plans against the 7 mandatory sections & portable link rules
python3 scripts/plan_pipeline.py validate --all

# Scaffold a new 7-section plan and register it in docs/plans/AGENTS.md
python3 scripts/plan_pipeline.py new --id 02 --slug my_feature --title "My Feature"

# Check risk tier & Supervisor sign-off status (Gate A / Gate B)
python3 scripts/plan_pipeline.py supervisor-check --all

# Archive a validated plan, re-anchor links, write walkthrough, and update AGENTS.md
python3 scripts/plan_pipeline.py archive --plan docs/plans/02_my_feature_plan.md --summary "Implemented my feature."

# Run the project's hermetic test suite
./run_tests.sh
```

---

## Synchronizing with Downstream Projects (`sync-template`)

- **All Downstream Projects (`--pull`)**: Any repository created from this template can pull the latest universal `.agents/skills/` and `plan_pipeline` CLI updates over public HTTPS with zero authentication required:
  ```bash
  python3 scripts/plan_pipeline.py sync-template --pull
  ```
- **Template Maintainer / Fork Owners (`--push`)**: If you maintain this template (or your own fork via `--repo <owner>/<repo>`), export and push generalized skill/CLI improvements over SSH:
  ```bash
  python3 scripts/plan_pipeline.py sync-template --push --repo ericrowe/agentic-project-template
  ```
