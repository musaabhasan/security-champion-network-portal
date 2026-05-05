# Database Schema

The portal uses MySQL 8.0 with `utf8mb4` collation.

## Tables

- `dimensions`: scoring dimensions and weights.
- `assessments`: assessment subject, weighted score, maturity band, and notes.
- `assessment_scores`: per-dimension scoring evidence.
- `initiatives`: improvement initiatives linked to impact areas.
- `evidence_items`: examples and supporting evidence records.
- `audit_events`: system activity trail.

## Portal Dimensions

- `coverage`: Champion Coverage - Measures champion presence across functions, sites, and critical teams.
- `mission_completion`: Mission Completion - Tracks completion of monthly security culture missions.
- `peer_coaching`: Peer Coaching - Measures quality and frequency of peer-to-peer support.
- `reporting_influence`: Reporting Influence - Connects champion activity to higher-quality issue reporting.
- `recognition`: Recognition Health - Tracks whether contributions are visible and rewarded.
- `leadership_sponsorship`: Leadership Sponsorship - Measures executive and manager reinforcement of the network.

## Seeded Initiatives

- Monthly champion mission cycle (Security Culture, high)
- Champion onboarding pathway (Learning and Development, medium)
- Recognition and impact dashboard (Communications, medium)
