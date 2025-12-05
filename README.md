# BMAD-BDD - Behavior Driven Development Fork

This is a modified version of the [BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) optimized for **Behavior Driven Development (BDD)** practices.

## What's Different

This fork emphasizes building **user-testable features** through:

### Story-First Development
- Stories use the standard BDD format: `As a [role], I want [action], so that [benefit]`
- Acceptance criteria follow **Given-When-Then** structure for clarity and testability

### Frontend Test Gates
Each story includes a **Frontend Test Gate** section with:
- Prerequisites (app state, test user, starting conditions)
- Step-by-step manual browser testing instructions
- Clear success criteria (what the user should see)
- Feedback questions for UX validation

### Acceptance Test-Driven Development (ATDD)
The `testarch/atdd` workflow generates **failing acceptance tests before implementation**:
- Maps acceptance criteria to appropriate test levels (E2E, API, Component)
- Uses Given-When-Then format in test code
- Creates data factories and fixtures with auto-cleanup
- Provides implementation checklists for the red-green-refactor cycle

### Test-First Philosophy
- Tests define expected behavior before code is written
- Implementation is guided by making tests pass (RED → GREEN)
- Refactoring happens with confidence (tests as safety net)

## Directory Structure

```
.bmad/
├── _cfg/                  # Configuration files
├── bmm/                   # BMAD Method Module (modified)
│   ├── agents/            # AI agents (PM, Architect, SM, DEV, TEA, etc.)
│   ├── workflows/         # BDD-enhanced workflows
│   │   ├── 4-implementation/
│   │   │   └── create-story/    # BDD story templates
│   │   └── testarch/
│   │       └── atdd/            # ATDD workflow
│   ├── testarch/          # Testing knowledge base
│   └── docs/              # Documentation
```

## Key Workflows

| Workflow | Purpose |
|----------|---------|
| `create-story` | Generate stories with Frontend Test Gates |
| `atdd` | Create failing acceptance tests before implementation |
| `dev-story` | Implement stories following red-green-refactor |

## Original Project

For the full BMAD Method documentation and original implementation:
- **Repository**: https://github.com/bmad-code-org/BMAD-METHOD
- **Discord**: https://discord.gg/gk8jAdXWmj
- **YouTube**: https://www.youtube.com/@BMadCode