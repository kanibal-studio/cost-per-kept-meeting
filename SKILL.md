---
name: cost-per-kept-meeting
description: Rank B2B lead-generation sources from CSV data by cost per kept qualified meeting instead of cost per lead. Flags small samples and reports warnings from the supplied data only. Use when comparing lead channels or vendors using booked, kept, and qualified meeting counts. Do not use to invent missing costs, claim overall profitability, or call external services.
license: MIT
compatibility: Requires Python 3.9+ (standard library only, no network access).
triggers:
  - "rank lead sources by cost per kept meeting"
  - "compare B2B lead channels from CSV"
  - "audit cost per qualified meeting vs cost per lead"
---

# Cost per kept qualified meeting (`cost-per-kept-meeting`)

Compare B2B lead-generation channels or vendors from a supplied CSV file using the **cost per kept qualified meeting** rather than raw cost per lead. A low cost per meeting does not establish sales, margin, or overall profitability.

## When to use

Trigger this skill when the user asks to:
- Rank two or more B2B lead sources or vendors from CSV costs and meeting counts.
- Contrast cost per lead against cost per booked, kept, and qualified kept meeting.
- Flag channels with small meeting samples (`--min-meetings N`).

## Procedure

1. Verify the supplied CSV matches the columns shown in `examples/sources.csv` (`source,period,cost_media,cost_data,cost_tools,cost_human_time,cost_other,leads,meetings_booked,meetings_kept,meetings_qualified_kept,deals_closed,gross_margin`). Never fabricate missing cost lines or meeting counts.
2. Run the helper directly against the supplied CSV file (or `-` for standard input):
   ```sh
   python cost_per_kept_meeting.py examples/sources.csv
   python cost_per_kept_meeting.py path/to/sources.csv --json --min-meetings 10
   python cost_per_kept_meeting.py path/to/sources.csv --lang fr
   ```
   (Or `cost-per-kept-meeting ...` when installed via pip.)
   Exit codes: `0` on success, `2` on invalid input (reported on stderr).
3. Surface all validation warnings and `'small sample'` flags emitted by the tool alongside the ranking.
4. State clearly that the ranking reflects the supplied CSV only and does not prove profitability, causal lift, or future performance.

If the user already has the optional local read-only [`kanibal-tools-mcp`](https://github.com/kanibal-studio/kanibal-tools-mcp) server configured, its `rank_lead_sources_by_kept_meeting` tool runs the same calculation from CSV text without file access. Do not install servers or call external APIs.
