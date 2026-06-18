Context: I already had you rewrite optimize_ordinal_thresholds_io to use the Lin & Li (2006) DP
algorithm instead of the cumulative-sum shortcut. That DP version is confirmed mathematically optimal
for total ordinal loss (absolute/squared), but when I ran it, the resulting classification_report
(precision/recall/F1 per class) was WORSE than the original shortcut version, not better.

This likely means: minimizing total ordinal distance (what the DP optimizes) is not the same objective
as what classification_report measures, and the DP thresholds may be sacrificing a smaller/minority
class's predictions entirely to reduce average distance elsewhere. I need to confirm this rather than
assume it.

Now locate optimize_ordinal_thresholds_f1 (below optimize_ordinal_thresholds_io in this file). I have
not yet tested it. Please do the following:

1. Check whether the imported function in this file is sklearn.metrics.f1_score or fbeta_score.
   f1_score does NOT accept a `beta` keyword — only fbeta_score does. If the current call is
   f1_score(..., beta=beta, ...), fix the import/call to use
   fbeta_score(y_true, y_pred, average="macro", beta=beta, zero_division=0). Add a one-line test
   confirming it runs with beta != 1.0.

2. Add an objective_metric parameter (values: "qwk", "wmae", "fbeta", default "qwk") so the
   differential_evolution objective can switch between:
   - negative Quadratic Weighted Kappa (QWK)
   - negative weighted MAE (mean absolute ordinal distance between true and predicted class)
   - macro-Fbeta (existing behavior, kept for backward compatibility)
   Keep the existing recall_weight_high_risk penalty working identically under all three.

3. Critical diagnostic — run this on the same held-out test set, using the same scores/y_true for
   all three threshold methods:
   a. original shortcut IO thresholds (the pre-DP version)
   b. new DP-based IO thresholds
   c. new f1-optimized thresholds, separately for each of "qwk", "wmae", and "fbeta"
   For each of these five threshold sets, print: the full classification_report, the predicted
   class distribution (counts per class) so we can see if any class is being collapsed/ignored,
   and the total ordinal absolute loss. Lay these out side by side so I can see directly whether
   any method recovers the classes the DP version lost, and whether QWK/fbeta optimization gets
   closer to the original shortcut's classification_report than the DP version did.

4. Return the optimized thresholds and final objective value for each objective_metric option,
   so I can compare them on equal footing.

5. Add a comment noting: if QWK/Fbeta-optimized thresholds still underperform the original shortcut
   on classification_report, that's evidence the bottleneck is the underlying score
   (ordinal_expected_score from the softmax classifier) rather than the threshold search itself —
   don't try to fix this by further tweaking the threshold algorithm if that pattern shows up.

Edit the file in place. Show me a diff/summary, and don't touch optimize_ordinal_thresholds_io further
in this step — only read its output for the comparison in point 3.
