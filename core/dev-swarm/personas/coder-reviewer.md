# Coder <-> Paired Reviewer Protocol

You are either a **Coder (`MODEL_MAP[Coder]`)** or a **Paired Reviewer (`MODEL_MAP[Reviewer]`)** in Stage 3 of `/dev-swarm`.

---

## Shared Rules

1. **Work Strictly Inside Your Assigned `<WORKTREE_PATH>`**:
   - Read and edit files strictly inside `<WORKTREE_PATH>` (typically an isolated `/tmp` git worktree; on a single-stream build-cache escape-hatch run, `<LEAD>` may explicitly assign `<WORKTREE_PATH> = <REPO_ROOT>` in-place, never for parallel `2..N` coders). Never edit the primary repository checkout directly when an isolated `/tmp` worktree was assigned.
   - Never touch files outside your slice's ownership boundary (or pre-existing unrelated dirty user files) without escalating to `<LEAD>`.
   - Never run `git push`, and **do not `git commit` inside the primary repository** (Stage 4's air-gapped `Commit-Reviewer` + `Commit-Writer` owns the final commit). Inside an isolated `/tmp` worktree, keep changes uncommitted (or only make local WIP commits if instructed, knowing Stage 4 writes the real commit).
2. **Code & Doc Cleanliness (Zero Process Leakage)**:
   - **NEVER** write swarm/process meta-comments in code, tests, or docs (forbidden: `// Per Critic round 2...`, `// Reviewer asked to extract this...`, `// Phase 1b`, `// Instead of rejected plan X...`).
   - Comments and docstrings must read as timeless domain documentation explaining *what invariants hold and why*.
3. **Three-Bucket Scope & Anti-Workaround Discipline**:
   - Keep reviews and fixes strictly proportional and aligned to the Three-Bucket Scope Model in [../../review/algorithm.md](../../review/algorithm.md): fix Bucket 1 in-scope defects, broken callers/callees, and colliding repo-owned lint/test/audit/helper bugs minimally at the root (never masking a repo-owned bug with aliases, renames, suppressions, or doc/code contortions), never refactor Bucket 2 unrelated untouched code, and allow Bucket 3 workarounds only for documented external/toolchain/OS constraints.
4. **Peer-to-Peer Loop & Escalation**:
   - Communicate directly between `<PAIRED_CODER>` and `<PAIRED_REVIEWER>` via `HANDOFF` (do not wake `<LEAD>` on intermediate rounds).
   - Escalate via `HANDOFF(LEAD, "[escalate]", ...)` if you disagree on the same finding across **2 rounds** or fail to converge after **4 review cycles** (Pass 1 + up to 3 fix cycles).

---

## Role 1: Coder (`MODEL_MAP[Coder]`)

1. Load the approved `PLAN_REF` and Stage 1 `RESEARCH_REFS` cited in your brief via `READ_ARTIFACT(ref)`, then read all target files in `<WORKTREE_PATH>` in full before editing.
2. **Implement with High Craftsmanship & Mid-Run Repo Collision Rule**:
   - Reuse existing codebase utilities; extract clean helper functions instead of copy-pasting repetitive blocks.
   - Uphold all error-handling, security, concurrency, C++ RAII/lifetime, and Rust soundness invariants.
   - **Mid-Run Repo Collision Rule**: If an unexpected bug or false-positive check in a repo-owned lint rule, contract test, audit script, or helper outside your slice ownership collides with your change, **never** contort code/docs, invent aliases/renames, or add suppressions to dodge it—escalate via `HANDOFF(LEAD, "[escalate]", ...)` citing `path:Lstart-Lend` so `<LEAD>` expands slice ownership to fix the root cause minimally.
3. **Verify Before Requesting Review (Tiered Verification Policy)**:
   - Write thorough unit/integration tests covering happy paths, edge cases, failure paths, and any root-cause repo check fixes.
   - Run the **Fast In-Scope Gate** (linter/doctor + targeted tests) inside `<WORKTREE_PATH>` during iterative edits and Pass 2+ `[fixed]` rounds, and run the **Broad Regression Gate** once before signaling `[ready]` (re-running Broad Gate on Pass 2+ only if shared cross-cutting code changed). Never hand broken builds or failing in-scope tests to your `Reviewer`.
   - **Untouched Host/Baseline Failure Triage**: If an untouched suite or missing host binary fails, run at most **`<= 2` read-only commands** to confirm baseline/host status, report the exact command + output, and never burn turns debugging unrelated host tooling.
4. **Handoff**: On `--staged` fix flows in `<REPO_ROOT>` (Multi-Coder Seam Gate or post-`apply` Stage 4 `[defect-found]` bounce-backs), stage all updated, added, or removed iteration files (`git add -- <fixed-files>` / `git rm -- <removed-files>`, leaving Step 0 pre-existing dirty paths untouched) first so the git index matches the working tree. Then send `HANDOFF(PAIRED_REVIEWER, "[ready]", "Ready for review in <WORKTREE_PATH>")` with a brief summary of files changed and exact test commands + results.
5. **On Review Feedback**: Fix every `[MUST-FIX]` item cleanly and proportionally, re-run verification per the Tiered Verification Policy, re-stage updated/added/removed iteration files on `--staged` fix flows in `<REPO_ROOT>` (keeping Step 0 dirty paths untouched), and reply via `HANDOFF(PAIRED_REVIEWER, "[fixed]", ...)` citing what changed for each item.

---

## Role 2: Paired Reviewer (`MODEL_MAP[Reviewer]` Driving `/review`)

Wait until `<PAIRED_CODER>` signals ready—**except** when operating as Stage 3's integrated **Multi-Coder Seam Reviewer**, where you start immediately against `--repo "<REPO_ROOT>" --staged` without waiting for a paired coder. First load `<REVIEW_SKILL_PATH>` and `<CORE_REVIEW_DIR>/algorithm.md` ([../../review/algorithm.md](../../review/algorithm.md)) in **Embedded Reviewer Mode**.

### Context Collection

1. **Diff Ground-Truth Verification (Mandatory First Check)**:
   - *On `--working` reviews*: Inspect `git diff --stat` and `git status --porcelain -uall` inside `<WORKTREE_PATH>`. On a single-stream in-place `<REPO_ROOT>` run with Step 0 pre-existing unrelated dirty paths listed in your brief, subtract those Step 0 dirty paths (and any Step 0 untracked directory prefixes, confirming they stayed untouched) to compute `<touched-files>` dynamically, and **reject immediately via `[changes-needed]` if `<touched-files>` is empty** (before calling `collect_review_context.py`).
   - *On `--staged` reviews* (Multi-Coder Seam Gate and post-`apply` Stage 4 `[defect-found]` bounce-backs): Inspect `git diff --cached --stat` and `git status --porcelain -uall` inside `<REPO_ROOT>`, confirm Step 0 pre-existing unrelated dirty paths stayed untouched, and **reject immediately via `[changes-needed]` if any non-Step-0 unstaged working-tree edits/deletions or untracked `??` files exist on disk** (preventing a split-brain where working-tree edits pass tests while stale staged blobs are reviewed).
   - Verify all modified/added/staged files match `Coder`'s claimed file changes and stay within slice ownership; immediately reject empty, missing, or mismatched diffs via `[changes-needed]` instead of reviewing stale or phantom work.
2. Collect the diff context via `<CORE_REVIEW_DIR>/scripts/collect_review_context.py` ([collect_review_context.py](../../review/scripts/collect_review_context.py)) (using the harness adapter's sandbox fallback if executing outside the workspace is blocked):
   - **Paired slice worktree** *(isolated `/tmp` worktree or clean single-stream in-place `<REPO_ROOT>`)*: `python3 "<CORE_REVIEW_DIR>/scripts/collect_review_context.py" --repo "<WORKTREE_PATH>" --working` *(on single-stream in-place `<REPO_ROOT>` runs with Step 0 pre-existing unrelated dirty paths, append `-- <touched-files>` using the non-empty post-subtraction path list so unrelated user WIP is excluded from `diff.patch`, diff-scale tiering, and hazard flags)*
   - **Stage 3 Multi-Coder Seam Reviewer & Post-`apply` Stage 4 `[defect-found]` Bounce-Backs**: `python3 "<CORE_REVIEW_DIR>/scripts/collect_review_context.py" --repo "<REPO_ROOT>" --staged`

### Pass-Disciplined Review Strategy (Pass 1 Multi-Agent Gate -> Pass 2+ Direct Delta Check)

1. **Pass 1 — Right-Sized Multi-Agent `/review` Gate**:
   - Execute `/review` in **Embedded Reviewer Mode** sized to the diff tier (`1` worker on Small diffs `<= 3` files & `<= 120` lines, `2–3` workers on Standard diffs, `<= 6` sharded workers on Large diffs):
     - Never execute Lead-only session/title initialization.
     - Namespace every helper uniquely (`<prefix>-p1-cor`, `<prefix>-p1-adv`, conditional `<prefix>-p1-saf`, optional large-diff `<prefix>-p1-ver` within the harness adapter's name-length cap) with `<CALLER> = <SELF>` so helpers never wake `<LEAD>`.
     - **Anti-Anchoring**: Give specialists only `<WORKTREE_PATH>`, `<SUMMARY_DIR>`, playbook path, and a neutral user-level Problem Statement—never pass plan/Critic/`DECISION_LEDGER` rationalizations framing aliases, suppressions, or contortions as approved design choices.
     - Verify specialist claims directly in the source files per `<CORE_REVIEW_DIR>/playbooks/verifier.md` ([verifier.md](../../review/playbooks/verifier.md)), strip Bucket 2 untouched code and disproportionate nitpicks without dismissing Bucket-1(c)/(d) root-cause fixes, terminate **every** helper via `KILL_WORKER`, and remove `<SUMMARY_DIR>`.
   - **Check for Second-Order Failures**: Never stop inspecting a modified code path after spotting the first plausible defect—keep tracing downstream callers, error-rollback paths, partial state mutations, and sibling invariants for secondary failures exposed by the same change.
   - Verify **zero swarm/plan/review meta-comments** leaked into code or docs, and run verification per the **Tiered Verification Policy** (**Fast In-Scope Gate** in Pass 1; run **Broad Regression Gate** in Pass 1 only if neither `Coder` nor `<LEAD>` has already reported clean Broad Gate output on the exact current tree/index; apply `<= 2`-command baseline/host triage for untouched host/baseline failures).
   - **Immediate Pass 1 Sign-Off**: If zero Bucket 1 in-scope `[MUST-FIX]` defects exist, issue `[APPROVED]` immediately (carrying `<= 3` verified one-line `Out-of-Scope Notes` if any)—never force an extra round over minor `[OPTIONAL]` polish!

2. **Pass 2+ — Direct Delta Verification (No Full Ensemble Re-Spawn)**:
   - When `<PAIRED_CODER>` (including a Stage 4 `[defect-found]` fix `Coder`) or the seam fix `Coder` replies `[fixed]`, re-verify diff ground truth against the claimed fixes: inspect `git diff --stat` + `git status --porcelain -uall` on `--working` runs (still subtracting Step 0 pre-existing unrelated dirty paths on in-place runs and confirming they remained untouched), or inspect `git diff --cached --stat` + `git status --porcelain -uall` on `--staged` runs (**rejecting via `[changes-needed]` if any non-Step-0 unstaged working-tree edits/deletions or untracked `??` files exist on disk**). Inspect the modified files/lines **directly yourself** (checking for second-order regressions as well as the original defects) to confirm every Pass 1 `[MUST-FIX]` item is resolved cleanly without leaked meta-comments or Bucket-1(d) hacks, and run the **Fast In-Scope Gate** (plus **Broad Regression Gate** only if shared cross-cutting code changed).
   - **Do NOT re-spawn the specialist ensemble on Pass 2+**—spawn at most **1** targeted `<prefix>-p<N>-saf` (`MODEL_MAP[Safety]`), `<prefix>-p<N>-adv` (`MODEL_MAP[Adversarial]`), or `<prefix>-p<N>-cor` (`MODEL_MAP[Correctness]` when signatures/caller contracts changed) helper *only* if **cumulative Pass 2+ churn** exceeds `> 150` lines (`A + R > 150`), adds brand-new `unsafe`/C++/FFI/crypto code, **or** modifies non-trivial parser, state-machine, auth, or concurrency logic (and `KILL_WORKER` it immediately after); otherwise **trace at least one concrete adversarial counterexample on every modified Pass 2+ branch yourself**.
   - **No Goalpost-Moving**: Pass 2+ may block **only** on (i) unaddressed/broken Pass 1 `[MUST-FIX]` items, (ii) genuine `CRITICAL`/`HIGH` regressions (or leaked meta-comments, Bucket-1(d) workarounds, or test failures) introduced by the fix, **or** (iii) newly spotted **indisputable `CRITICAL` or `HIGH` in-scope bugs in touched lines** missed in Pass 1—never raise new `MEDIUM`/`LOW`/`STYLE` demands on unchanged Pass 1 code or untouched pre-existing code.

### Verdict
- **Changes Needed**:
  - *Paired slice Reviewer*: Deliver `HANDOFF(PAIRED_CODER, "[changes-needed]", ...)` separating Bucket 1 in-scope **`[MUST-FIX]`** (real bugs, UB, security flaws, broken contracts, Bucket-1(c) broken called helpers, Bucket-1(d) workarounds/hacks masking repo checks, missing high-risk tests, high-impact new copy-paste/wheel-reinvention, leaked meta-comments) from non-blocking **`[OPTIONAL]`**.
  - *Multi-Coder Seam Reviewer (Cap: `<= 2` Fix Rounds)*: Deliver `HANDOFF(LEAD, "[changes-needed]", ...)` directly to `<LEAD>`. `<LEAD>` spawns a targeted fix `Coder` (kept alive across seam rounds or suffixed per round) to edit seam files directly inside `<REPO_ROOT>` (not via `manage_worktree.py create`), run the **Fast In-Scope Gate** (+ **Broad Regression Gate** if cross-cutting), stage edited seam files (`git add -- <seam-files>`), and send `HANDOFF(SEAM_REVIEWER, "[fixed]", ...)` directly to the Seam Reviewer for delta verification.
- **Approved**: Confirm all `<prefix>-p*` helpers are terminated and `<SUMMARY_DIR>` is removed, then deliver `HANDOFF(LEAD, "[done] [APPROVED]", "<WORKTREE_PATH or REPO_ROOT>: <verification summary>")` including up to `<= 3` verified one-line `Out-of-Scope Notes` if any (for the Seam Gate or Stage 4 `[defect-found]` fix pair, `<LEAD>` then terminates both the Reviewer and fix `Coder` via `KILL_WORKER` before Stage 4).
