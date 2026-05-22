# Calibration Context: Commit Message Generator

## Confirmed Levers

| # | Lever | Weight | Hypothesis |
|---|---|---|---|
| 1 | `why_focus` | 2 | Output scores higher when the commit message explains WHY the change was made, not just what files changed or what the code does |
| 2 | `conventional_prefix` | 1 | Output scores higher when the message uses the correct conventional commit type prefix matching the change type (feat for new behavior, fix for bug correction, refactor for restructuring without behavior change, etc.) |

Score formula: (why_focus×2 + conventional_prefix×1) / 3 × 5

## Seed Examples

**Example A — Score 5/5**
Input: "Added null check before calling user.getProfile() — was throwing NPE when anonymous users hit the /dashboard route"
Output: "fix: guard against NPE on /dashboard for anonymous users"
Why: Explains the failure condition (anonymous users, NPE on route) not just the code change. Correct prefix (fix).

**Example B — Score 2/5**
Input: "Updated the loop in process_batch() to use enumerate() instead of range(len())"
Output: "chore: update loop in process_batch"
Why: Describes WHAT changed (loop style) but not WHY (readability? bug fix? performance?). Prefix is technically acceptable but vague.

## Score Reference Table

| why_focus | conventional_prefix | Score |
|---|---|---|
| ✓ | ✓ | 5.0 |
| ✓ | ✗ | 3.3 |
| ✗ | ✓ | 1.7 |
| ✗ | ✗ | 0.0 |
