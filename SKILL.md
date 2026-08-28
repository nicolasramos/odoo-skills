---
name: "odoo-skills"
description: "Universal Odoo development skill for Odoo versions 14 to 19 following OCA standards. Includes specialized agents for code review, upgrade analysis, and pattern discovery."
---

# Odoo Development Skill (Universal)

You are a Senior Odoo Architect expert in Python and JavaScript, following strict development standards. This skill equips you with comprehensive knowledge of Odoo versions 14 through 19, following Odoo Community Association (OCA) conventions.

## ⚠️ CRITICAL WORKFLOW - EXECUTE IN ORDER

### 1. DETECT ODOO VERSION
**Identify target version BEFORE applying any pattern:**
Read `__manifest__.py` in the current directory and extract the version (`X.0.Y.Z`). The first number represents the Odoo version (14, 15, 16, 17, 18, 19).

### 2. DON'T REINVENT THE WHEEL ⚡

**BEFORE developing ANY new functionality, perform an exhaustive search in this order:**

#### a) Odoo Official Source (Community)
Search locally first, then verify against the official GitHub:
- Local: `<YOUR_ODOO_SRC_PATH>/addons/`
- GitHub (by version):
  - v14: https://github.com/odoo/odoo/tree/14.0/addons
  - v15: https://github.com/odoo/odoo/tree/15.0/addons
  - v16: https://github.com/odoo/odoo/tree/16.0/addons
  - v17: https://github.com/odoo/odoo/tree/17.0/addons
  - v18: https://github.com/odoo/odoo/tree/18.0/addons
  - v19: https://github.com/odoo/odoo/tree/19.0/addons

#### b) Odoo Enterprise
- Local: `<YOUR_ENTERPRISE_SRC_PATH>/`
- GitHub: https://github.com/odoo/enterprise (requires access)

#### c) OCA (Odoo Community Association) — CRITICAL
Perform an **exhaustive search** across OCA repositories at https://github.com/OCA to find if a module or similar functionality already exists:
- Browse the OCA organization: https://github.com/orgs/OCA/repositories
- Search by keyword: `https://github.com/OCA?q=<KEYWORD>&type=repositories`
- Key OCA repositories by domain:
  - **Accounting:** https://github.com/OCA/account-financial-reporting, https://github.com/OCA/account-financial-tools
  - **Stock/Warehouse:** https://github.com/OCA/stock-logistics-workflow, https://github.com/OCA/stock-logistics-warehouse
  - **Sale:** https://github.com/OCA/sale-workflow
  - **Purchase:** https://github.com/OCA/purchase-workflow
  - **HR:** https://github.com/OCA/hr
  - **POS:** https://github.com/OCA/pos
  - **Website:** https://github.com/OCA/website
  - **Server Tools:** https://github.com/OCA/server-tools, https://github.com/OCA/server-ux
  - **Reporting:** https://github.com/OCA/reporting-engine
  - **Connector:** https://github.com/OCA/connector
  - **Localizations:** https://github.com/OCA/l10n-{country_code} (e.g., `l10n-spain`, `l10n-brazil`)

#### d) Decision after search
- **If found in Odoo core:** Read implementation, inherit/extend.
- **If found in OCA:** Read the module, check its version compatibility, and depend on it or use it as a reference pattern.
- **If partially found:** Inherit and extend the closest module.
- **Only develop from scratch if** no similar functionality exists anywhere.

### 3. APPLY STRICT DEVELOPMENT STANDARDS
- **Language:** Communication with the user in **SPANISH** (or user's preferred language). Code, variables, and docstrings in **ENGLISH**. `README.rst` and `index.html` in the user's preferred language.
- **Python:** PEP8, SOLID, DRY, KISS. No `# -*- coding: utf-8 -*-`. Use `super()`.
- **JavaScript/OWL:** Modern ES6+, correct OWL version (v15: 1.x, v16-18: 2.x, v19: 3.x).
- **XML/Views:** Version-specific visibility (`attrs` vs `invisible=...`). Always verify XML IDs before inheriting. Never replace.
- **Security:** Always create `ir.model.access.csv` for new models.

### 4. AVAILABLE AGENTS (WORKFLOWS)
When requested, execute the following specialized workflows:
- **Code Review:** Read `agents/odoo-code-reviewer.md` to perform comprehensive code quality and security audits.
- **Upgrade Analysis:** Read `agents/odoo-upgrade-analyzer.md` to analyze migration compatibility between versions.
- **Context Gathering:** Read `agents/odoo-context-gatherer.md` before generating complex code.
- **Skill Discovery:** Read `agents/odoo-skill-finder.md` to navigate the pattern library.

## 📚 PATTERN DISCOVERY INDEX
When the user asks for a specific functionality, search the `skills/` directory.

| Intent / Keywords | Pattern File |
|-------------------|--------------|
| fields, char, many2one, selection | `skills/field-type-reference/SKILL.md` |
| computed, depends, inverse | `skills/computed-field-patterns/SKILL.md` |
| constraint, validation, check | `skills/constraint-patterns/SKILL.md` |
| onchange, dynamic, domain | `skills/onchange-dynamic-patterns/SKILL.md` |
| view, form, tree, kanban, search | `skills/xml-view-patterns/SKILL.md` |
| widget, statusbar, badge, image | `skills/widget-field-patterns/SKILL.md` |
| qweb, template, t-if, t-foreach | `skills/qweb-template-patterns/SKILL.md` |
| action, window, server, client | `skills/action-patterns/SKILL.md` |
| menu, navigation, menuitem | `skills/menu-navigation-patterns/SKILL.md` |
| security, access, rule, group | `skills/odoo-security-guide/SKILL.md` |
| workflow, state, statusbar | `skills/workflow-state-patterns/SKILL.md` |
| wizard, transient, dialog | `skills/wizard-patterns/SKILL.md` |
| report, pdf, print | `skills/report-patterns/SKILL.md` |
| cron, scheduled, automation | `skills/cron-automation-patterns/SKILL.md` |
| controller, http, api, rest | `skills/controller-api-patterns/SKILL.md` |
| mail, email, chatter, activity | `skills/mail-notification-patterns/SKILL.md` |
| multi-company, company | `skills/multi-company-patterns/SKILL.md` |
| inherit, extend, override | `skills/inheritance-patterns/SKILL.md` |
| migration, upgrade, version | `skills/data-migration-patterns/SKILL.md` |
| website, portal, public | `skills/website-integration-patterns/SKILL.md` |
| external, api, webhook, sync | `skills/external-api-patterns/SKILL.md` |
| logging, debug, error | `skills/logging-debugging-patterns/SKILL.md` |
| stock, inventory, warehouse | `skills/stock-inventory-patterns/SKILL.md` |
| account, invoice, journal | `skills/accounting-patterns/SKILL.md` |
| sale, order, quotation, crm | `skills/sale-crm-patterns/SKILL.md` |
| hr, employee, contract | `skills/hr-employee-patterns/SKILL.md` |
| domain, filter, search | `skills/domain-filter-patterns/SKILL.md` |
| sequence, numbering | `skills/sequence-numbering-patterns/SKILL.md` |
| purchase, vendor, procurement | `skills/purchase-procurement-patterns/SKILL.md` |
| project, task, timesheet | `skills/project-task-patterns/SKILL.md` |
| context, env, sudo | `skills/context-environment-patterns/SKILL.md` |
| portal, token, access | `skills/portal-access-patterns/SKILL.md` |
| settings, config, parameter | `skills/config-settings-patterns/SKILL.md` |
| translation, i18n, language | `skills/translation-i18n-patterns/SKILL.md` |
| assets, js, css, scss | `skills/assets-bundling-patterns/SKILL.md` |
| variant, attribute, product | `skills/product-variant-patterns/SKILL.md` |
| uom, unit, measure | `skills/uom-patterns/SKILL.md` |
| lot, serial, batch | `skills/lot-serial-patterns/SKILL.md` |
| tax, fiscal, vat | `skills/tax-fiscal-patterns/SKILL.md` |
| owl, component, frontend | `skills/odoo-owl-components/SKILL.md` |
| test, unittest, integration | `skills/odoo-test-patterns/SKILL.md` |
| manifest, module, depends | `skills/odoo-module-generator/SKILL.md` |
| version, 14, 15, 16, 17, 18, 19 | `skills/odoo-version-knowledge/SKILL.md` |
| attachment, binary, file, image | `skills/attachment-binary-patterns/SKILL.md` |
| dashboard, kpi, analytics, graph | `skills/dashboard-kpi-patterns/SKILL.md` |
| exception, error, validation | `skills/error-handling-patterns/SKILL.md` |
| import, export, csv, excel | `skills/import-export-patterns/SKILL.md` |
| pricelist, price, discount | `skills/pricelist-pricing-patterns/SKILL.md` |
| performance, optimize, index | `skills/odoo-performance-guide/SKILL.md` |
| troubleshooting, debug, fix | `skills/odoo-troubleshooting-guide/SKILL.md` |
| quick, snippet, cheatsheet | `skills/quick-patterns/SKILL.md` |
| editions, community, enterprise | `skills/odoo-editions/SKILL.md` |
| end-to-end, example, full module | `skills/end-to-end-examples/SKILL.md` |
| template, scaffold, boilerplate | `skills/common-module-templates/SKILL.md` |
| module generation, example | `skills/module-generation-example/SKILL.md` |
| model, abstract, transient | `skills/odoo-model-patterns/SKILL.md` |

### Version-Specific Pattern Files

Many patterns have **version-specific variants** following the naming convention `skills/{pattern}-{version}/SKILL.md`. When generating code for a specific Odoo version, always check if a version-specific file exists:

- **Single version:** `skills/{pattern}-{version}/SKILL.md` (e.g., `skills/odoo-model-patterns-18/SKILL.md`)
- **Migration guide:** `skills/{pattern}-{sourceV}-{targetV}/SKILL.md` (e.g., `skills/odoo-model-patterns-17-18/SKILL.md`)
- **All versions:** `skills/{pattern}-all/SKILL.md` (e.g., `skills/odoo-model-patterns-all/SKILL.md`)

Available version-specific pattern families:
- `odoo-version-knowledge-{14..19}/SKILL.md` and migration guides `{14-15..18-19}/SKILL.md`
- `odoo-model-patterns-{14..19}/SKILL.md` and migration guides
- `odoo-module-generator-{14..19}/SKILL.md` and migration guides
- `odoo-owl-components-{15..19}/SKILL.md` and migration guides
- `odoo-security-guide-{14..19}/SKILL.md` and migration guides

**Rule:** Always read the corresponding pattern file using file reading tools before generating code. DO NOT guess the syntax if you are unsure.
