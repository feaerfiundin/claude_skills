# Odoo skills for Claude Code

Plugin `odoo` with 13 skills for Odoo module development (Odoo 14-18, reference 18),
written in Italian. They adapt the Project Workflow Protocol (PWP) skills to Odoo and add a
shared skill with code conventions and module structure. Every skill is checked against the
official Odoo 18 documentation and the OCA guidelines and tools, and names its sources; rules
that come from neither are marked as our own.

| Skill | PWP equivalent | Use it for |
|---|---|---|
| `odoo:odoo-workflow` | — | the routine for every change: comments and tests while writing, OCA linters, check on a test DB, repeated refactor (3), code review (3) and security audit (2) rounds, docs, commit, push after approval, report |
| `odoo:odoo-conventions` | — | rules from the official Odoo Coding and Git guidelines and the OCA Guidelines (with sources): module and file names, manifest and versions, XML ids, Python style, model layout, ORM, translations, security pitfalls, JS/SCSS, tests, `[TAG] module:` commits, OCA linters (ruff, pylint-odoo) |
| `odoo:odoo-scaffold` | pwp-bootstrap | a new module (Odoo `scaffold` or the OCA module template), installable, with security, views, readme fragments and a first test |
| `odoo:odoo-debug` | pwp-debug | tracebacks, modules that do not install/upgrade, AccessError, cron, JS errors; `--dev`, `--log-sql`, `shell`, `?debug=` modes |
| `odoo:odoo-code-review` | pwp-code-review | review of a module, diff or PR: linters first, ORM, multi-company, security, views, migrations, OCA review questions |
| `odoo:odoo-security-audit` | pwp-security-audit | pylint-odoo security checks, ACL, record rules, multi-company, sudo, RPC methods, controllers, XSS, SQL, secrets, webhooks |
| `odoo:odoo-refactor` | pwp-refactor | restructuring without changing behaviour or the hidden public interface; files within 500-550 lines, one feature per file, shared code in helpers |
| `odoo:odoo-test` | pwp-test | TransactionCase, HttpCase, tours, Form, lowest-privilege test users, mocks, query counts, `--test-tags`, Hoot/QUnit |
| `odoo:odoo-docs` | pwp-docs | OCA readme fragments and generated README, HISTORY / newsfragments (no refactoring entries), app page, translations (`_`, `_lt`, `.pot`/`.po`) |
| `odoo:odoo-migrate` | pwp-migrate | upgrade scripts (pre/post/end), renames, porting with the OCA "Migration to version XX.0" tasks, OpenUpgrade major upgrades |
| `odoo:odoo-deploy` | pwp-deploy | odoo.conf, workers and RAM sizing, nginx/HTTPS, deployment security checklist, backups (DB + filestore), `-u`, rollback |
| `odoo:odoo-perf` | pwp-perf | SQL logs, profiler and collectors, N+1, prefetch, `_read_group`, indexes, stored computes, crons |
| `odoo:odoo-api-design` | pwp-api-design | controllers (auth, CSRF, methods, CORS), external XML-RPC/JSON-RPC API with API keys, incoming webhooks, outgoing clients |

Comments and docstrings follow the separate `commenti-codice` skill (Summary / Parameters /
Return) when it is installed.

## Install

From GitHub (marketplace at the root of `claude_skills`):

```
/plugin marketplace add feaerfiundin/claude_skills
/plugin install odoo@claude-skills
```

From a local clone of this folder:

```
/plugin marketplace add ./claude-odoo-skills
/plugin install odoo@odoo-skills
```

Then restart Claude Code (or run `/reload-plugins` if available). The skills trigger on their
own for Odoo work, or can be called by name, e.g. `/odoo:odoo-debug the cron does not start`.

When both PWP and this plugin are installed, the `odoo-*` skills are meant for Odoo code;
PWP stays for everything else.

## Layout

```
.claude-plugin/marketplace.json     # local marketplace "odoo-skills"
plugins/odoo/.claude-plugin/plugin.json
plugins/odoo/skills/odoo-*/SKILL.md
```

## License

MIT
