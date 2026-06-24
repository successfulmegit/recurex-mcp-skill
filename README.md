# Recurex Cursor Skill

A [Cursor Agent Skill](https://cursor.com/docs) that teaches the agent how to use the **Recurex** expense-tracker MCP connector correctly. Recurex tracks personal and business spend across multiple currencies, with every expense normalized to a **monthly burn** figure.

This repository ships the skill as a single installable archive: `recurex.skill`.

## What it does

When connected, the agent uses this skill to:

- Map everyday phrasing (“add my Vercel bill”, “what’s my burn?”, “pencil in catering”) to the right Recurex MCP tool
- Avoid common mistakes: logging plans as live spend, treating variable cloud bills as fixed, wrong project/currency
- Route between **active** expenses, **planned** drafts, variable usage bills, and project grouping

The skill activates when users mention expenses, subscriptions, burn rate, vendor spend, project budgets, or Recurex — even if they don’t say “Recurex” explicitly.

## Prerequisites

1. **Recurex account** with the MCP connector configured  
2. **Cursor** with Agent Skills support  
3. **Recurex MCP server** connected in Cursor (Settings → MCP, or your MCP config)

To generate an API token: **Recurex → Settings → Integrations**.

If Recurex tools are not available in a session, the agent will ask you to connect the connector first.

## Installation

### Option A: Import the `.skill` file (recommended)

1. Open **Cursor Settings → Rules / Skills** (or your skills management UI)
2. Import or install `recurex.skill`
3. Confirm the skill appears as **recurex**

### Option B: Manual install

Extract the archive and place the folder in your skills directory:

```bash
unzip recurex.skill -d ~/.cursor/skills/
```

You should end up with:

```
~/.cursor/skills/recurex/
└── SKILL.md
```

For a **project-scoped** skill, use `.cursor/skills/recurex/` in your repo instead.

## Core concepts

### Active vs planned (most important)

| Intent | Tool | Counts toward burn? |
|--------|------|---------------------|
| Live subscriptions, current bills, committed spend | `add_expense` | Yes |
| Wishlist, research, estimates, “add to planned” | `add_planned_expense` | No (until activated) |

**Rule:** If the user is planning, estimating, or wishlisting — use `add_planned_expense`. Never inflate burn by logging a plan as active spend.

### Variable (usage-based) bills

For cloud and metered vendors (GCP, Vercel, AWS, Apify, OpenAI, Anthropic):

- Set `is_variable=true`
- The amount is an **estimate**; burn uses a trailing average
- Record real charges with `log_expense_actual`

Do not log variable bills as flat fixed expenses — burn will drift from reality.

### Projects and groups

When the user mentions a venture, event, or grouped plan:

1. Call `list_projects` first (don’t invent slugs)
2. Pass `project_slug` or `project_id`, or `create_project` if needed
3. Use `group_label` to cluster items (e.g. “Launch Event 2026”)

### Personal vs business

- **personal** — home, family, life purchases
- **business** — SaaS, tooling, operational spend  
Default: business for tooling/subscriptions, personal for home/life items.

### Currency

- Default: **INR**
- Set ISO 4217 codes when the user states another currency (e.g. USD for Vercel)
- Don’t convert amounts — pass values in the currency the user gave

## Tool routing cheat sheet

| User says… | Tool | Key fields |
|------------|------|------------|
| Add a live subscription | `add_expense` | `recurrence`, `vendor`, `currency`, `type` |
| Plan / wishlist / pencil in a cost | `add_planned_expense` | `start_date`, `notes`, `project` |
| Track a cloud/usage bill | `add_expense` | `is_variable=true`, `vendor`, `recurrence=monthly` |
| Record what I actually paid | `log_expense_actual` | period, real amount |
| What’s my burn / total spend? | `get_summary` | `type` (personal \| business \| all) |
| Show / list expenses | `list_expenses` | status, type, project, filters |
| Change an expense | `update_expense` | — |
| Delete an expense | `delete_expense` | confirm first |
| Mentions a project or event | `list_projects` (first) | then `project_slug` / `project_id` |

## Reviewing spend

- **Burn / monthly totals** → `get_summary` (keeps currencies separate; includes `plannedMonthly` and `plannedCount` for drafts)
- **List subscriptions, project expenses, planned items** → `list_expenses` with filters (`status=planned` returns drafts only)
- **Edit / remove** → `update_expense` / `delete_expense` (confirm before delete)

When summarizing back to the user, never sum INR and USD into one figure.

## Common field reference

| Field | Notes |
|-------|--------|
| `vendor` | Who you pay — powers vendor breakdowns |
| `recurrence` | `one_time` \| `weekly` \| `monthly` \| `quarterly` \| `yearly` |
| `recurrence_interval` | Units between charges (e.g. domain every 3 years → `yearly`, interval `3`) |
| `start_date` | `YYYY-MM-DD` — purchase or target date |
| `reminder_enabled` / `reminder_days_before` | Warn before a bill hits |

## Gotchas

- Planning requests must **not** use `add_expense` without `status=planned` — prefer `add_planned_expense`
- Variable cloud bills need `is_variable=true`
- Always `list_projects` before attaching to a named project
- Don’t currency-convert in the agent; pass stated currency and amount
- Activating a draft is an **update**, not a new expense

## Repository contents

```
recurex-mcp-skill/
├── README.md       # This file
└── recurex.skill   # Zip archive containing recurex/SKILL.md
```

## License

Add a license here if you plan to distribute this skill publicly.
