# Zero-Step Workflow Guardrails for Jira

**Vendor:** ZeroStep Labs  
**Architecture:** Atlassian Forge · Pure `jiraExpression` · **Runs on Atlassian** Eligible (Zero External Egress)  
**Supported Workflows:** Company-managed and Team-managed Jira Cloud projects

## Overview

**Zero-Step Workflow Guardrails** enforces deterministic compliance and delivery checks natively inside Jira Cloud workflow transitions at `$0` external hosting and zero Forge backend compute:

- **Zero-Step SoD Guardrail (`Validator` + `Condition`):** Enforces SOC 2 Separation of Duties by blocking the Reporter, current or pre-transition `originalIssue.assignee`, Creator, or a configured single-user custom field from self-approving transitions (with break-glass exempt account IDs and null-safe `Create` transition handling).
- **Zero-Step Hierarchy & Blocker Gate (`Validator` + `Condition`):** Blocks workflow transitions until subtasks (`issue.subtasks`), child issues (`issue.childIssues`), and configured linked blockers (`issue.links`) reach a localized `Done` status category (`status.category.key == 'done'`).
- **Zero-Step Conditional Field Gate (`Validator` + `Condition`):** Enforces required fields, minimum trimmed length, regex matching, URL format, JSON structure, or numeric bounds—optionally gated behind a conditional `when` trigger (`equals`, `not_equals`, `in`, `not_empty`).
- **Zero-Step Transition Evidence Gate (`Validator`):** Enforces new transition-screen comments (`c.id == null`) with optional JSM internal/public visibility (`sd.public.comment`), minimum attachment counts, or logged worklogs.

## Admin Setup Guide

1. Install **Zero-Step Workflow Guardrails** onto your Jira Cloud site.
2. Open **Project Settings → Workflows → Edit workflow** (or **Jira Settings → Issues → Workflows**).
3. Select any transition (e.g., **To Done**), add a **Validate details** (validator) or **Restrict transition** (condition) rule under **Zero-Step Workflow Guardrails**, configure options in the Custom UI rule builder, and optionally click **Test Rule** to dry-run against a live issue key before publishing.
4. Click **Update workflow** to publish.

## Compliance & Support

- [Privacy Policy](./PRIVACY.md)
- [Support Policy](./SUPPORT.md)
- [End-User Terms of Use](./TERMS.md)
- [Security Posture](./SECURITY.md)
