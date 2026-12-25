# 🟦🟩🟨🟥 Multi-Level Roadmap & Gantt Template (Excel)


** 🇬🇧 English** | [ 🇫🇷 Français](README.fr.md)

A formula-driven Excel workbook that turns a single task register into a **quarterly multi-level Gantt chart**, a **strategic action map** and a **management dashboard**, with progress consolidated automatically from micro-tasks up to themes. No macros, no add-ins.

> All data in the workbook is **fictitious** (a generic cyber-resilience programme) and serves only to illustrate the structure.

![Dashboard](dashboard.png)
![Gantt](gantt.png)

## 🎯Key features

- **Flexible hierarchy**: structure is driven only by `Parent ID` (up to 12 levels, depth may differ from one theme to another).
- **Automatic consolidation**: equal weighting between direct children, rolled up micro-task → subtask → task → theme → dashboard. No circular references.
- **Automatic status**: 0% = Not Started, 1–99% = In Progress, 100% = Completed. `Blocked` / `On Hold` can be set manually.
- **Quarterly Gantt**: every level displayed, colour by theme, shade by status, filters (theme, status, owner, priority, depth) and expand / collapse by branch, all without macros.
- **Action map**: one row per level-1 action, populated from TASKS, with combinable filters.
- **Built-in controls**: 26 consistency checks (blocking errors and warnings) with a global status shown on the dashboard.
- **Scalable**: about 1,800 task rows, 100 themes, 500 actions in the action map, up to 60 quarters, configurable horizon.

## 🏗️ Workbook structure

| Sheet | Purpose |
|---|---|
| `DASHBOARD` | KPIs, status breakdown, progress by theme and by depth, capacity usage, charts |
| `ACTION_MAP` | Strategic view of level-1 actions (calculated, filterable) |
| `TASKS` | Operational register: the only place where tasks are entered |
| `GANTT` | Multi-level quarterly Gantt with filters and branch navigation |
| `THEMES` | Theme repository (ID, name, owner, colour) and theme-level progress |
| `CONFIGURATION` | Gantt horizon, level labels, empty-theme rule, alert threshold |
| `CONTROLS` | Consistency checks (E = errors, W = warnings, T = themes, G = global, A = action map) |
| `README` | In-workbook user guide |
| `LISTS` | Technical sheet (dynamic lists, filter calculations), do not edit |

## ▶️ Quick start

1. Open `Roadmap_Gantt_Scalable_Template.xlsx` in Excel (see compatibility below).
2. In `THEMES`, replace the sample themes with your own (unique ID and name each).
3. In `TASKS`, enter one row per task: `Task ID`, `Parent ID` (empty for a top-level item), `Theme` (top-level items only), `Task Name`, `Start Quarter`, `End Quarter` (format `Q1 2026`), `Owner`.
4. Enter `Progress` (0–100%) **only on items without children**; parents are calculated.
5. Check `CONTROLS` shows `OK`, then explore `GANTT`, `ACTION_MAP` and `DASHBOARD`.

Do not edit the calculated columns (marked `(calc)`) or the `LISTS` sheet.

## 🛠️ Stack technique

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=flat&logo=microsoft-excel&logoColor=white)

## ⚙️ Compatibility

Standard Excel formulas and structured tables, no macros. Uses `MINIFS` / `MAXIFS`, so **Excel 2019 / Microsoft 365 or later** is required. Formulas were also validated with LibreOffice (262,000+ formulas, zero errors).

## 👤  Author

**Nimrod NDOUDI** — [LinkedIn](https://www.linkedin.com/in/nimrod-ndoudi) · [Portfolio](https://ndoudinimrod.github.io/) 

