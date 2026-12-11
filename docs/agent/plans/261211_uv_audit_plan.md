# Plan: resolve `uv audit` vulnerabilities

Source: `uv audit` run 2026-12-11 on branch `uv-audit`.
Status: implemented 2026-12-11.

## Findings
24 known vulnerabilities in 5 packages. All are **transitive** dependencies; every one
has a fixed release that the current `pyproject.toml` constraints already allow.

| Package | Locked | Fixed in | Count | Pulled in by |
|---|---|---|---|---|
| aiohttp | 3.14.3 | 3.14.4 | 17 | twilio (+ aiohttp-retry) |
| certifi | 2026.7.22 | 2026.10.18 | 1 | requests, opensearch-py |
| multidict | 6.8.0 | 6.9.1 | 1 | aiohttp, yarl |
| pyjwt | 2.14.0 | 2.15.0 | 2 | twilio, msal |
| urllib3 | 2.7.0 | 2.8.0 | 3 | requests, botocore, docker, opensearch-py |

Notable for monmon:
- `certifi` PYSEC-2026-4320 (compromised emSign CA roots) affects every HTTPS call the
  web tests and notification clients make. Highest practical priority.
- `urllib3` PYSEC-2026-4175 (HTTPS proxy TLS config ignored) is relevant if monmon runs
  behind a proxy.
- `aiohttp` advisories are mostly server-side; monmon only uses it indirectly through the
  twilio client, so exposure is low, but the fix is free.
- monmon imports `urllib3` directly only for `urllib3.exceptions.InsecureRequestWarning`
  (`locallib/http_client.py:72`, `tests/unit/test_http_client.py:23`). That API is stable
  in 2.8.0.

## Decisions
- Fix by upgrading the lockfile only. No `pyproject.toml` changes: adding floor
  constraints for transitive packages would add maintenance without benefit, since
  the lockfile is what gets installed.
- Keep `multidict` on 6.x (`6.9.1`). An unconstrained upgrade jumps to `7.2.1`, a major
  version, which is not needed for the fix. aiohttp 3.14.5 resolves fine with 6.9.1.
- Upgrade only the affected packages (plus `yarl`, which moves with aiohttp), not a full
  `uv lock --upgrade`, to keep the change small and reviewable.

## Steps
1. Upgrade the targeted packages in `uv.lock`:
   ```
   uv lock \
     --upgrade-package aiohttp \
     --upgrade-package certifi \
     --upgrade-package "multidict<7" \
     --upgrade-package yarl \
     --upgrade-package pyjwt \
     --upgrade-package urllib3
   ```
   Expected result (confirmed with `--dry-run`):
   - aiohttp 3.14.3 -> 3.14.5
   - certifi 2026.7.22 -> 2026.11.20
   - multidict 6.8.0 -> 6.9.1
   - yarl 1.24.5 -> 1.25.1
   - pyjwt 2.14.0 -> 2.15.1
   - urllib3 2.7.0 -> 2.8.0
2. `uv sync` to install the new lock.
3. Verify:
   - `uv audit` reports 0 vulnerabilities.
   - `uv run pytest -m unit`
   - `uv run mypy`
   - `uv run ruff check`
   - Smoke test: run one html test and one twilio/notification path against a dev config
     (twilio uses aiohttp/pyjwt; html tests use requests/urllib3/certifi).
4. Commit:
   ```
   fix: update dependencies to resolve security advisories

   - aiohttp 3.14.5, certifi 2026.11.20, multidict 6.9.1, pyjwt 2.15.1, urllib3 2.8.0
   - resolves 24 advisories reported by uv audit
   ```

## Fallback
- If any test fails after the upgrade, upgrade the packages one at a time to isolate the
  cause. `certifi` and `urllib3` should be kept even if another package has to be held back.

## Follow-up (optional)
- Add `uv audit` to CI or a pre-release checklist so new advisories are caught early.
  It is still experimental in uv, so don't fail builds on it yet.
- Separately consider moving `multidict` to 7.x in a routine dependency refresh.

## Implementation summary (2026-12-11)
- Ran the step 1 `uv lock` command; the versions matched the dry run exactly. Only `uv.lock` changed.
- `uv audit`: 0 known vulnerabilities (was 24).
- `uv run pytest -m unit`: 624 passed. `mypy`: no issues. `ruff check`: clean.
- Note: plain `uv sync` removes the `dev`/`test` groups; use `uv sync --all-groups`.
- Not done: the manual html and twilio smoke test (needs a dev config/environment).
