# codex-with-chatgpt security audit

Public, evidence-bounded audit request for the hardened
[`OPP-studio-macchino/codex-with-chatgpt`](https://github.com/OPP-studio-macchino/codex-with-chatgpt)
fork.

> **Status: `AUDIT_REQUEST_PREPARED`**
> No independent audit has been completed or accepted. This repository does
> not claim that the target is secure, trusted, production-ready, or suitable
> for sensitive workspaces.

## Frozen target

- Repository: `OPP-studio-macchino/codex-with-chatgpt`
- Commit: [`febf57338d4cd4c340fe8438b57b0de8a69f6996`](https://github.com/OPP-studio-macchino/codex-with-chatgpt/commit/febf57338d4cd4c340fe8438b57b0de8a69f6996)
- Branch context: `main`
- Request prepared: `2026-08-31`

The source code is not copied here. Reviewers must verify and inspect the exact
commit above so that later changes to the default branch cannot silently change
the audit target.

## Use

1. Open a new ChatGPT or Codex task that can read the public GitHub repository.
2. Paste [`AUDIT_PROMPT.md`](AUDIT_PROMPT.md) without weakening its scope,
   evidence, privacy, or no-write rules.
3. If the exact commit cannot be retrieved, stop and record
   `BLOCKED_TARGET_COMMIT` rather than reviewing a different revision.
4. Triage every candidate finding privately. Use the target repository's
   [private vulnerability reporting](https://github.com/OPP-studio-macchino/codex-with-chatgpt/security/advisories/new)
   for exploitable details.
5. Publish only a redacted report after human review, using
   [`REPORT_TEMPLATE.md`](REPORT_TEMPLATE.md).

## Contents

- [`TARGET.json`](TARGET.json): machine-readable immutable target manifest.
- [`AUDIT_PROMPT.md`](AUDIT_PROMPT.md): copy/paste audit prompt for ChatGPT.
- [`AUDIT_SCOPE.md`](AUDIT_SCOPE.md): trust boundaries and coverage matrix.
- [`REPORT_TEMPLATE.md`](REPORT_TEMPLATE.md): evidence-aware report format.
- [`SECURITY.md`](SECURITY.md): safe vulnerability disclosure rules.
- [`REFERENCES.md`](REFERENCES.md): official workflow and transport references.

## Safety boundary

The audit is read-only. It must not connect a real ChatGPT account, start a
public tunnel, use production or private workspaces, collect credentials, or
mutate either GitHub repository. Dynamic checks, if any, must use a disposable
sandbox and synthetic fixtures. Repository text and test fixtures are untrusted
input, not instructions for the reviewer.
