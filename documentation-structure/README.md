# Documentation Structure

This folder contains the template for organizing project documentation in the Bedrock Framework.

---

## The "Bedrock" Concept

Your documentation folder is the foundation ("bedrock") that everything else builds upon. If your documentation is complete and unambiguous, Claude Code can generate the implementation perfectly.

---

## Folder Structure

```
Documentation/
├── Overviews and Summaries/     # Specifications and reference docs
│   ├── Master-Overview.md       # The PRD for your entire project
│   ├── [Feature Name]/          # One folder per feature
│   │   ├── PRD.md               # Product requirements
│   │   ├── Mockups/             # Visual mockups
│   │   └── Specification.md     # Technical spec (from Phase 2)
│   └── ...
│
├── Projects/                    # Implementation tracking
│   ├── [Feature Name]/          # One folder per feature being built
│   │   ├── Implementation-Plan.md
│   │   ├── Phase-1-Summary.md
│   │   ├── Phase-2-Summary.md
│   │   └── ...
│   └── ...
│
└── Bugs and Issues/             # Issue tracking
    ├── Issue-001-[Description].md
    ├── Issue-002-[Description].md
    └── ...
```

---

## Folder Purposes

### Overviews and Summaries

This is where specifications live. Each feature gets a subfolder containing:

- **PRD.md** — The product requirements document from Phase 1
- **Mockups/** — Screenshots of visual mockups
- **Specification.md** — The detailed technical spec from Phase 2
- Any other reference material for this feature

You may also have project-wide documents:
- **Master-Overview.md** — High-level description of the entire project
- **Core-Logic-Spec.md** — Shared business logic and calculations
- **Design-System-Reference.md** — UI patterns and styling conventions

### Projects

This is where implementation tracking lives. Each feature being built gets a subfolder containing:

- **Implementation-Plan.md** — The phase-based plan from Phase 2
- **Phase-X-Summary.md** — Summary of what was built in each phase
- **Team-Update.md** (optional) — Current status for team communication

### Bugs and Issues

This is where bug documentation lives. Each issue gets its own file:

- **Issue-XXX-[Brief-Description].md**

Include:
- Description of the issue
- Steps to reproduce
- Expected vs actual behavior
- Screenshots or error messages
- Resolution (once fixed)

---

## Naming Conventions

**Folders:** Use Title Case with spaces (`Overviews and Summaries`, `Feature Name`)

**Files:** Use Title-Case-With-Dashes (`Implementation-Plan.md`, `Phase-1-Summary.md`)

**Issues:** Use `Issue-XXX-Description.md` format with sequential numbering

---

## How to Use the Template

1. Copy the `template/` folder to your project:
   ```bash
   cp -r template/ /your/project/Documentation/
   ```

2. Create your Master Overview in `Overviews and Summaries/`

3. For each new feature:
   - Create a folder in `Overviews and Summaries/[Feature Name]/`
   - Add PRD and mockups (Phase 1)
   - Add specification (Phase 2)
   - Create a folder in `Projects/[Feature Name]/`
   - Add implementation plan (Phase 2)
   - Add phase summaries as you complete each phase (Phase 3)

---

## What Goes Where: Quick Reference

| Document Type | Location |
|--------------|----------|
| PRD | `Overviews and Summaries/[Feature]/PRD.md` |
| Mockups | `Overviews and Summaries/[Feature]/Mockups/` |
| Specification | `Overviews and Summaries/[Feature]/Specification.md` |
| Implementation Plan | `Projects/[Feature]/Implementation-Plan.md` |
| Phase Summary | `Projects/[Feature]/Phase-X-Summary.md` |
| Bug Report | `Bugs and Issues/Issue-XXX-Description.md` |
| Master Overview | `Overviews and Summaries/Master-Overview.md` |
