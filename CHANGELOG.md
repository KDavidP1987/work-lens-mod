# Changelog

## 0.5.3 (2026-11-19)

- **Rolling call budget**: `maxCalls` now counts attempts in any 24 hours (default 1,000; it was 200 per
  session). Steps that waited for it are summarized on their own, newest first, as the oldest calls age out.
- `/worklog summarize` works through every skipped step, 20 at a time, within the budget.
- **Old steps fold into blocks**: `keepRecent` (default 300) keeps the newest steps one per row; older ones fold
  into one line per 100 steps. Press it, or run `/worklog block <n>`. An open ⚠ or a waiting ❗ is always listed.
- `/worklog clear [all]` takes finished old steps out of the log (display only).

## 0.5.2 (2026-11-19)

Includes 0.4.0, 0.5.0 and 0.5.1, released together.

- **What needs you stays open** (0.4.0): requests for input stay open until you reply (❗ input, ✔ decided);
  each turn's report stays open (★ report).
- **Critical work, flagged** (0.5.0): ⚠ unresolved failures, ⇪ outward (sent off the machine), ⚑ material
  breaks of your standing rules (grounded in a quoted rule), ◇ assumptions. New settings `judgeRules`,
  `sendFailureText`, `outwardPatterns`.
- **Label groups** (0.5.1): labels in four groups (Needs you, Review, Purpose, Work), with the settings
  `labelDetail` (grouped | all) and `labelGroups`.
- `labelDetail: all` keeps the earlier side-by-side layout, value chips included; the line above the prompt
  says why a step has no summary (earlier history, call cap…).

## 0.3.1 (2026-11-18)

- Reads every step before a compaction. After one, it reads the rows the compaction kept instead of skipping
  them, so the work still on screen folds too.

## 0.3.0 (2026-11-18)

- Folds tool output, skipped steps and earlier history (resumed sessions) into the step headers.

## 0.2.0 (2026-11-18)

First public release: a summarized, collapsible, color-coded, filterable work log for Claude Code.
