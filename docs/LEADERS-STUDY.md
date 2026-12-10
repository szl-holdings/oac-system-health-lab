# LEADERS-STUDY: oac-system-health-lab (tranche t14, 2026-12-10)

Status: PROPOSE-ONLY research card. This file is a study proposal, not an approved plan and not an implementation. Nothing here authorizes any change to this repository. Merge or close is an owner decision. Scope: public-surface study (GitHub + published standards). Detection rule: every technique carries a source + an applicability test. Unverifiable claims are marked unverified and are not adopted.

## Repository under study (measured 2026-12-10)

oac-system-health-lab: GitHub backing repo (WIRED 2026-12-08) for the SZLHOLDINGS/oac-system-health-lab Space, with substantive verification machinery: verify_live.py, verify_release.py, tests, release.json + release_v2.json receipt artifacts, publish_space.py. Self-labels (verbatim, requester-supplied from the README): "Operational GitHub-side source mirror of the Hugging Face Space [SZLHOLDINGS/oac-system-health-lab], wired by the estate wiring lap on 2026-12-08. This repo carries the Space frontend, backend and Dockerfile so the app builds and runs from GitHub, aligned with the live Space." (first 420 of 14486 chars, truncation disclosed). No docs/ existed at qualification time (fresh raw root listing 2026-12-10: LICENSE, README.md, app.py, artifacts, assets, holo, index.html, publish_space.py, release.json, release_v2.json, tests, verify_live.py, verify_release.py); no study of any name existed; 0 open PRs (raw: {"result":[]}).

## Domain leaders (system-health observability / verified releases)

L1. Multi-layer LLM observability with OTel trace IDs. Source: estate round-2 leader pack, Cluster E (arXiv 2604.26152; MLflow 2026 pipelines; OTel-for-LLM observability articles). Absorb candidate: a layered health schema (calibration layer -> generation-eval layer -> infra-trace layer), each layer receipted, OTel trace IDs where applicable. Test: backward-compatible with existing mesh/lanelogs readers - no reader breakage.
L2. SRE error-budget burn-rate semantics (OUTSIDE-PACK SOURCE, flagged per doctrine: Google SRE practice, public methodology). Absorb candidate: health verdicts derived from measured burn rates rather than binary up/down. Test: every health verdict MEASURED, never asserted; burn-rate constants printed in receipts.
W1. (watch only) Space-side live health beyond release verification: verify_live.py behavior against the live Space was not executed by this study; watch item, owner-gated.

## UNAPPROVED absorb candidates (none approved by this card)

A1. Layered receipted health schema (L1). A2. Burn-rate-derived verdicts with printed constants (L2, outside-pack flagged). A3. (watch) live-Space verification runs.

## Honest gaps

Release.json/release_v2.json contents were not re-verified by this study; the verify_live/verify_release pass/fail claims are repo-claimed at scan time. Burn-rate thresholds would be new constants, disclosed not hidden, if ever adopted. Energy/carbon: UNAVAILABLE (not measured). This study is UNSIGNED and is not an authorization artifact, not a merge approval. Observations are same-day and can drift; re-verify before any use.

## Doctrine preserves

Fail-closed stays the default. MEASURED-only claims; health never asserted. NO_RANKING. Research pilot only; this card creates no obligation and no deadline.
