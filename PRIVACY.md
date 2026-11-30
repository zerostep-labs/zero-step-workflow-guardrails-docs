# Privacy Policy — Zero-Step Workflow Guardrails

**Effective Date:** November 30, 2026  
**Vendor:** ZeroStep Labs

## 1. Zero-Egress (`Runs on Atlassian`) Architecture

**Zero-Step Workflow Guardrails** operates exclusively inside Atlassian's Forge cloud platform with zero external servers, zero external API calls (`permissions.external` omitted), and zero third-party sub-processors.

## 2. Data Access, Collection & Storage

- **Scopes Requested:** Only read-only `read:jira-work` and `read:jira-user` permissions are declared so the Custom UI rule builder can list project fields/link types and run optional read-only dry-run previews (`POST /rest/api/3/expression/evaluate`) when triggered by a Jira administrator.
- **No PII Collection or External Storage:** ZeroStep Labs does **not** transmit, collect, log, store, or process Jira issues, comments, attachments, email addresses, or personal data outside the customer's Atlassian Cloud tenant.
- **Configuration Storage:** Rule settings configured by Jira administrators are persisted natively by Jira Cloud inside the customer's Jira workflow rule configuration object.

## 3. Data Retention & Deletion Requests

Because ZeroStep Labs stores zero customer data on external systems or Forge KVS/SQL, uninstalling the app from your Atlassian site immediately revokes all app access. For privacy inquiries or deletion requests, open an issue at https://github.com/zerostep-labs/zero-step-workflow-guardrails-docs/issues.
