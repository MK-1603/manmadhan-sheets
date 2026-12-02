<div align="center">

# ManMadhan Sheets

### Organize data, calculate reliably, and communicate results clearly.

**A ManMadhan Production project**

![License](https://img.shields.io/badge/License-Proprietary%20%E2%80%94%20All%20Rights%20Reserved-red?style=flat-square)
![Visibility](https://img.shields.io/badge/Visibility-Private%20Project-black?style=flat-square)
![Owner](https://img.shields.io/badge/Owner-MK--1603-blue?style=flat-square)
![Ecosystem](https://img.shields.io/badge/Ecosystem-ManMadhan%20Production-blueviolet?style=flat-square)

[Overview](#overview) · [Objectives](#objectives) · [Capabilities](#planned-capabilities) · [Roadmap](#roadmap) · [Engineering](#engineering-principles)

</div>

---

> **Project stage:** Concept / Planning  
> **Implementation status:** Not yet verified  
> **Repository:** [`MK-1603/manmadhan-sheets `](https://github.com/MK-1603/manmadhan-sheets)  
> **Product category:** Spreadsheet Productivity  
> **Ecosystem:** ManMadhan Production

## Overview

ManMadhan Sheets is a proposed spreadsheet productivity platform for structured data entry, calculations, analysis, and reporting. It aims to provide a clean working environment for tables, formulas, visual summaries, and repeatable spreadsheet workflows.

This repository is the independent home for **ManMadhan Sheets**. It is maintained separately from the other ManMadhan products so that its product decisions, implementation, documentation, testing, and release history can evolve on their own.

## The Problem

Spreadsheet work can become difficult to maintain when data, formulas, and reporting conventions are inconsistent. ManMadhan Sheets aims to make common spreadsheet workflows easier to organize and understand.

## Product Direction

The product will be developed around a small set of principles:

1. **Clarity first** — make the product's purpose and primary workflows easy to understand.
2. **Useful before complex** — establish dependable core workflows before adding advanced capabilities.
3. **Privacy and security by design** — define access, data handling, and retention requirements early.
4. **Evidence-led releases** — describe only capabilities that have been implemented and verified.
5. **Maintainable engineering** — prefer clear boundaries, documented decisions, and testable components.

## Objectives

- Deliver a focused product experience for its intended audience.
- Establish a reliable and maintainable technical foundation.
- Keep product requirements and implementation decisions traceable.
- Validate quality, security, accessibility, and performance before release.
- Publish clear documentation and honest release notes.

## Planned Capabilities

The following capabilities describe the product direction. They are **proposed scope**, not a statement that these features are already implemented.

- Grid-based spreadsheet editing
- Cell values, formatting, and data types
- Formula evaluation and dependency handling
- Sorting, filtering, and structured tables
- Charts and reporting views
- Import and export workflows
- Validation and reusable templates

## Scope & Important Boundaries

- Formula correctness and data integrity take priority over visual effects.
- Import/export compatibility must be tested against representative files.
- Large-sheet performance, formula security, and safe handling of untrusted files require explicit testing.
- Automation should be permissioned and observable.

## Project Lifecycle

The project will move through explicit, reviewable stages:

| Stage | Exit condition |
|---|---|
| Planning | Problem, audience, goals, and scope are documented |
| Research | Product, technical, and risk assumptions are evaluated |
| Design | Core journeys, interaction patterns, and architecture are reviewed |
| Development | Prioritized functionality is implemented |
| Testing | Functional, security, accessibility, and performance checks are completed |
| Beta | A controlled release is evaluated with feedback |
| Production | Release criteria are met and a production version is published |
| Maintenance | Issues, dependencies, and improvements are managed |

Dates will be recorded in the ManMadhan Production registry. Planned dates and actual completion dates will be stored separately.

## Roadmap

The initial roadmap is intentionally outcome-oriented and will be refined after requirements and technical decisions are approved.

1. Define supported spreadsheet formats and use cases
2. Design workbook, sheet, cell, and formula models
3. Prototype grid editing and core formulas
4. Implement import/export and validation
5. Add charts, performance controls, and testing

## Engineering Principles

- Keep product logic separate from presentation and infrastructure concerns.
- Validate all external input at system boundaries.
- Apply least-privilege access and secure defaults.
- Never commit secrets, private keys, access tokens, or production credentials.
- Add automated tests for critical business rules and user journeys.
- Record significant architectural decisions and their trade-offs.
- Monitor errors and operational health before scaling usage.

## Architecture & Technology

The implementation architecture and technology stack have **not been declared in this README** because they must be confirmed against the approved technical design. The Technology Decision Records and architecture documentation should be updated before implementation begins.

## Repository Structure

The structure below is a suggested direction, not a description of files that already exist.

```text
manmadhan-sheets/
├── README.md
├── LICENSE                   # Proprietary — All Rights Reserved (No Cloning)
├── SECURITY.md               # Security & private reporting policy
├── .gitignore                # Secret and build artifact exclusions
├── .github/
│   └── CODEOWNERS            # Enforces @MK-1603 ownership
├── docs/
│   ├── PRD.md
│   ├── SRS.md
│   ├── TRD.md
│   ├── ARCHITECTURE.md
│   ├── ROADMAP.md
│   └── SECURITY.md
├── assets/
│   ├── branding/
│   └── screenshots/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
└── src/                    # Add when the application implementation begins
```

## Getting Started

This repository is currently being prepared at the documentation and planning stage. A verified local installation or run command will be added after the application stack, prerequisites, and development scripts are established.

When implementation begins, this section will document:

- Supported operating systems and runtime versions.
- Required dependencies and external services.
- Environment variable names and safe example values.
- Installation and local development commands.
- Database setup and migration steps, where applicable.
- Test, build, and production deployment commands.

**Do not add real credentials or secret values to this repository.**

## Quality & Release Criteria

A release should not be marked production-ready until the applicable criteria are met:

- Core acceptance criteria pass.
- Automated tests and critical manual checks pass.
- Security and dependency risks have been reviewed.
- Accessibility and responsive behavior have been checked where applicable.
- Performance has been measured against agreed targets.
- Documentation and operational instructions are current.
- Release notes identify changes, known limitations, and upgrade considerations.

## Security

This is a **private, proprietary repository** owned by **ManMadhan Production (@MK-1603)**.

- **Security Policy:** See [SECURITY.md](./SECURITY.md) for full details on access restrictions, vulnerability reporting, and credential hygiene.
- **Private Reporting:** Do **not** report security vulnerabilities in public issues. Report any concern privately to @MK-1603.
- **No Secrets in Git:** Never commit API keys, tokens, .env files, or production credentials.

## Contributing & Project Governance

This project is part of ManMadhan Production and is currently owner-led. Contribution rules, review requirements, issue templates, and release permissions will be documented before accepting external contributions.

Changes should be small, reviewable, tested, and accompanied by relevant documentation updates.

## Ownership & License

**Copyright © 2026 ManMadhan Production (@MK-1603). All Rights Reserved.**

This is a **private, proprietary project** owned and maintained exclusively by **ManMadhan Production (@MK-1603)**.

- **No Cloning or Forking:** Unauthorized cloning, forking, mirroring, or downloading of this repository is strictly prohibited.
- **No Unauthorized Use:** You may not use, copy, modify, distribute, or create derivative works from any part of this repository without explicit prior written permission from @MK-1603.
- **Full Terms:** See [LICENSE](./LICENSE).
## Project Information

| Field | Value |
|---|---|
| Product | ManMadhan Sheets |
| Category | Spreadsheet Productivity |
| Repository | `MK-1603/manmadhan-sheets` |
| Parent ecosystem | ManMadhan Production |
| Current stage | Concept / Planning |
| Project start date | To be recorded when work formally begins |
| Target release | To be announced |
| Current version | Pre-release / Not yet assigned |
| Owner | @MK-1603 (ManMadhan Production) |
| Maintainer | ManMadhan Production |
| License | Proprietary — All Rights Reserved (No Cloning) |

## Related Projects

- [ManMadhan Production](https://github.com/MK-1603/manmadhan-production) — central product showcase and project registry.
- [ManMadhan Hub](https://github.com/MK-1603/manmadhan-hub)
- [ManMadhan Progress](https://github.com/MK-1603/manmadhan-progress)
- [ManMadhan Connect](https://github.com/MK-1603/manmadhan-connect)
- [ManMadhan Intelligence](https://github.com/MK-1603/manmadhan-intelligence)
- [ManMadhan Radar](https://github.com/MK-1603/manmadhan-radar)
- [ManMadhan Docs](https://github.com/MK-1603/manmadhan-docs)
- [ManMadhan Sheets](https://github.com/MK-1603/manmadhan-sheets)

---

<div align="center">

**Part of ManMadhan Production**

*Build with clarity. Engineer with discipline. Release with confidence.*

</div>
