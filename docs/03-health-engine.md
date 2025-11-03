# IMPORTANT
Needs to be completely reworked. This is just a ChatGPT shot in the dark, probably pretty inaccurate to real-world effective metrics.


# v0 heuristic (simple, explainable)

- Score = 0.6 × Cadence Fit + 0.4 × Quality Trend, clamped 0–100.

Cadence Fit derives from last_contact_gap_days vs desired_cadence with time decay (recent > old).

Quality Trend is rolling avg_quality_30d normalized.

Add in v1 (after perception is live)

Blend in Perception 30d (e.g., +15%) and Reciprocity (+10%), reduce Cadence/Quality weights accordingly.

Track Congruence as an insight, not part of score unless divergence persists (then a small penalty with explicit rationale).

Rationale format (example)

{
  "factors": [
    {"name": "Cadence gap", "weight": 0.40, "direction": "down", "detail": "42 days since last contact; target monthly"},
    {"name": "Quality trend", "weight": 0.35, "direction": "up", "detail": "Avg 8.2/10 over last 30d"},
    {"name": "Perception", "weight": 0.15, "direction": "down", "detail": "Closeness dipped to 5/10"},
    {"name": "Reciprocity", "weight": 0.10, "direction": "down", "detail": "You initiated 90% of last 10 contacts"}
  ]
}


One-best-action policy (rule first)

Choose from ranked templates: low-energy check-in, schedule time, close overdue commitment, share relevant memory/article, express appreciation.

Selection logic considers: cadence gap, preferred channel, reciprocity skew, open/overdue commitments, perception energy.

After completion, recompute and only then offer the next action on demand.