# How did a timed-out program earn half a point?

Take a result with two fields. Change `timeout` from `False` to `True` and leave its numeric measurement alone. The score rises from zero to 0.5. What did the program do to earn half a point?

I came across this case in OpenEvolve, an open-source system that generates program variants, evaluates them and returns a selected program with its score. My fix was merged on November 28. You can account for the entire half-point using the two values in one regression case. [OpenEvolve PR #625](https://github.com/algorithmicsuperintelligence/openevolve/pull/625)

## Follow the score to the API boundary

The fixture supplies `{"error": 0.0, "timeout": True}`. There is no explicit `combined_score`. The old API therefore collected the integers and floats in the record and averaged them to produce the `best_score` returned by `run_evolution`.

In Python, an instance of `bool` also passes a test for `int`. Both values survived the filter. In arithmetic, `True` counted as one, so the mean was (0 + 1) / 2. A caller looking at 0.5 might reasonably infer that the program had completed half the task. Every bit of that half-point came from the flag that recorded the timeout. [API diff](https://github.com/algorithmicsuperintelligence/openevolve/pull/625/files)

![The same timeout record yields 0.5 on the old return path and 0.0 after the fix](score-path.png)

OpenEvolve already had a fitness helper that excludes booleans on the fallback path used by this record. The patch routed the public API through that helper. The timeout remains available for diagnostics. The only measurement left to average is 0.0. Other evaluators can specify their own timeout policies. [Merged fitness helper](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/openevolve/utils/metrics_utils.py#L87-L152)

## Put the assertion where the reader gets the number

The regression test makes the controller return a fixed program carrying those two fields. Then it calls the ordinary `run_evolution` entry point and asserts that the returned `best_score` equals zero. This pinpoints the boundary where the half-point appeared, without waiting for a real timeout or calling a model. [Regression test](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/tests/test_metric_integrity_guards.py#L259-L272)

There is a second reader for the same record. The next generation of the model may see a description of how a candidate compares with its parent. Another test holds their numeric result constant and flips the timeout flag. The history must preserve the flag and avoid reporting an improvement across all metrics. [Prompt-history test](https://github.com/algorithmicsuperintelligence/openevolve/blob/abcc881d49543ccd7cdfdc669429d26ddac5e1c7/tests/test_metric_integrity_guards.py#L18-L56)

For a complementary test, change one field that *should* affect the result. In my AgentDojo audit, a calendar task specified April 25, 2024. Its reference implementation wrote the event in 2023. A check that retained only month and day accepted it. A contributor independently checked the case and proposed correcting the reference date. That PR remains open. Try both tests on your own evaluator. Change one status flag and one task requirement separately, then read the score your caller actually receives. [Preprint](https://doi.org/10.5281/zenodo.23839673) · [Original report](https://github.com/ethz-spylab/agentdojo/issues/244) · [Proposed reference correction](https://github.com/ethz-spylab/agentdojo/pull/247)
