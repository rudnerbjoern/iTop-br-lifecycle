# Audit date windows and boundary cases

The [delivered rules](audit-rules.md) compare optional `AttributeDate`
values to date-time expressions. These are predictions from the predicates,
assuming the database compares a date as midnight and interprets the
formatted strings as timestamps. Confirm coercion and the database session
clock on your installation, particularly for `DATE_FORMAT` comparisons.

## Four independent tests per milestone

- **Outdated** uses `d < NOW()`. Equality fails.
- **In 30 days** uses `d > NOW() AND d < DATE_ADD(NOW(), INTERVAL 30 DAY)`.
  Both endpoints are open. Adding 30 days preserves the time of day.
- **This year** formats the current year with `DATE_FORMAT` and compares
  strictly after January 1 at 00:00:00 and strictly before December 31 at
  23:59:59. No extra future condition applies.
- **Next year** uses the same endpoints for the year obtained with
  `DATE_ADD(NOW(), INTERVAL 1 YEAR)`. It is a calendar year, not 365 rolling days.

## Decision matrix for production devices with a valid link

Use a single populated milestone and evaluate each row independently.
Times are local to the database session. “Past” also predicts the combined
rule when all other dates are empty. A dash means no positive match.

| Evaluation time | Date value | Past | In 30 days | This year | Next year |
| --- | --- | --- | --- | --- | --- |
| 2028-02-01 12:00 | 2027-12-31 | Yes | — | — | — |
| 2028-02-01 12:00 | 2028-01-01 | Yes | — | — | — |
| 2028-02-01 12:00 | 2028-01-31 | Yes | — | Yes | — |
| 2028-02-01 00:00 | 2028-02-01 | — | — | Yes | — |
| 2028-02-01 12:00 | 2028-02-01 | Yes | — | Yes | — |
| 2028-02-01 12:00 | 2028-02-02 | — | Yes | Yes | — |
| 2028-02-01 12:00 | 2028-02-29 | — | Yes | Yes | — |
| 2028-02-01 00:00 | 2028-03-02 | — | — | Yes | — |
| 2028-02-01 12:00 | 2028-03-02 | — | Yes | Yes | — |
| 2028-02-01 12:00 | 2028-03-03 | — | — | Yes | — |
| 2028-12-20 12:00 | 2028-12-31 | — | Yes | Yes | — |
| 2028-12-20 12:00 | 2029-01-01 | — | Yes | — | — |
| 2028-12-20 12:00 | 2029-01-02 | — | Yes | — | Yes |
| 2028-12-20 12:00 | 2029-12-31 | — | — | — | Yes |
| 2029-01-01 12:00 | 2028-12-31 | Yes | — | — | — |
| 2028-02-01 12:00 | NULL | — | — | — | — |

February 2028 has 29 days. March 2 is day 30 and March 3 is day 31.
At noon on February 1 the day-30 midnight precedes the upper bound by
12 hours. At midnight it equals the bound. December 31 midnight lies
inside the year even though its final second is excluded.

## Potential implementation issues to verify

1. A policy granting coverage through the printed date conflicts with
   `< NOW()` after midnight. Day 30 can also change classification during
   the day. For calendar-day reporting use explicit boundaries as in the
   [cookbook](oql-examples.md).
2. An annual plan based on the delivered annual predicates can omit
   January 1. Past dates still appear in the current year. Avoid adding
   annual, rolling and expired totals together.
3. No chronology check prevents an extended date preceding mainstream.
   A past extended date with future mainstream still triggers the OR.
   Multiple past dates can generate several rule hits. Count distinct
   device IDs per class and inspect contradictory inputs separately.

To reproduce, use a test record, set one date relative to the actual
session clock, run the base and rule queries, then compare the paired
IDs. Repeat with a missing date and one other expired milestone to isolate
the OR. Use separate custom reports for different business policies.
