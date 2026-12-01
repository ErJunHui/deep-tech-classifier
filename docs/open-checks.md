# Open Checks

Work that is built and tested offline but still needs a live run with API keys, plus a few open items. Moved here from `NEXT_STEPS.md` on 2026-12-01; that file's history is in git.

## Rule for model names

No model name appears anywhere outside `pipeline/models.py`, `config.template.json`, the tests and the docs. The frontend gets model IDs from `GET /api/setup`. To add a model, see "Adding a new model" in the README.

## Models (live checks)

So far one live run: `claude-haiku-5-5`, 2026-11-12, both pinned and resolved from `"tier": "fast"`.

- [ ] Run the `balanced` and `best` tiers. This also confirms the Sonnet 5.5 and Opus 5.5 profiles, which were written from the API reference and have never run against the live API.
- [ ] Interrupt a run and `--resume` it, to confirm the recorded model is reused.
- [ ] Run at least one tier on Gemini and OpenAI, if those providers will be used.
- [ ] Confirm Gemini responses carry the concrete version in `model_version`, and that it is the same for search and non-search calls. If it differs between the two, the mid-run change check would stop a run wrongly.

Open questions:

- Whether the Anthropic `/v1/models` response reports batch support. `capabilities` is a nested dict (`m.capabilities["..."]["supported"]`), not an object. If there is no batch flag, keep it in the profile.
- Whether newer OpenAI models need a different token-limit parameter and restrict `temperature`, and what replaces `gpt-4o-search-preview`. The replacement may be a different API rather than a new model name, which would be a code change in `OpenAIProvider`.

## Reference set

- [ ] Review the 20 companies in `tests/reference/companies.xlsx` and their expected verdicts. They are a first proposal and should reflect your own reading of the criteria.
- [ ] Run `python -m tests.reference.check --runs 3` on each Anthropic tier and commit `tests/reference/last_validated.json`. Until then every run prints the "not validated" warning.

## Web app (live check)

The web app is built and its tests pass, but it has not been run with real API calls. Needs API keys in `.env`.

- [ ] With `DTC_PIPELINE_CMD` unset, start `python serve.py`, upload `tests/reference/companies.xlsx`, and run it twice on the `fast` tier: once in batch mode and once sequentially.
  - [ ] Both runs complete.
  - [ ] Each company's current step appears while the run is going.
  - [ ] Stop and Resume work partway through the sequential run.
  - [ ] The model shown at the top of the run matches "Model Reported by API" on the downloaded workbook's Overview sheet.
- [ ] Compare the cost estimate shown before the batch run with the run's actual cost. If they differ by more than 2×, adjust the constants in `webapp/estimate.py` from the Full Detail token columns and re-run `python -m unittest tests.test_webapp.test_estimate`.
- [ ] Confirm the command line is unchanged: `python classify.py --input tests/reference/companies.xlsx` writes no `progress.jsonl`, and its workbook has no reviewer columns.

## Pipeline speed-up (live measurements)

From `docs/superpowers/plans/2026-11-16-pipeline-speedup.md`; both need live model and EPO keys.

- [ ] Task 8, Steps 4–7: the measured runs (small and 50 companies) and the accuracy check. `CLASSIFY_DIRECT_SECS` in the run estimate stays an assumption until then.
- [ ] Task 6 (deferred: patent details from the EPO search response): Step 1 needs `EPO_KEY` / `EPO_SECRET` to capture a real response before anything is built.

## Other open items

- [ ] The server sends the files in `web/` without a `Cache-Control` header, so after an update a browser can keep running the old JavaScript.
