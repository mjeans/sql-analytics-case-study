# Metric definitions

| Metric | Definition | Grain |
|---|---|---|
| 14-day activation | At least one completed service from signup through day 14 | Member |
| 45-day retention | At least one completed service on days 0–14 **and** at least one on days 15–45, inclusive; signup is day 0 | Member |
| Monthly active member | At least one completed service during a calendar month | Member-month |
| Completion rate | Completed events divided by all scheduled events | Site-month |
| Target attainment | Completed services divided by the site's monthly target | Site-month |
| Cohort retention | Active members at month N divided by original signup-cohort size | Cohort-month |
| Support-resolution quartile | Member's average resolution hours ranked across members with tickets | Member |
| Activity anomaly | Completed services at least 25% below the prior three-month average, with three prior months available | Site-month |

## Denominator rules

- Full-history activation and retention denominators include every member in the signup group, not just activated members. A day-20 service alone does not qualify; completed services on days 1 and 20 do.
- The [as-of snapshot](as-of-metrics.md) uses the same event criteria but includes only members who have reached the end of the relevant window in each rate.
- Event completion uses all scheduled events, not only members with completed events.
- Cohort size is fixed at signup and does not shrink when a member becomes inactive.
- Members with no support ticket are excluded from support quartiles and reported separately when needed.
- Months with zero events are materialized through the calendar view so absence is not mistaken for missing data.

## Interpretation

These definitions are operational, not causal. They are written before querying so business logic can be reviewed independently of the code.
