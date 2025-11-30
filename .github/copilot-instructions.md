# Copilot Instructions for TradeVision

## SDLC Approach

This project follows an **Incremental Development** methodology, building from core functionality and progressively adding value-added features through well-defined increments.

---

## Requirements Documentation

### Location
All requirements are documented in `docs/requirements/`.

### File Structure
```
docs/requirements/
├── readme.md                          # Vision + JTBD + Capabilities + Features + NFRs + Increments
├── CHANGELOG.md                       # Version history for Vision, JTBD, Features, Increment scope changes
├── increment-01-<name>.md             # Implementation spec (created after Q&A complete)
├── increment-02-<name>.md
└── ...
```

### Increment Naming Convention
- Format: `increment-XX-<descriptive-name>.md`
- Example: `increment-01-core-data-fetching.md`
- Increments are numbered sequentially to indicate build order

---

## Requirements Collection Process

### Phase 1: Vision Formation

**Trigger:** User provides high-level description of what they want to build.

**Copilot's role:**
1. Ask clarifying questions about:
   - **Business requirements** - What problem are we solving? Why?
   - **Core algorithms and business logic** - How should it work?
   - **User interaction scenarios** - Who uses it and how?
   - **Target users / personas** - Who is this for?
   - **Non-goals** - What will this system explicitly NOT do?
2. Document all Q&A in the Vision section of `readme.md`
3. **Before requesting confirmation**, review the documented Vision for:
   - Gaps in information
   - Internal contradictions
   - Open questions that need resolution
4. Present findings to user and resolve any issues
5. **Explicit confirmation required** before proceeding to Phase 2

**User Scenario Formats** (use as appropriate - evolving practice):
- User Stories: `As a [user], I want [action], so that [benefit]`
- Use Cases: Step-by-step interaction flows for complex scenarios

### Phase 2: Jobs-to-be-Done (JTBD) Discovery

**Trigger:** User confirms Vision is complete.

**Purpose:** Capture the outcomes users want to achieve, bridging Vision to Capabilities.

**Copilot's role:**
1. Ask clarifying questions to identify user jobs:
   - What outcomes are you trying to achieve?
   - In what situations/contexts do these needs arise?
   - What would success look like?
2. Document each job in the JTBD section of `readme.md`
3. **Explicit confirmation required** before proceeding to Phase 3

**JTBD Format:**
```markdown
**Job [N]:** When [situation/trigger], I want to [action/motivation], so I can [outcome/benefit].
- **Frequency:** Daily | Weekly | Monthly | Occasionally
- **Importance:** Critical | Important | Nice-to-have
```

**Notes:**
- No limit on number of jobs — document as many as needed
- Jobs are NOT explicitly linked to Capabilities (implicit relationship)
- Jobs help validate that Capabilities deliver real user value

### Phase 3: Capabilities & Features Extraction

**Trigger:** User confirms JTBD is complete.

**Definitions:**
- **Capability** = What the system CAN DO at a high level (contains multiple Features)
- **Feature** = Specific user-facing functionality

**Copilot's role:**
1. Extract Capabilities from the Vision
2. Break down each Capability into Features
3. For each Feature, document:
   - Description
   - Acceptance Criteria (business-level "done" definition)
   - Dependencies on other Features (if any)
4. **Explicit confirmation required** before proceeding to Phase 4

**Feature priority** is implied by increment order (no separate prioritization scheme).

### Phase 4: Increment Planning

**Trigger:** User confirms Capabilities & Features are complete.

**Copilot's role:**
1. Propose increments (each increment = part of a Feature or complete Feature)
2. For each increment, document:
   - Name and description
   - Which Feature(s) it implements (with references)
   - Open Questions
   - Decisions Made (Q&A)
3. All increment Q&A stays in `readme.md`
4. **Explicit confirmation required** before creating implementation spec

**If increment is too complex:**
1. Highlight to user that increment scope may be too large
2. Offer options (split into smaller increments, reduce scope, etc.)
3. Get explicit decision from user
4. Execute the decision

---

## "Prepare for Implementation" Workflow

When the user asks to **prepare for increment implementation**, Copilot must follow this workflow:

### Step 1: Context Review
1. Read `docs/requirements/readme.md` for project vision and current increment details
2. Review previously completed increment specs (`increment-XX-*.md`) to understand:
   - Established patterns and conventions
   - Interfaces and data models to integrate with
   - Technical decisions that constrain or guide new work
   - Dependencies already in use

### Step 2: Open Questions Resolution
1. Review the **Open Questions** section for the current increment
2. Present questions to the user one-by-one or grouped logically
3. Document **both questions and answers** in the Decisions Made section
4. Format for decisions:
   ```markdown
   ### Decisions Made
   - **[YYYY-MM-DD]** Q: [Original question]  
     A: [User's answer/decision] — [rationale if provided]
   ```

### Step 3: Explicit Confirmation
1. When all questions appear resolved, Copilot must explicitly ask:
   > "All questions are resolved. Ready to create implementation spec for Increment XX: [Name]?"
2. **Wait for user's explicit confirmation** before proceeding
3. User may raise additional concerns at this point

### Step 4: Create Implementation Spec
Only after explicit confirmation, create `docs/requirements/increment-XX-<name>.md`.

The implementation spec should be **self-contained with reference link** back to `readme.md` for full traceability.

---

## readme.md Structure

```markdown
# [Project Name] Requirements

## Version
vX.Y (see CHANGELOG.md for history)

## Vision

### Problem Statement
(What problem are we solving?)

### Goals
(What do we want to achieve?)

### Non-Goals
(What will this system explicitly NOT do?)

### Target Users
(Who is this for? Personas if applicable)

### User Scenarios
(User stories and/or use cases)

### Core Business Logic
(Key algorithms, rules, workflows)

## Jobs-to-be-Done

**Job 1:** When [situation], I want to [action], so I can [outcome].
- **Frequency:** Daily | Weekly | Monthly | Occasionally
- **Importance:** Critical | Important | Nice-to-have

**Job 2:** ...

## Non-Functional Requirements
(Global NFRs: performance, security, scalability, etc.)

## Capabilities & Features

### Capability 1: [Name]
(High-level description)

#### Feature 1.1: [Name]
- **Description:** ...
- **Acceptance Criteria:** ...
- **Dependencies:** Feature X.Y (if any)

#### Feature 1.2: [Name]
...

### Capability 2: [Name]
...

## Increment Roadmap

### Increment 01: [Name]
- **Features:** 1.1, 1.2
- **Status:** Complete | In Progress | Planned

### Increment 02: [Name]
- **Features:** 2.1, 2.3 (partial)
- **Status:** Planned

## Current Increment: [Name]

### Description
(What this increment delivers)

### Features Implemented
(References to Features)

### Open Questions
- [ ] Question 1?
- [ ] Question 2?

### Decisions Made
- **[YYYY-MM-DD]** Q: [Question]  
  A: [Answer] — [rationale]
```

---

## CHANGELOG.md Structure

```markdown
# Requirements Changelog

All notable changes to Vision, Features, and Increment scope.

## [v1.1] - YYYY-MM-DD
### Changed
- Feature 2.1: Updated acceptance criteria to include...
- Increment 03: Split into 03a and 03b due to complexity

### Added
- Feature 2.4: [Name] - added based on new requirement

## [v1.0] - YYYY-MM-DD
### Added
- Initial Vision
- Capabilities 1-3 with Features
- Increment roadmap (01-05)
```

Uses semantic versioning (vX.Y):
- Major (X): Significant Vision changes
- Minor (Y): Feature additions/changes, Increment scope changes

**When to log changes:**
- Only log changes to elements from **already completed phases**
- Changes made **during an active phase** are NOT logged (unless user explicitly requests)
- Example: If working on Phase 3 (Capabilities), changes to Vision (Phase 1) should be logged; refinements to Capabilities should not

---

## Implementation Spec Structure

*(To be defined - Question 7)*

---

## Change Management

### Adding New Features After Planning Starts
- New Features CAN be added after increment planning begins
- Document the addition in CHANGELOG.md
- Update Feature list in readme.md
- Create new increment or add to existing planned increment

### Modifying Existing Requirements
- Update the relevant section in readme.md
- Log the change in CHANGELOG.md with date and rationale
- Update version number in readme.md

---

## Key Principles

1. **Incremental delivery** - Build core first, then add features progressively
2. **Document decisions** - All Q&A captured with dates for audit trail
3. **Explicit handoffs** - Never proceed to next phase without user confirmation
4. **Self-contained specs** - Implementation specs readable on their own
5. **Traceability** - Link back to source requirements
6. **Version everything** - Track changes to requirements over time
7. **English only** - All documentation, code comments, and commit messages must be in English

