# Inputs
## Observed
1. interactions (date, channel, duration?, quality, who initiated)
2. commitments (open/closed/overdue).

## Subjective
1. perception check-ins (closeness, energy, satisfaction, trust).

# Outputs

1. bond_health_scores (daily): score, state, rationale, suggested_action (id/text).

# Core tables (conceptual, v0)

## people
1. id
2. display_name
3. tier
4. desired_cadence
5. preferred_channels (array)
6. notes? (short)
7. created_at

## interactions (append-only)

1. id
2. person_id
3. date
4. channel
5. quality (1–10)
6. depth (1–5)
7. initiated_by (me|them)
8. context (jsonb)
9. created_at

## perception_checkins

1. id
2. person_id
3. date
4. closeness (1–10)
5. energy (1–10)
6. satisfaction (1–10)
7. trust (1–10)
8. notes?
9. created_at

## commitments

1. id
2. person_id
3. summary
4. due_date
5. importance (low/med/high)
6. status (open|done|cancelled)
7. created_at
8. completed_at?

# Analytic artifacts

## bond_features_daily
(table or materialized view; one row/person/day)

examples: last_contact_gap_days, interactions_30d_count, avg_quality_30d, reciprocity_index_90d, open_commitments, overdue_commitments, perception_closeness_30d, congruence_delta_30d

## bond_health_scores
(append-only outputs)

id, person_id, as_of_date, score (0–100), state (healthy|drifting|strained), rationale (jsonb factors), suggested_action_text?, suggested_action_kind?, created_at

## Why features & scores separate?
Features give a reproducible “ledger” of inputs; scores are the signed verdict for that day. Separation keeps the math explainable and auditable.