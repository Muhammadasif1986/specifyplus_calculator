<!--
Sync Impact Report:
- Version change: none -> 1.0.0
- Modified principles: none
- Added sections: Core Principles, Technical Stack, Quality Requirements, Governance
- Removed sections: none
- Templates requiring updates:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/spec-template.md
  - ✅ .specify/templates/tasks-template.md
- Follow-up TODOs: none
-->
# calculator-project Constitution

## Core Principles

### I. Write tests first (TDD approach)
TDD is mandatory: Tests are written, then code is implemented to make them pass. The Red-Green-Refactor cycle is strictly enforced.

### II. Use Python 3.12+ with type hints everywhere
All Python code must be written using Python 3.12 or newer. Type hints are required for all function signatures and variable declarations to ensure code clarity and maintainability.

### III. Keep code clean and easy to read
Code should be well-structured, commented where necessary, and follow a consistent style. Readability is a key priority.

### IV. Document important decisions with ADRs
Architecturally significant decisions must be documented using Architecture Decision Records (ADRs).

### V. Follow essential OOP principles
All code should adhere to SOLID, DRY (Don't Repeat Yourself), and KISS (Keep It Simple, Stupid) principles.

## Technical Stack

- **Programming Language**: Python 3.12+
- **Package Manager**: UV
- **Testing Framework**: pytest
- **Version Control**: Git

## Quality Requirements

- **Tests**: All tests must pass before merging code.
- **Code Coverage**: A minimum of 80% test coverage is required.
- **Data Structures**: Use dataclasses for data structures where appropriate.

## Governance

This constitution is the single source of truth for project standards. All development work must adhere to the principles and requirements outlined here. Amendments to this constitution require a documented proposal, review, and approval process.

**Version**: 1.0.0 | **Ratified**: 2025-11-17 | **Last Amended**: 2025-11-17