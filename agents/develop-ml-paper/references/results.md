# Analyze the batch and revise the claims

1. Account for all planned runs. Check split overlap, duplicates, missingness, denominators, unequal budgets, selection bias and data leakage. Distinguish a legitimate task failure from measurement failure. Preserve exclusions with reasons. If validity is compromised, mark the affected evidence and narrow or withdraw claims immediately.
2. Generate tables, figure data, plots and repeated numbers from versioned analysis code when possible. Record inputs, command and analysis revision for each output. Recompute a representative result independently from raw data. Check plotted direction, axis units, legend and caption in rendered output. If only summaries are available, attribute them and record what cannot be checked.
3. Report effect sizes and uncertainty appropriate to the sampling design. Respect pairing, nesting, multiple comparisons and dependence. State whether variation is over tasks, seeds, data splits or something else. Never infer equivalence from a nonsignificant difference. Check for shifts in denominators and whether gains reflect quality, early termination, selection or a different budget.
4. Separate observation, interpretation, rival explanation and the test that would separate them. Update the claim record. Distinguish measured performance, causal mechanism, generalization and conjecture. Evidence for one need not establish another.
5. Trace the change through all dependent numbers, captions, prose, title and abstract. Rebuild stale outputs or visibly mark them pending. Patch affected passages, preserve unrelated edits, and avoid churning prose for every seed. Retain negative results in the record and report material counterevidence in the paper.
6. Rank plausible next tests by how much realistic outcomes would change the scientific conclusion relative to cost. For the leading test, give the sentence justified by each plausible outcome. Run it if the task and budget cover it. Otherwise, leave a concrete proposal.

Use this record for each consequential claim.

    C__ | open / supported within scope / mixed / contradicted / stale
    Exact defensible sentence and kind of inference
    Scope and assumptions | models, data, budget, conditions
    Evidence | E__ and run IDs → analysis command → table cell or figure
    Counterevidence | strongest rival | verification status
    Stronger sentence still unearned | decisive test
    Draft locations | last material change

For example, if a coding agent uses fewer tokens per assigned task but resolves fewer tasks, calculate total tokens across all attempts divided by total resolutions for each method. Report both quality and cost. Inspect stopping behavior. Reserve any claim of preserved quality for an adequate comparison against a justified margin.

For an existing record, update only changed entries. When an outcome is discovered after looking at many variants on the same split, identify the selection process and restrict confirmatory language. Distinguish a missing or invalid measurement from a model that failed the assigned task. If only a summary is available, identify the strongest conclusion supported by that summary and the next check requiring raw outcomes.

In a results paragraph, put the exact scoped finding first. Include the decisive contrast, its magnitude and uncertainty where available, the unresolved alternative and the next question. Avoid restating the full table.
