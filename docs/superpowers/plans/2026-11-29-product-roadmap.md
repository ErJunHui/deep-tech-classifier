# Product Roadmap: From Classifier to Deep Tech Scouting Tool

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. **Only Phase 1 is ready to execute.** Phases 2–6 are outlines; each gets its own plan file before any code is written.

**Goal:** Turn the pipeline from a binary deep tech / general tech labeller into a tool that learns from its reviewers, profiles companies, finds new ones and tracks them over time.

**Architecture:** Each phase is a separate subsystem that leaves the existing CLI and web app working. Phase 1 adds a `learning/` package that reads the web app's run folders (`runs/<run_id>/decisions.json` plus the pipeline checkpoints) and feeds reviewer corrections back into reports, the reference set and the classifier prompt.

**Tech Stack:** Python 3.10+, pandas, FastAPI (web app), `unittest` (tests), the existing Anthropic/Gemini/OpenAI provider layer.

**Spec:** The conversation of 2026-11-29 that produced the six ideas below; no separate spec file. Ordering: Phase 1 first (cheap, uses data already captured), then Phases 2 and 3 together, which make up the "scouting tool".

## Phase overview

| Phase | What it adds | Why it matters | Status |
|---|---|---|---|
| 1. Learn from reviewers | Corrections dataset, agreement report, reviewer examples in the prompt, reference-set candidates | The tool improves with use and its confidence can be checked against people | **Planned in detail below** |
| 2. Company profiles | Sub-domain, TRL, commercial stage, IP strength per company | "What kind of deep tech, how mature" instead of yes/no | Outline |
| 3. Discovery mode | Finds Singapore deep tech companies from EPO patents, not from an input list | Surfaces companies nobody put on the list | Outline |
| 4. Watchlist | Scheduled re-runs of saved lists, with a report of what changed | Ongoing monitoring instead of one-off screening | Outline |
| 5. Ecosystem view | Landscape across all runs, by sub-domain, TRL and stage | Portfolio and policy view, gaps and clusters | Outline (needs 2) |
| 6. Swappable rubrics | Criteria in a config file instead of the prompt | Same engine screens for grants, the EU definition, a fund thesis | Outline |

## Global Constraints

- The CLI (`python classify.py ...`) and an existing `config.json` must behave exactly as today unless the user turns a new option on. Every new config key has a default that keeps current behaviour.
- New config sections are added to `config.template.json`, given defaults in `pipeline/settings.py`, and documented in `README.md`.
- Reviewer data is read-only to the `learning/` package: it never writes to `runs/<run_id>/`.
- The reference check (`tests/reference/check.py`) is the model gate. Nothing adds companies to `tests/reference/companies.xlsx` automatically.
- Tests use `unittest`. Run them with `python -m unittest discover tests`. No real API calls in tests.
- No model names outside `pipeline/models.py` (see `docs/open-checks.md`).

## Review Focus

1. **A company being classified is also in the corrections file.** Expected: its own correction is never shown as an example, otherwise the reference check and any evaluation are leaked. Test in Task 3 (`test_select_excludes_same_company`).
2. **One run's `decisions.json` is unreadable** (`decisions.load` raises `DecisionError`). Expected: `collect` skips that run with a warning and returns the others. Test in Task 1 (`test_collect_skips_unreadable_decisions`).
3. **The same company was decided differently in two runs.** Expected: the latest decision (by `at`) wins and only one correction is returned. Test in Task 1 (`test_collect_latest_decision_wins`).
4. **Examples are turned on but the corrections file is missing or empty.** Expected: the run proceeds without examples and logs one warning; no row ends in an error. Test in Task 3 (`test_missing_corrections_file_runs_without_examples`).
5. **Very long or multi-line reviewer notes.** Expected: each note is cut to 300 characters on one line in the prompt, so a few examples cannot push the classifier past its token budget. Test in Task 3 (`test_format_examples_truncates_notes`).

---

# Phase 1: Learn from reviewer decisions

**What exists today:** the web app stores a decision history per row in `runs/<run_id>/decisions.json` (`webapp/decisions.py`; `current(history)` gives the row's live decision). `webapp/run_store.py` reads each run's companies, config and pipeline results. Nothing reads decisions across runs.

**Phase 1 exit criteria:**
- `python -m learning.corrections` writes `learning/corrections.jsonl` from all runs.
- `python -m learning.agreement` and `GET /api/learning/agreement` report how often reviewers agree with the pipeline, broken down by risk flag, confidence tier, model and domain.
- With `learning.examples_enabled: true`, the classifier prompt includes up to `max_examples` relevant past corrections, and each output row records which ones.
- The reference check passes with the examples turned on and turned off. Record both results in this file.

## File structure

| File | Responsibility |
|---|---|
| `learning/__init__.py` | Package marker |
| `learning/corrections.py` | Read every run's decisions and results into `Correction` records; JSONL read/write; CLI |
| `learning/agreement.py` | Agreement and calibration statistics from corrections; CLI |
| `learning/examples.py` | Pick relevant corrections for one company and format them as prompt text |
| `learning/candidates.py` | Write reference-set candidates for a person to review |
| `agents/classifier_agent.py` | `_build_user_message`, `classify`, `build_batch_request` accept `examples_text` |
| `pipeline/orchestrator.py` | Load corrections once, attach `examples_text` and `reviewer_examples` to each gathered record |
| `pipeline/settings.py`, `config.template.json` | `learning` section |
| `data/writer.py` | `Reviewer Examples` column in Full Detail and Legend |
| `webapp/app.py`, `webapp/settings_map.py` | Agreement endpoint; refresh corrections before a run; point the run config at the file |
| `tests/reference/check.py` | `--with-examples` flag; examples off by default |
| `tests/test_learning/` | Tests for all of the above |

### Task 1: Corrections dataset

**Files:**
- Create: `learning/__init__.py`, `learning/corrections.py`
- Test: `tests/test_learning/__init__.py`, `tests/test_learning/test_corrections.py`

**Interfaces:**
- Consumes: `webapp.run_store.RunStore(root, project_root)` (`list_runs`, `companies`, `read_results`, `config`), `webapp.decisions.load`, `webapp.decisions.current`, `webapp.decisions.DecisionError`, `pipeline.review.risk_flag`.
- Produces:
  - `@dataclass(frozen=True) Correction`: `key: str, company_name: str, uen: str, run_id: str, row_index: int, pipeline_verdict: str, reviewer_verdict: str, changed: bool, note: str, risk: str, confidence: int, model: str, domain: str, epo_domain: str, description: str, at: str`
  - `company_key(name: str, uen: str) -> str`: `"uen:" + uen.upper().strip()` when a UEN is given, else `"name:" +` the name lowercased with punctuation and the suffixes `pte`, `ltd`, `limited`, `private`, `inc`, `llp` removed and whitespace collapsed.
  - `collect(runs_root: Path, project_root: Path) -> List[Correction]`
  - `write_jsonl(corrections: List[Correction], path: Path) -> None` (atomic: temp file then `os.replace`)
  - `read_jsonl(path: Path) -> List[Correction]` (returns `[]` for a missing file and skips lines that don't parse)

- [ ] **Step 1: Write the failing tests** in `tests/test_learning/test_corrections.py`. Build run folders in a temp dir with a fake `meta.json`, input CSV, `config.json`, checkpoint and `decisions.json`. Copy the layout `tests/test_webapp/test_rows.py` and `test_run_store.py` already build.
  - `test_company_key_prefers_uen`: `company_key("Acme Pte. Ltd.", "201912345k") == "uen:201912345K"`
  - `test_company_key_normalises_name`: `company_key("Acme Pte. Ltd.", "") == company_key("ACME", "") == "name:acme"`
  - `test_collect_confirm_and_change`: one run with row 0 confirmed and row 1 changed (note `"No novel hardware"`). Expect two corrections: row 0 `changed is False` with `reviewer_verdict == pipeline_verdict`; row 1 `changed is True`, `reviewer_verdict == "general tech"`, `note == "No novel hardware"`.
  - `test_collect_ignores_restored_and_undecided_rows`: a row whose last entry is `restore` and a row with no history give no correction.
  - `test_collect_ignores_error_rows`: a result with `classification == "error"` gives no correction even if `decisions.json` has an entry for it.
  - `test_collect_latest_decision_wins`: the same UEN is confirmed in run A (`at` 10:00) and changed in run B (`at` 11:00). Expect exactly one correction, from run B.
  - `test_collect_skips_unreadable_decisions`: run A's `decisions.json` is `"[not json"`, run B is valid. Expect run B's corrections and a logged warning (`assertLogs("learning.corrections", "WARNING")`).
  - `test_description_prefers_web_description`: `description` is the result's `web_description` when present, else the input description.
  - `test_jsonl_round_trip`: `read_jsonl(path)` after `write_jsonl` returns equal records. A missing file gives `[]`.

- [ ] **Step 2: Run the tests and check they fail**
  Run: `python -m unittest tests.test_learning.test_corrections -v`
  Expected: errors with `ModuleNotFoundError: No module named 'learning'`

- [ ] **Step 3: Implement `learning/corrections.py`** with the interfaces above. `collect` goes through `RunStore.list_runs()`, and for each run calls `decisions.load(run_dir)`, catching `DecisionError` and `OSError` (log a warning and skip the run). It pairs each current decision with `read_results(run_id)[0][index]` and `companies(run_id)[index]`. Use `review.risk_flag(result)` for `risk` and `result.get("epo_primary_domain")` for `epo_domain`, mapping `"N/A"` to `""`. Deduplicate by `key`, keeping the largest `at`. Return the list sorted by `at`.
  Add `if __name__ == "__main__":` with `argparse` options `--runs` (default `runs`) and `--out` (default `learning/corrections.jsonl`). Print `"<n> corrections (<m> changed) from <r> runs -> <out>"`.

- [ ] **Step 4: Run the tests and check they pass**
  Run: `python -m unittest tests.test_learning.test_corrections -v`
  Expected: all pass

- [ ] **Step 5: Commit**
  ```bash
  git add learning/ tests/test_learning/
  git commit -m "Collect reviewer decisions across runs into a corrections dataset"
  ```

### Task 2: Agreement report

**Files:**
- Create: `learning/agreement.py`
- Modify: `webapp/app.py` (new route next to `get_export`)
- Test: `tests/test_learning/test_agreement.py`, `tests/test_webapp/test_api.py`

**Interfaces:**
- Consumes: `Correction`, `collect` (Task 1), `pipeline.review.confidence_tier`.
- Produces:
  - `agreement(corrections: List[Correction]) -> Dict[str, Any]` returning
    `{"overall": Bucket, "by_risk": {str: Bucket}, "by_tier": {str: Bucket}, "by_model": {str: Bucket}, "by_domain": {str: Bucket}, "calibration": [Band]}`
    where `Bucket = {"decided": int, "confirmed": int, "changed": int, "agreement": float | None}` (`agreement = confirmed / decided`, `None` when `decided == 0`, rounded to 3 places). `by_domain` uses `epo_domain`, or `"Unknown"` when it is empty. `Band = {"band": "50-59", "decided": int, "mean_confidence": float, "agreement": float}` for 10-point bands from `0-9` to `90-100`, listing only bands with decisions.
  - `GET /api/learning/agreement` returns `agreement(collect(<runs root>, project_root))` plus `"corrections": n`.

- [ ] **Step 1: Write the failing tests**
  - `test_agreement_empty`: `agreement([])["overall"] == {"decided": 0, "confirmed": 0, "changed": 0, "agreement": None}` and `calibration == []`
  - `test_agreement_overall_and_by_risk`: 3 confirmed Clear and 1 changed Escalate. Expect overall agreement `0.75`, `by_risk["Clear"]["agreement"] == 1.0` and `by_risk["Escalate"]["agreement"] == 0.0`.
  - `test_calibration_bands`: confidences 55 (confirmed), 58 (changed) and 92 (confirmed). Expect band `"50-59"` with `decided == 2`, `mean_confidence == 56.5`, `agreement == 0.5`, and band `"90-100"` with `agreement == 1.0`.
  - `test_by_domain_unknown_for_blank`
  - In `test_api.py`: `test_learning_agreement_endpoint` returns 200 with `"overall"` and `"corrections"` for a data root with one decided run, and `corrections == 0` with no runs.

- [ ] **Step 2: Run the tests and check they fail**
  Run: `python -m unittest tests.test_learning.test_agreement tests.test_webapp.test_api -v`
  Expected: the new tests fail

- [ ] **Step 3: Implement `learning/agreement.py`** and the route in `create_app`. Use the same `RunStore` the app already builds. Add a CLI that prints the overall line, then one table per breakdown sorted by `decided`, highest first.

- [ ] **Step 4: Run the tests and check they pass**
  Run: `python -m unittest discover tests`
  Expected: all pass

- [ ] **Step 5: Commit**
  ```bash
  git add learning/agreement.py webapp/app.py tests/
  git commit -m "Report how often reviewers agree with the pipeline"
  ```

### Task 3: Reviewer examples in the classifier prompt

**Files:**
- Create: `learning/examples.py`
- Modify: `agents/classifier_agent.py` (`_build_user_message`, `classify`, `build_batch_request`), `pipeline/orchestrator.py` (gather record, `_classify_online`, batch request), `pipeline/settings.py`, `config.template.json`, `data/writer.py`, `webapp/settings_map.py` (`to_pipeline_config`), `webapp/app.py` (`post_run`, `resume_run`), `tests/reference/check.py`, `README.md`
- Test: `tests/test_learning/test_examples.py`, `tests/test_fixes.py` (prompt), `tests/test_webapp/test_settings_map.py`

**Interfaces:**
- Consumes: `Correction`, `company_key`, `read_jsonl`, `collect`, `write_jsonl` (Task 1).
- Produces:
  - Config: `"learning": {"examples_enabled": false, "max_examples": 4, "corrections_file": "learning/corrections.jsonl"}`. A relative `corrections_file` is resolved against the project root.
  - `select_examples(corrections: List[Correction], company_name: str, uen: str, domain: str, epo_domain: str, k: int) -> List[Correction]`
  - `format_examples(examples: List[Correction]) -> str` (returns `""` for an empty list)
  - `_build_user_message(..., examples_text: str = "")`, and the same keyword on `classify(...)`. `build_batch_request` reads `company_data.get("examples_text", "")`.
  - Gathered record keys: `"examples_text": str` and `"reviewer_examples": List[str]` (the example company names). The result row gets `"reviewer_examples": "; ".join(names)`.

- [ ] **Step 1: Write the failing tests**
  - `test_select_excludes_same_company`: corrections include the company's own UEN. It never appears in the result.
  - `test_select_prefers_changed_then_matching_domain_then_recent`: with `k=2`, a changed correction in the same `epo_domain` ranks before a changed one in another domain, which ranks before a confirmed one in the same domain. Ties go to the more recent `at`. Ranking key: `(changed, epo_domain == target or domain.lower() == target_domain.lower(), at)`, descending.
  - `test_select_k_zero_returns_empty`
  - `test_format_examples_truncates_notes`: a 1,000-character note with newlines comes out as a single line of at most 300 characters ending in `…`.
  - `test_format_examples_shape`: the output starts with `"## PAST REVIEWER DECISIONS"` and has one line per example: `- {company_name} ({domain or epo_domain}): pipeline said {pipeline_verdict}, reviewer decided {reviewer_verdict}. Reason: {note or "none given"}`
  - In `tests/test_fixes.py`: `test_user_message_includes_examples_before_output_format`, where `examples_text` appears and comes before `"## OUTPUT FORMAT"`. Also `test_user_message_unchanged_without_examples`, where the message is byte-for-byte identical to calling it without `examples_text`.
  - `test_missing_corrections_file_runs_without_examples` (orchestrator gather with `examples_enabled: true` and a missing file): records have `examples_text == ""`, one warning is logged and there are no errors.
  - In `test_settings_map.py`: `to_pipeline_config` sets `learning.corrections_file` to `<project_root>/learning/corrections.jsonl` (absolute).

- [ ] **Step 2: Run the tests and check they fail**
  Run: `python -m unittest tests.test_learning.test_examples tests.test_fixes tests.test_webapp.test_settings_map -v`
  Expected: the new tests fail

- [ ] **Step 3: Implement `learning/examples.py`.** Put the examples in the *user* message, after the INPUT block and before `## OUTPUT FORMAT`. The system prompt stays the same because it is prompt-cached (`_CACHED_SYSTEM`). Open the section with one line: `"Reviewers made these decisions on similar companies. Use them as guidance on where the line falls; they are not rules."`

- [ ] **Step 4: Wire it in.** In the orchestrator, read the corrections once per run when `learning.examples_enabled` is true and compute `examples_text` while gathering, so fresh and resumed runs send the same prompt. Pass `examples_text` through `_classify_online` and the batch request. Add the `Reviewer Examples` column to the Full Detail sheet and the Legend in `data/writer.py`. In the web app, call `collect` and then `write_jsonl` before starting or resuming a run, so the file is current. In `tests/reference/check.py`, set `learning.examples_enabled = False` unless `--with-examples` is passed.

- [ ] **Step 5: Run the full suite**
  Run: `python -m unittest discover tests`
  Expected: all pass

- [ ] **Step 6: Commit**
  ```bash
  git add learning/examples.py agents/ pipeline/ data/writer.py webapp/ tests/ config.template.json README.md
  git commit -m "Show the classifier relevant past reviewer decisions (off by default)"
  ```

### Task 4: Reference-set candidates

**Files:**
- Create: `learning/candidates.py`
- Test: `tests/test_learning/test_candidates.py`

**Interfaces:**
- Consumes: `Correction`, `read_jsonl` (Task 1), `tests.reference.check.load_expected`.
- Produces: `candidates(corrections: List[Correction], existing: List[Dict[str, str]]) -> pandas.DataFrame` with columns `company_name, expected_verdict, case_type, note, source_run, pipeline_verdict`. CLI: `python -m learning.candidates --out tests/reference/candidates.xlsx`.

- [ ] **Step 1: Write the failing tests**
  - `test_changed_become_borderline`: a changed correction gives `case_type == "borderline"` and `expected_verdict == reviewer_verdict`.
  - `test_confirmed_non_clear_become_certain`: a confirmed Escalate or Contested correction with a note gives `case_type == "certain"`. A confirmed Clear correction is left out.
  - `test_existing_reference_companies_skipped`: a company already in `existing` (matched by `company_key` on name) is left out.

- [ ] **Step 2: Run the tests and check they fail**
  Run: `python -m unittest tests.test_learning.test_candidates -v`

- [ ] **Step 3: Implement.** The CLI writes a separate `candidates.xlsx` and prints `"Review these and copy the ones you agree with into companies.xlsx."` It never edits `companies.xlsx`.

- [ ] **Step 4: Run the full suite and commit**
  Run: `python -m unittest discover tests`. Expected: all pass.
  ```bash
  git add learning/candidates.py tests/test_learning/test_candidates.py
  git commit -m "Suggest reference-set additions from reviewer corrections"
  ```

### Task 5: Live check (costs money; needs API keys and real decisions)

- [ ] `python -m learning.corrections`. Confirm the count matches the decisions made in the web app.
- [ ] `python -m tests.reference.check` and `python -m tests.reference.check --with-examples`. Both must pass. Record both summary lines and the model in the table below.
- [ ] Re-run one past web app run that had overrides, with examples on. Compare its agreement in `python -m learning.agreement` with the original. Write down the result here. Fewer than about 30 corrections is too few to judge; say so rather than drawing a conclusion.

| Date | Model | Examples off | Examples on | Corrections available |
|---|---|---|---|---|
| | | | | |

---

# Phases 2–6: outlines

Each of these gets its own `docs/superpowers/plans/YYYY-MM-DD-<name>.md` before work starts. The open questions are what that plan has to settle first.

## Phase 2: Company profiles

**Adds:** per company: `deep_tech_subdomain` (from the CPC mapping in `lib/epo_patent/config/deeptech_mapping.json`, with the LLM choosing when there are no patents), `trl` (1–9 with a one-line justification), `commercial_stage` (research / prototype / pilot / revenue / scaling) and `ip_strength` (0–100 from patent count, filing recency, jurisdictions and applicant-vs-licensee).
**Likely files:** a new `pipeline/profile.py` (IP strength is computed in code, not by the LLM), new fields in the classifier JSON schema (`agents/classifier_agent.py`, `validate_classification_result`), a new "Profiles" sheet in `data/writer.py`, and columns in the web app table and detail view.
**Open questions:** whether to profile general tech companies too (recommend yes for sub-domain, no for TRL). Whether the EPO fetch already returns filing dates and jurisdictions (`lib/epo_patent/processors/patent_fetcher.py`), or needs a second request. Whether funding and founder fields from the `sg-ai-research` skill belong here or in a later "deep profile" option that costs more.
**Exit:** every deep tech row has the four fields, and the reference companies' sub-domains match a hand-labelled list.

## Phase 3: Discovery mode

**Adds:** `python classify.py --discover --cpc G06N10,H01L29 --since 2022`, which searches EPO OPS for applications with Singapore applicants in the deep tech CPC groups. It groups applicants into candidate companies, drops universities and government bodies (A\*STAR, NUS, NTU and others) into a separate "research institutions" list, removes companies already seen in any run, and feeds the rest into the normal pipeline.
**Likely files:** `lib/epo_patent/core/api_client.py` (applicant-country + CPC search query), a new `pipeline/discovery.py`, and a "Discover" entry in the web app setup screen.
**Open questions:** OPS query limits and paging (a 2,000-result cap per query means splitting by CPC group and year). Matching applicant names to UENs (ACRA data or the enrichment agent). Whether to add ACRA new registrations filtered by industry code as a second source, which needs a data access decision.
**Exit:** a discovery run on 3 CPC groups returns a candidate list with fewer than 10% duplicates or institutions, judged by hand.

## Phase 4: Watchlist

**Adds:** a saved list of companies (from any run) that is re-run on a schedule. It produces a "what changed" report: verdict flips, new patents, new web evidence, and confidence moving by more than 15.
**Likely files:** `watchlist/` (store and diff), a `--watchlist` CLI entry point that a scheduler such as Windows Task Scheduler or cron can call, and a web app view.
**Open questions:** cost control (re-enrich only, then reclassify only when the inputs changed). Where the report goes (workbook, email, web app).
**Exit:** two runs a week apart produce a diff report with no false "changed" lines caused by run-to-run LLM variation (use the reference check's variation data to set the threshold).

## Phase 5: Ecosystem view

**Adds:** a dashboard across all runs: counts by sub-domain × TRL × stage, a map of where companies cluster, empty cells ("no advanced materials past TRL 6"), and trends over time once Phase 4 exists.
**Depends on:** Phase 2 (without profile fields there is nothing to group by except the verdict).
**Likely files:** `learning/` or a new `insights/` aggregator plus a web app page. Load the `dataviz` skill before building it.
**Exit:** the view loads from every completed run and matches the counts in the workbooks.

## Phase 6: Swappable rubrics

**Adds:** the criteria move from `_SYSTEM_PROMPT` into `rubrics/<name>.json` (criteria, misclassification guards, scoring bands). `rubrics/deep_tech_sg.json` reproduces today's prompt exactly. Runs choose a rubric, and the output names it.
**Likely files:** `agents/classifier_agent.py`, `agents/validator_agent.py`, `pipeline/settings.py`, and a rubric picker in the web app. Each rubric gets its own reference set.
**Open questions:** how much of the self-audit and calibration text is rubric-specific. Whether rubrics should allow more than two outcomes (for example "eligible / ineligible / needs documents").
**Exit:** the default rubric passes the reference check with the same model as before the change. A second rubric runs end to end.
**Note:** if grant evaluators are the main users, bring this forward to run after Phase 1.
