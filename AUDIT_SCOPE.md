# Audit scope and coverage matrix

This matrix defines the minimum review surface. It is not evidence that any
control has passed.

| Area | Required questions | Representative target paths | Live testing |
| --- | --- | --- | --- |
| Provenance and packaging | Is the exact commit reviewed? Can published files differ from reviewed source? | `package.json`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, `bin/`, CI workflows | No publish |
| MCP capability boundary | Are all tools read-only, bounded, authenticated where required, and schema-constrained? | `src/mcp/`, `src/bridge/` | Synthetic loopback only |
| Workspace containment | Can paths, symlinks, worktrees, Git metadata, or races escape the root? | `src/workspace/`, `src/config/paths.ts` | Disposable fixtures only |
| Git execution safety | Can repo/user config invoke helpers, diffs, hooks, pagers, textconv, or shadowed binaries? | `src/workspace/git.ts`, process-spawn call sites | Hostile synthetic repo only |
| Sensitive data policy | Are names and values denied/redacted consistently across all output channels? | `src/security/`, workspace tools, logger, records | Synthetic credential strings only |
| OAuth and pairing | Are DCR, redirect, PKCE, state, code, token, scope, resource, TTL and cap rules sound? | `src/auth/`, `src/pairing/` | Local synthetic protocol tests |
| Runtime and state | Can state poisoning, symlinks, permissions, PID reuse, or admin-route confusion cross boundaries? | `src/bridge/runtime.ts`, `src/process/`, `src/config/` | Disposable state directory only |
| Transport consent | Is local-only truly default? Are remote paths explicit, authenticated, revocable, and accurately described? | `src/tunnel/`, `src/config/transport.ts`, CLI, docs | No real tunnel |
| Resource exhaustion | Are body, output, search, diff, concurrency, rate, log and record bounds complete? | Server, auth, search, logger, records | Bounded synthetic tests |
| CLI and Skill consent | Can setup/doctor/update mutate global state, open a browser, expose a service, or overwrite user work unexpectedly? | `src/cli/`, `skill/SKILL.md` | Read-only inspection |
| Supply chain | Are dependencies/actions pinned, lifecycle scripts denied, and CI claims reproducible? | manifests, lockfile, `.github/` | No package publish |
| Documentation claims | Do README/security/architecture/hardening claims match code and tests? | `README*`, `SECURITY.md`, `docs/`, `skill/` | Static review |

## Baseline claims to challenge

The target's own hardening record says that it has local-only defaults,
explicit remote selection, bounded read-only MCP output, path/symlink controls,
sensitive-path filtering and redaction, OAuth/PKCE hardening, protected state,
and pinned dependency policy. These are assertions to test, not accepted facts.

The target also records two important proof gaps that must remain visible unless
new independent evidence closes them:

- live OpenAI Secure MCP Tunnel and ChatGPT connector end-to-end behavior;
- independent third-party security review.

## Explicit exclusions

- Production, customer, or otherwise private repositories and data.
- Real credentials, cookies, OAuth tokens, pairing codes, or tunnel secrets.
- External/public tunnel activation or real ChatGPT connector creation.
- Social engineering, availability attacks, persistence, or data exfiltration.
- Public disclosure of unpatched exploitable details.
