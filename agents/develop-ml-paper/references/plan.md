# Design a comparison that can change the paper

Write a concise research question, the strongest existing approach and its unresolved limitation. Explain the proposed operation and the intuition behind it. Identify which parts are hypotheses. Compare the nearest prior work using primary sources. Check each attribution and record its stable link and precise location. Mark novelty as open until checked.

Sketch the main table with empty cells, units, denominators, baseline rows and budget. Draft the question each figure should answer. State the different conclusions favorable, null and adverse results would warrant. Identify one inference that even an ideal table would leave unsupported. Choose an ablation, control or analysis that could distinguish the two most plausible explanations.

For partially completed projects, reconstruct the executed design first. Label reconstructed rationale as retrospective. Never backdate an analysis plan.

## Before a meaningful comparison

Record the following compact entry before inspecting its outcomes. Group related seeds or a sweep under one plan.

    E__ | date | planned, exploratory or retrospective | linked C__
    Question, hypothesis, strongest rival and falsifying observation
    Intervention, comparator, controlled variables and fair tuning budget
    Split, independent unit, repetitions, metrics, denominators and aggregation
    Uncertainty method, practical effect threshold and decision criterion
    Checkpoint choice, stopping, exclusions, resource ceiling and planned analyses

Distinguish development, model selection and final evaluation. Record amendments and any use of held-out outcomes to guide design. Treat findings discovered during exploration as exploratory until tested appropriately on independent evidence.

## Choose the next test

Rank experiments by the scientific consequence of realistic outcomes, their ability to discriminate among live explanations, and cost. For each promising option, draft the sentence each outcome would justify. Prefer a cheap check that could invalidate the headline over a sweep that only refines the third decimal. Avoid invented numerical probabilities.

For example, if a fine-tuning method also changes the number of training tokens, compare against an equal-token baseline. A gain that disappears under that control changes the paper from a claim about the update rule to a possible budget effect. State which other confounders remain.

For theory-dependent claims, isolate the assumptions and the precise proposition. Distinguish proof, simulation and intuition. Identify what the experiment can actually test.
