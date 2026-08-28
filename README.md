# Odoo Skills

Universal Odoo development skills for AI agents, compatible with `skills.sh`. Provides fast code indexing, intelligent patterns, and strict adherence to Odoo Community Association (OCA) standards for versions 14 to 19.

**This is a standalone, maintained project** (originally forked from a community plugin, now reworked and actively maintained here).

## 🌟 Features

- **Version Awareness**: Covers Odoo 14 to 19, including breaking changes and deprecated methods.
- **OCA Standards Strict Adherence**: Enforces PEP8, DRY, KISS, and SOLID principles.
- **OWL Compatibility**: Knowledge of OWL 1.x (v15), 2.x (v16-18), and 3.x (v19).
- **Specialized Agents**: Includes 4 workflows (agents) for Context Gathering, Code Review, Upgrade Analysis, and Skill Discovery.
- **114 Skill Patterns**: Detailed copy-paste ready code snippets for every functional domain in Odoo.

## 📦 Installation

Install globally with `skills.sh`:

```bash
npx skills add nicolasramos/odoo-skills --global
```

Or for a specific project:

```bash
npx skills add nicolasramos/odoo-skills
```

## 🧠 Architecture

```text
odoo-skills/
├── SKILL.md                 # Main entrypoint for skills.sh
├── README.md                # This documentation
├── agents/                  # 4 refactored workflows
│   ├── odoo-context-gatherer.md
│   ├── odoo-code-reviewer.md
│   ├── odoo-upgrade-analyzer.md
│   └── odoo-skill-finder.md
└── skills/                  # 114 pattern files
    ├── odoo-version-knowledge.md
    ├── field-type-reference.md
    ├── xml-view-patterns.md
    └── ...
```

## 🛠️ Usage

Once installed, your AI assistant will automatically read `SKILL.md` when Odoo-related tasks are requested. The assistant will:
1. Detect your Odoo version automatically.
2. Check existing Enterprise or Community modules before reinventing the wheel.
3. Fetch the exact pattern needed from the `skills/` folder.
4. Implement the solution adhering to OCA guidelines.

## 🔄 Maintenance

This repository is maintained as a standalone project. Updates are applied directly here (not synced from an upstream fork):

- **Odoo 19**: Skills marked stable as of the September 2025 release, including all breaking changes from 18→19 (SQL builder, `models.Constraint()`, `models.Index()`, OWL 3.x, `jsonrpc`, security role refactor, UoM simplification).
- **Version-specific patterns** follow the convention `skills/{pattern}-{version}/SKILL.md`, with migration guides like `skills/{pattern}-18-19/SKILL.md`.

To contribute, open a PR against `main`.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.
