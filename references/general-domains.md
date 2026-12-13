# Cross-Domain 4-Column Method

Anchor "make it more professional" to a specific person making a specific judgment. Find 4–8 frontline practitioner terms for that judgment.
One term per row. Drop any term that creates no observable difference; fill gaps through verification.

## 4-Column Worksheet

| Target Metric (Plain Language) | Frontline Domain Term | Checkable Parameter | Common Anti-Pattern |
|---|---|---|---|
| Who needs to change what outcome | How practitioners name this stage | Subject, condition, unit, threshold, evidence | What makes numbers look good while defeating the goal |
| Original complaint & desired change | Exact term + one-line definition | Which sample is used, who reviews it | Construct one sample that ought to fail |

## How to Find Terms

1. Map inputs, processing, outputs, and users to pinpoint where the complaint occurs.
2. Check approved workflows, industry standards, original instructions, and real forms first—verify version and jurisdiction.
3. Look for terms covering quality, efficiency, boundaries, and failure modes. Do not force all four mechanically.
4. Explain the term back to the non-specialist using a real example. If the explanation changes their intent, swap the term.
5. For uncertain or high-risk judgments, preserve source citations, applicability limits, and professional review requirements.
6. When no industry-standard threshold exists, derive a proposal from historical distribution, passing samples, or user preference.

## Example 1 · "The weekly automated numbers are always wrong"

| Target Metric | Frontline Domain Term | Checkable Parameter | Common Anti-Pattern |
|---|---|---|---|
| Count orders accurately | Statistical granularity | Specify one row per order; multi-item orders count once | Counting line items as orders |
| Don't miss weekends | Time window | Business timezone, Monday 00:00 inclusive to next Monday exclusive; test boundary | Including midnight in both weeks |
| Handle refunds cleanly | Net revenue basis | Define refund attribution period; back-calculate partial refunds per order | Mixing order date with settlement date |
| Reruns don't double-count | Incremental deduplication | Run the same batch twice; compare business keys and totals | Deduplicating only on full-row hash |
| Spot anomalies | Reconciliation variance | List missing, duplicate, and amount mismatches by channel | Checking only the grand total |

Ask first: "Should a refund be attributed back to the original order week or recorded in the refund week?" The answer decides whether historical reports are restated.

## Example 2 · "People read the articles, why is nobody inquiring?"

| Target Metric | Frontline Domain Term | Checkable Parameter | Common Anti-Pattern |
|---|---|---|---|
| Right readers | Target audience fit | Sample inquirer roles and needs; mark unknowns | Treating pageviews as buying intent |
| Value is clear | Value proposition | Ask target readers to restate who benefits and what outcome they get | Vague generic promises |
| Easy to act | Call to action (CTA) | Trace from article body to inquiry form; record drop-off steps | Multiple conflicting CTAs |
| Know where leads come from | Channel attribution | Specify attribution window and repeat-visit rules; retain unknown sources | Crediting everything to the last post |
| Inquiries are qualified | Qualified lead rate | Deduplicated qualified leads divided by deduplicated total leads (mark N/A if denominator is 0) | Removing junk leads before computing |

Confirm first whether the goal is more total inquiries or a higher qualification rate. Observational data only supports judgments within that scope.

## Example 3 · "This storage box lid always closes crooked"

| Target Metric | Frontline Domain Term | Checkable Parameter | Common Anti-Pattern |
|---|---|---|---|
| Aligned left and right | Datum surface | Measure gaps on both sides from the same locating datum in millimeters | Switching measurement starting points |
| Fits across batches | Tolerance stack-up | Check extreme combinations per approved drawing; trial-fit across batches | Testing only one matched pair |
| Closes flat | Warpage | Measure max deviation under identical environment and support | Pressing flat by hand before measuring |
| Stays usable over time | Cycle durability | Agree on open/close cycles and re-measurement points; compare gap drift | Passing after a single close |
| Trustworthy measurements | Repeatability | Re-seat and re-measure the same part; report full reading range | Reporting only the best reading |

Keep both passing and failing samples as boundary references. Without drawings, deliver a measurement plan first—never invent tolerances.

## Hand Back to Main Protocol

- Pick the 2–3 items from the 4-column sheet that most affect direction and frame them as everyday choices.
- Move remaining known conditions into the acceptance checklist, noting parameter basis and unverified items.
- Use the anti-patterns to build negative test cases. If a negative case still passes, tighten the criteria before delivery.
