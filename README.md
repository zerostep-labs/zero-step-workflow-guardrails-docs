# Zero-Step Workflow Guardrails for Jira

**Vendor:** ZeroStep Labs  
**Status:** Pre-Launch (**Runs on Atlassian** eligible in production Forge environment; Atlassian Marketplace submission in progress)  
**Architecture:** Atlassian Forge (`nodejs22.x`) · Pure `jiraExpression` · **7 Workflow Modules** (**4** `jira:workflowValidator` + **3** `jira:workflowCondition`) · Zero External Egress  
**Supported Workflows:** Company-managed and Team-managed Jira Cloud projects

## Overview

**Zero-Step Workflow Guardrails** enforces deterministic compliance and delivery checks natively inside Jira Cloud workflow transitions at `$0` external hosting and zero Forge backend compute:

- **Zero-Step SoD Guardrail (`Validator` + `Condition`):** Enforces SOC 2 Separation of Duties by blocking the Reporter, current or pre-transition `originalIssue.assignee`, Creator, or a configured single-user custom field from self-approving transitions (with break-glass exempt account IDs and null-safe `Create` transition handling).
- **Zero-Step Hierarchy & Blocker Gate (`Validator` + `Condition`):** Blocks workflow transitions until subtasks (`issue.subtasks`), child issues (`issue.childIssues`), and configured linked blockers (`issue.links`) reach a localized `Done` status category (`status.category.key == 'done'`).
- **Zero-Step Conditional Field Gate (`Validator` + `Condition`):** Enforces required fields, minimum trimmed length, regex matching, `http(s)` URL format, JSON object/array shape (`{...}` or `[...]`), or numeric bounds—optionally gated behind a conditional `when` trigger (`equals`, `not_equals`, `in`, `not_empty`).
- **Zero-Step Transition Evidence Gate (`Validator`):** Enforces new transition-screen comments (`c.id == null`) with optional JSM internal/public visibility (`sd.public.comment`), minimum attachment counts, or logged worklogs.

## Admin Setup Guide

1. Install **Zero-Step Workflow Guardrails** onto your Jira Cloud site once listed on the Atlassian Marketplace.
2. Open the workflow editor for your project type:
   - **Company-managed projects:** **Project Settings → Workflows → Edit workflow** (or **Jira Settings → Issues → Workflows**).
   - **Team-managed projects:** **Project Settings → Issue types → Edit workflow**.
3. Select any transition (e.g., **To Done**), add a **Validate details** (validator) or **Restrict transition** (condition) rule under **Zero-Step Workflow Guardrails**, configure options in the Custom UI rule builder, and optionally click **Test Rule** to dry-run against a live issue key before publishing.
4. Click **Update workflow** to publish.

## Operational Bounds & Expression Semantics

To stay strictly deterministic and within Atlassian's Jira Expressions execution budget on large issues:

- **Hierarchy & Linked Blocker Scan Cap (`maxScanItems`):** Configurable from **`1` to `100`** items per collection (default **`50`**) across `issue.subtasks`, `issue.childIssues`, and `issue.links`.
- **Transition Evidence Scan Windows:** Evaluates the **`20`** most recent issue comments (matching newly entered transition-screen comments `c.id == null`), up to **`25`** attachments, and up to **`5`** worklogs.
- **`json_object` Validation Mode:** Performs structural `{...}` / `[...]` outer-shape verification on trimmed field text rather than full recursive JSON parsing (Jira Expressions does not expose a native `JSON.parse`).

## Pricing & Licensing (Paid via Atlassian)

Includes Atlassian Marketplace's standard **30-day free evaluation trial** and a **$0 Free Starter Tier** for up to 10 Jira users:

| User Tier | Monthly | Annual |
|---|---|---|
| **1–10 users** | `$0` (Free Starter Tier) | `$0` |
| **11–100 users** | `$35 / mo` | `$350 / yr` |
| **101–250 users** | `$65 / mo` | `$650 / yr` |
| **251–1,000 users** | `$120 / mo` | `$1,200 / yr` |
| **1,001+ users** | `$200 / mo` | `$2,000 / yr` |

## Compliance & Support

- [Documentation Home](https://zerostep-labs.github.io/zero-step-workflow-guardrails-docs/)
- [Privacy Policy](./PRIVACY.md)
- [Support Policy](./SUPPORT.md) · [Issue Tracker](https://github.com/zerostep-labs/zero-step-workflow-guardrails-docs/issues)
- [End-User Terms of Use](./TERMS.md)
- [Security Posture](./SECURITY.md)
