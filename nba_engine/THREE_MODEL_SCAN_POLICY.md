# NBA three-model scan policy (2026-12-13)

User requires all three models to be attempted for every NBA scan. This policy records the newly built offline research package, not a deployment or performance promotion. Do not change Tennis/NFL model registrations.

| Role | Exact runner model ID |
|---|---|
| Provisional lead candidate: NBA Unified V3 | joint_v3_candidate |
| Challenger 1: NBA Rate V0.5+ | rate_v0_5_challenger |
| Challenger 2: NBA Empirical Form V1 | empirical_form_challenger |

Offline artifact: `NBA_Unified_V3_Three_Model_Research.zip`, generated in the Dec 13 ChatGPT conversation. SHA256 `78c1e497f0db405536169373aeb15d5227db414462a318331ebaacbde2e58753`. Engine SHA256 `ca15cf7f458516f0354cab0c24d88b1be40e509d14e46c9448b0d5b1984b5824`. This policy does not embed the executable archive. Recover the artifact before execution; do not substitute the legacy core module and call it V3.

Execution: `python engine.py verified_inputs.json --out forecasts.json --iterations 100000 --seed 42`. Manual verified pregame inputs only. A smaller smoke test completed 10,000 trials for each model on synthetic data; nine technical tests passed. Initial 100,000-trial run timed out. Report actual completed trials, not requested trials. No historical or prospective validation yet. Earlier fitted Ensemble v0.3 runtime was not recovered; Empirical Form V1 is a new challenger, not that runtime.

Always report all three exact model outputs on the same slate, winner/side, line and probability, historical exact-line sample counts, disagreement and freshness. Abstain when required inputs or the executable are unavailable. Show partial average as N/3. Never fill missing scores, treat market prices as independent model scores, or report an uncalibrated mean as validated. Single stats and PRA only. Freeze pregame inputs/outputs and grade exact outcomes; no promotion without independent chronological paired holdout of at least 200 games and paired Brier/log-loss confidence intervals excluding harm, plus prop validation. The existing NBA designation remains RESEARCH_CANDIDATE_NOT_CHAMPION.
