# Multi-Level Roadmap & Gantt Template

**Excel · Formula-driven · No macros · Programme management**

## The problem

Programme roadmaps often live in three disconnected places: a task list, a slide-based Gantt and a status report. Progress is re-keyed by hand, hierarchies are rigid, and nobody can tell whether the numbers still add up.

## The solution

One task register feeds everything. A single `Parent ID` column defines the hierarchy, and the workbook calculates progress, status, the quarterly Gantt, the action map and the dashboard on its own, then checks its own consistency.

## How it works

- **Single source of truth**: tasks are entered once in `TASKS`; all other views are calculated.
- **Free hierarchy**: up to 12 levels, with a different depth allowed for each theme.
- **Consolidation**: equal weighting between direct children, rolled up from micro-task to theme and dashboard, with no circular reference.
- **Gantt without macros**: colour by theme, shade by status, filters and branch expand / collapse built from formulas only.
- **26 built-in controls**: duplicate IDs, orphan parents, invalid quarters, consolidation discrepancies, capacity alerts and more, summarised in one global status.

## Design choices

- Formulas only, so the file stays auditable, portable and safe to open in a corporate environment.
- Independent recalculation checks (controls E08, T02, G03) compare consolidated values against a second calculation path.
- Capacity is explicit (about 1,800 tasks, 100 themes, 60 quarters) and monitored through an alert threshold.

## Result

A reusable template validated on more than 262,000 formulas with zero errors, delivered with a fictitious cyber-resilience programme (62 items, 5 themes, 3 levels of detail) to demonstrate the structure.

## Skills demonstrated

Advanced Excel modelling, programme and portfolio tracking, control design (GRC mindset), documentation, data-quality assurance.

**Links**: GitHub repository (to add) · Download the template · [Portfolio](https://ndoudinimrod.github.io)

*All data shown is fictitious.*
