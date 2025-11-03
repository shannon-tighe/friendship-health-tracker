# Daily schedule (morning)

Refresh bond_features_daily for all people.

Compute and append bond_health_scores for as_of_date = today.

Pick one person (highest need by policy) and generate one suggested action.

Send push with action text; deep-link to Person Detail.

# On-write recompute (event-driven)

When you log an interaction or complete a commitment: recompute that person’s features/scores immediately (fast path), no subscription needed.

# Push UX rules

Always actionable in under 60 seconds.

“Not helpful” feedback option informs future suggestions.