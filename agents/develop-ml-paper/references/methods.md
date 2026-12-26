# Implement and report the actual method

Write Methods while the details are available. Distinguish the intended algorithm from the implementation used in each reported run. Capture the command, code revision plus local changes, resolved configuration, model and data versions, splits, dependencies, seeds, hardware, compute, status and artifact pointers. Prefer logging in the experiment runner. For LLM systems, record prompts, tool versions, decoding, context and retry limits, stopping rules, evaluator, token accounting and treatment of timeouts.

Trace a small example through the executed path. Check notation, shapes, masks, loss reductions, normalization, sampling, checkpoint choice and evaluation against the equations as applicable. Record discrepancies, identify affected runs and reconcile Methods with each executed version. Avoid describing the current source tree as the implementation of older runs without verification.

Record the intervention and comparator in the same terms. For fine-tuning, check sampling and data filtering, split boundaries, frozen parameters, objective, padding and label masks, sequence packing, optimizer, effective batch, schedule and checkpoint selection. A token mean and a mean of sequence means can give different weights. Check the executed reduction on unequal lengths.

Draft the core method from a baseline-to-intervention comparison. Specify inputs, dimensions, learned and fixed components, the operation that changes, and the output. State the motivation separately. Move the full configuration to the appendix. Reconcile mathematical notation, pseudocode and the implementation line by line where the inference depends on them.

When an old revision is unavailable, identify the statement that cannot be verified. If a mismatch affects the reported method or comparison, mark dependent results pending and record which runs require inspection. Preserve the previous version in the research record.
