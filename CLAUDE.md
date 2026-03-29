# CLAUDE.md - Repository Guide for AI Assistants

## Repository Overview

This is the **PublicStream308/PublicStream308** GitHub profile repository, owned by the creator of DairdCoin. It currently serves as a profile README and placeholder for future project code.

## Current State

The repository is minimal with no application source code yet. It contains:

```
PublicStream308/
├── .github/
│   └── workflows/
│       └── codeql-analysis.yml   # CodeQL security scanning (needs language config)
├── CLAUDE.md                      # This file
└── README.md                      # GitHub profile README
```

## Key Files

| File | Purpose |
|------|---------|
| `README.md` | GitHub profile page content (DairdCoin creator intro) |
| `.github/workflows/codeql-analysis.yml` | CodeQL static analysis workflow; language matrix is currently empty and needs to be populated when source code is added |

## Vela and Bloom Components

**Not yet present in this repository.** The user has referenced Vela and Bloom as components related to a Raspberry Pi project. When these are added, this section should be updated with:

- File locations and directory structure
- Purpose and responsibilities of each component
- Inter-component communication patterns
- Hardware/GPIO dependencies
- Configuration and environment variables

## CI/CD

- **CodeQL Analysis**: Configured to run on pushes and PRs to `main`, plus a weekly schedule (Sundays 18:39 UTC). Currently uses outdated GitHub Actions v1/v2 — should be upgraded to v3+ when the workflow is next updated.
- **Language matrix**: Empty (`[]`) — must be updated to include the project's languages (e.g., `python`, `javascript`, `cpp`) once source code is added.

## Development Conventions

### Branching

- Default branch: `main`
- Feature branches should follow the pattern: `feature/<description>` or `claude/<task-description>`

### When Adding Code to This Repository

1. Add a `.gitignore` appropriate for the languages used
2. Update the CodeQL workflow `language` matrix
3. Update this CLAUDE.md with:
   - Build and run instructions
   - Test commands and conventions
   - Architecture and component documentation
   - Environment setup requirements (especially for Raspberry Pi)
   - Any secrets or config files that should never be committed

## Raspberry Pi Notes

The owner runs projects on a Raspberry Pi. When Pi-specific code is added, document:

- Target Pi model and OS version
- Required system packages and dependencies
- GPIO pin assignments and hardware connections
- Service/daemon configuration (systemd units, etc.)
- How to deploy and update code on the Pi

## For AI Assistants

- This repo has almost no code yet — do not assume files exist without checking
- The owner is interested in DairdCoin and cryptocurrency-related projects
- When adding features, keep Raspberry Pi resource constraints in mind (limited RAM, CPU, storage)
- Always check the current repo state before making assumptions about structure
