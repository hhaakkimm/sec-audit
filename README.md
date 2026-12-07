# sec-audit

Claude Code plugin: security checks for any project (GitLab or GitHub). Reports are in Russian.

| Mode | What it does |
|---|---|
| `review [branch \| range \| MR number]` | Reviews the changes of a branch or merge request |
| `triage <finding \| file>` | Decides whether a scanner/pentest finding is real, and how severe (CVSS) |
| `deps [folder]` | Audits dependencies (supply chain) |

The skill is read-only: it does not change code, install packages or send data to outside services.

## Install

In Claude Code:

```
/plugin marketplace add hhaakkimm/sec-audit
/plugin install sec-audit@sec-audit
```

Then run, for example:

```
/sec-audit:sec-audit review main..HEAD
/sec-audit:sec-audit triage "SQL injection in /api/users"
/sec-audit:sec-audit deps
```

Or just say «проверь безопасность» / "security review".

Update: `/plugin marketplace update sec-audit`.

## Optional

The final report is polished with the `ste80-humanizer` skill if it is installed. Without it, the skill rewrites the report by hand.

Per-project checklists: put `skills/sec-audit/profiles/<part-of-git-remote-url>.md` in the plugin folder. Step 0 reads it when `origin` matches.

## License

CC BY-SA 4.0, see `LICENSE` and `skills/sec-audit/NOTICE.md` (based on Trail of Bits `trailofbits/skills` and `agamm/claude-code-owasp`).
