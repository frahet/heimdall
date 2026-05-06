# Heimdall

> *The all-seeing watchman who guards the bridge between your repository and the AI agent reading it.*

A `PreToolUse` hook for Claude Code (and similar coding agents) that scans tool inputs for secrets **before** the model sees them.

## The problem

When you give a coding agent the ability to `Read` files or run shell commands (`cat`, `head`, `grep`, `docker exec ... cat`, etc.), every byte of every matched file flows through the model's context window. From there it can leak via:

- direct echo into the user-facing response
- quoted error messages
- diff / patch output containing the surrounding line
- summary-style "I see your X is configured" responses
- commit messages, PR descriptions, plan documents
- tool-call traces shipped to observability platforms or session logs

Modern LLMs are genuinely careful about secret values, but they're the *last* line of defence. By the time the model "decides" not to print a key, the key has already been read off disk and is sitting in its context. One unrelated tool call later, the surrounding line can surface anywhere.

## The solution

Heimdall sits one layer earlier. At the `PreToolUse` boundary, the file hasn't been read yet by the model. The hook intercepts:

1. Reads the file (or captures the command output) on the model's behalf
2. Scans it with a configurable detector (`gitleaks` by default; `detect-secrets`, custom regex packs, or your own scanner pluggable)
3. Returns one of three outcomes:
   - **Pass through** — file is clean, hand contents to the model
   - **Redact** — replace matched substrings with `<REDACTED:gitleaks:aws-access-token>` before handing to the model
   - **Block** — refuse the call entirely with a structured reason the model can act on (e.g., *"this file contains 3 likely secrets; fetch them via your secret manager instead"*)

The choice of mode is per-rule and per-file-pattern.

## How it works

Claude Code's hook protocol passes the tool call as JSON on stdin. A hook script returns:

- exit 0 + stdout passthrough → tool runs normally
- exit 0 + JSON `{"decision": "block", "reason": "..."}` → tool refuses with reason visible to the model
- exit 0 + JSON `{"override": {"output": "..."}}` → tool returns transformed output (the redaction path)

Heimdall implements all three for `Read`, `Bash`, and (optionally) `Write`. For `Bash`, only commands that read files (`cat`, `head`, `tail`, `grep`, `less`, `view`, and configurable shell-spawned variants like `docker exec ... cat`) are inspected — generic shell commands pass through to keep latency low.

## Detection backends

| Backend | Strengths | Use when |
|---|---|---|
| `gitleaks` | Fast, well-maintained, ~150 built-in patterns, no language deps | Default for most users |
| `detect-secrets` | Plugin architecture, baseline files, audit workflow | You already maintain a `.secrets.baseline` |
| `semgrep` (with secrets pack) | High precision, language-aware | False-positive sensitivity matters |
| Custom regex file | Catches your project's specific token shapes | You have proprietary token formats |

Detector is selected via config; multiple detectors can be chained (any match → redact/block).

## Who needs this

- Anyone running coding agents (Claude Code, Cursor, Aider, Continue, Codeium, …) on repos that contain secret values at runtime — config files, drifted `.env.local` copies, container configs where a secret field sits inline next to non-secret structure
- Anyone whose session transcripts persist (OpenTelemetry traces, hosted logs, multi-user terminals, archived reviews, screen-recording tooling)
- Anyone who has had a *"wait, the model just printed my key in the output pane"* moment

## Status

Concept. README-first. Born from a real-world leak incident on 2026-05-05 where an AI assistant `cat`'d a config file containing a cleartext auth token, surfacing it into the conversation transcript. Token was rotated within 30 seconds and the impact was zero — but the failure mode is general, common, and easily preventable enough to warrant a tool.

Code coming. Issues / PRs welcome — especially:

- Hook script implementations for Claude Code (Bash + Python variants)
- Adapter layer for other coding agents (Cursor's MCP, Aider's hooks, Continue's interceptors)
- Detection pattern packs for specific tool ecosystems (cloud SDKs, infra-as-code tools, container runtimes)
- Performance — scanning every `Read` is in the hot path; must stay sub-50ms for typical files

## Prior art / inspiration

- [`gitleaks/gitleaks`](https://github.com/gitleaks/gitleaks) — primary scanning backend
- [`Yelp/detect-secrets`](https://github.com/Yelp/detect-secrets) — alternative backend with baseline workflow
- [Anthropic Claude Code hooks](https://docs.claude.com/en/docs/claude-code/hooks) — host platform reference
- [`trufflesecurity/trufflehog`](https://github.com/trufflesecurity/trufflehog) — verifies live tokens, candidate for an `--active` mode

## License

MIT.
