# Security Posture — Zero-Step Workflow Guardrails

- **Program Eligibility:** Built exclusively for **Runs on Atlassian** (`zero external egress`, zero `remotes`, zero `connectModules`, zero backend Forge `function` handlers).
- **Minimal Least-Privilege Scopes:** Requests only `read:jira-work` and `read:jira-user` (zero write scopes such as `write:jira-work` or `manage:jira-configuration`).
- **Execution Boundary:** Workflow validators and conditions execute natively inside Jira's sandboxed `jiraExpression` engine using bounded collection slices (`.slice()`).
- **Vulnerability Disclosure:** Report security concerns via https://github.com/zerostep-labs/zero-step-workflow-guardrails-docs/issues or via [GitHub Private Vulnerability Reporting](https://github.com/zerostep-labs/zero-step-workflow-guardrails-docs/security/advisories/new).
