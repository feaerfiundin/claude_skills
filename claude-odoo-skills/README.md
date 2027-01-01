# Odoo skills for Claude Code

Plugin `odoo` with 13 skills for Odoo module development (Odoo 14-18, reference 18),
written in Italian. They adapt the Project Workflow Protocol (PWP) skills to Odoo and add a
shared skill with code conventions and module structure.

| Skill | PWP equivalent | Use it for |
|---|---|---|
| `odoo:odoo-workflow` | — | the routine for every change: comments and tests while writing, OCA linters, check on a test DB, repeated refactor (3), code review (3) and security audit (2) rounds, docs, commit, push after approval, report |
| `odoo:odoo-conventions` | — | rules from the official Odoo Coding and Git guidelines and the OCA Guidelines (with sources): module and file names, manifest and versions, XML ids, Python style, model layout, ORM, translations, security pitfalls, JS/SCSS, tests, `[TAG] module:` commits, OCA linters (ruff, pylint-odoo) |
| `odoo:odoo-scaffold` | pwp-bootstrap | a new module, installable, with security, views and a first test |
| `odoo:odoo-debug` | pwp-debug | tracebacks, modules that do not install/upgrade, AccessError, cron, JS errors |
| `odoo:odoo-code-review` | pwp-code-review | review of a module, diff or PR |
| `odoo:odoo-security-audit` | pwp-security-audit | ACL, record rules, sudo, RPC methods, controllers, XSS, SQL, secrets, webhooks |
| `odoo:odoo-refactor` | pwp-refactor | restructuring without changing behaviour or the hidden public interface; files within 500-550 lines, one feature per file, shared code in helpers |
| `odoo:odoo-test` | pwp-test | TransactionCase, HttpCase, tours, Form, test users, mocks, `--test-tags` |
| `odoo:odoo-docs` | pwp-docs | README / OCA readme fragments, CHANGELOG, app page, `.pot`/`.po` |
| `odoo:odoo-migrate` | pwp-migrate | module migration scripts, porting, OpenUpgrade major upgrades |
| `odoo:odoo-deploy` | pwp-deploy | odoo.conf, workers, nginx, backups (DB + filestore), `-u`, rollback |
| `odoo:odoo-perf` | pwp-perf | SQL logs, profiler, N+1, indexes, stored computes, crons |
| `odoo:odoo-api-design` | pwp-api-design | controllers, external API, incoming webhooks, outgoing clients |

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
