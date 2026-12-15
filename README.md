# CCFTS: China Construction Finance & Tax Skills

**English** | [中文](README.zh-CN.md)

[![Skills](https://img.shields.io/badge/skills-97-blue)](https://github.com/philip-wong2026/china-construction-fintax-skills)
[![Validation](https://github.com/philip-wong2026/china-construction-fintax-skills/actions/workflows/validate.yml/badge.svg)](https://github.com/philip-wong2026/china-construction-fintax-skills/actions/workflows/validate.yml)
[![License](https://img.shields.io/badge/license-AGPL--3.0-orange)](LICENSE)
[![Status](https://img.shields.io/badge/version-v0.5.0--alpha-blue)](https://github.com/philip-wong2026/china-construction-fintax-skills/releases/tag/v0.5.0-alpha)

A structured set of AI-readable domain operating manuals (97 skills) for **Chinese construction enterprise finance, cost control, and taxation**. It teaches AI assistants to check monthly flash reports, tax rules, project costs, contracts, receivables, and formal memos **against construction-industry accounting and tax conventions first**, and then hand structured risk flags and review checklists to human accountants.

It is **not** accounting software, **not** a tax-filing tool, and **not** a replacement for certified accountants or tax advisors.

> **Language note:** The 97 underlying domain skill files (`skills/`), demo scenarios (`examples/`), and templates (`docs/`) are written in Chinese because they encode PRC construction accounting standards, tax circulars, and real project-unit workflows. This repository README is maintained in both English and Chinese ([中文版](README.zh-CN.md)).

![CCFTS Overview](assets/ccfts-overview.svg)

---

## What It Helps With

| Scenario | Who It's For | How to Use It |
|------|--------|--------|
| Monthly flash report pre-check | Project & HQ accountants | Upload an anonymized trial balance so the AI checks data completeness, reporting-basis consistency, and abnormal ratios before submission |
| Project operating analysis & loss early warning | Project managers, commercial & FP&A teams | Feed anonymized cost, revenue, and contract figures to run responsibility-cost variance analysis and flag margin erosion |
| Accounts receivable & collection ledger review | Project finance & collections teams | Upload an anonymized AR ledger to stratify by aging bucket and owner type and output a prioritized collection checklist |
| Cross-region VAT prepayment assessment | Tax specialists & project finance | Provide project location, contract terms, and tax calculation method to map the decision path and missing-document gaps |
| Subcontractor settlement risk review | Commercial & finance teams | Check anonymized subcontracts and settlement statements for scope alignment, owner-supplied material deductions, and retention compliance |
| Completion settlement finance & tax review | Commercial & finance teams | Compare submitted vs. approved settlement values to check revenue adjustments, contract-asset-to-AR reclassifications, retention money, and red-letter VAT invoices |
| Turning internal company know-how into AI skill packs | Digital transformation & shared service centers | Follow the `skills/` structure to codify your own company's accounting policies and review checklists into AI-readable Markdown |
| Drafting formal memos & reports | Anyone writing finance reports | Generate structured first drafts of review reports, issue explanations, or management briefings for human editing |

---

## What It Does **Not** Do

- **Does not replace finance professionals:** Assists pre-checks only; cannot replace professional judgment or approvals.
- **Does not provide formal tax opinions:** Tax filing positions must be confirmed by qualified tax personnel or licensed tax advisors.
- **Does not replace audit conclusions:** Cannot substitute for annual statutory audits, special audits, or internal audits.
- **Does not accept unredacted sensitive data:** Never upload real company names, exact live figures, original contracts, ID numbers, or bank accounts.
- **Does not guarantee identical enterprise policies:** Internal management rules vary by company; AI applies general industry conventions that must be verified against your own company handbook.
- **Requires human review:** AI output is reference material only; final decisions always belong to humans.

---

## Who It's Built For

- **Construction enterprise finance teams:** Project accountants, HQ reporting teams, and shared service center staff.
- **Commercial & cost control teams:** Site commercial managers and quantity/contract engineers.
- **Operating & financial analysts:** HQ FP&A and business analysis teams.
- **Digital transformation teams:** Teams building enterprise AI workflows and structured knowledge bases.
- **Domain experts codifying company rules for AI:** Use the skill layout here as a blueprint to turn your own firm's practices into reusable AI skill packs.

---

## How to Try It (No Coding Required)

This is a Markdown skill library, not a binary program—no software installation is required:

1. **Download the repository:** Click **Download ZIP** on GitHub and unzip it locally.
2. **Pick your entry point:**
   - Using consumer desktop/web AI assistants (Doubao, Yuanbao, etc.): open `agent-packs/` and upload a scenario pack.
   - Handling one concrete task at a time: follow `docs/quick-start-10min.md`.
   - Giving the AI your job context: open the offline [Context Builder](tools/context-builder/index.html) in your browser or fill in `docs/user-context-template.md`.
3. **Provide anonymized data + the scenario pack:** Upload the scenario folder (or paste its instructions) together with your redacted data.
4. **Verify every output:** Compare the AI's findings against your own professional judgment using `docs/manual-review-template.md`.

> **Important:** Always test with the anonymized sample data in `examples/` first before trying your own redacted files.

---

## Supported AI Tools

| Tool | Recommended Usage | Limitations |
|------|-----------|------|
| **Claude Desktop** *(Recommended)* | Upload root `SKILL.md` so Claude loads relevant skills on demand from your local clone (or connect via `mcp/`) | Requires local `git clone` before uploading `SKILL.md` |
| **Claude Code / Codex / Cursor** | Open the repository directly; the agent can read all 97 skills and scripts natively | Best for users comfortable with AI CLI / IDE tools |
| **Trae Solo** | Open the repository folder locally and point the agent to the relevant scenario | Works locally without cloud upload |
| **Doubao / Yuanbao / Web AI** | Upload individual scenario folders from `agent-packs/` with anonymized files | Best for single scenarios; not suited for loading all 97 files at once |
| **Mobile AI apps** | Paste a single scenario prompt + redacted excerpt | Simple one-off checks only |

### Claude Desktop Quick Setup (Recommended)

**1. Clone the repository locally:**
```bash
git clone https://github.com/philip-wong2026/china-construction-fintax-skills.git
```

**2. Upload `SKILL.md`:**
- Open **Claude Desktop → Settings → Skills → Upload skill**
- Drop the root `SKILL.md` file into the upload area.

**3. Start working:**
- Describe your scenario (e.g., *"Check this anonymized trial balance for monthly flash report completeness and anomalies"*).
- Claude locates your local clone and loads only the matching skill files on demand.

---

## Repository Layout

| Directory | Contents | Intended Audience |
|------|--------|---------|
| `skills/` | 97 AI-readable domain skill files (flash reports, tax, cost, contracts, collections, consolidation, analysis, management) | Finance, tax, commercial users & AI builders |
| `docs/` | Quick-start guide, non-technical guide, FAQ, review & validation templates | All users |
| `examples/` | 5 anonymized demo scenarios with inputs and expected outputs | First-time evaluators |
| `agent-packs/` | Pre-packaged scenario bundles for desktop/web AI assistants | Non-technical users |
| `mcp/` | Model Context Protocol server helpers for long-term Claude Desktop integration | Advanced users |
| `tests/` | Automated integrity, contract, and QA-pair tests | Developers |
| `scripts/` | Batch skill validation scripts | Developers |

---

## Project Status

**Current version:** `v0.5.0-alpha` (Public Alpha)

- **97 domain skills** structured and validated by automated CI checks (`scripts/validate-skills.py` & `tests/`).
- **5 anonymized demo scenarios** covering project-unit flash reports, SPV reporting basis, cross-region VAT prepayment, AR aging/collections, and intercompany/current-account cleanup.
- **What's still needed:** More anonymized real-world cases across different company types, human-vs-AI review logs (`docs/validation-log-template.md`), and feedback where local enterprise policies differ.

---

## Disclaimer

CCFTS is a Public Alpha skill library for analytical assistance, document organization, and AI agent context engineering. It does **not** provide legal, tax, audit, accounting, investment, or compliance advice. All outputs must be reviewed by qualified professionals against current laws, local tax bureau interpretations, and internal company policies before formal filing or decision-making.

## License

AGPL-3.0 — see [LICENSE](LICENSE).
