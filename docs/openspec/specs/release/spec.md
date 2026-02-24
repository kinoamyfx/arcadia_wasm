# release Specification

## Purpose
Define the v1.0.0 release charter (scope, non-goals, acceptance gates, and verification evidence) so contributors can make consistent trade-offs and prevent scope creep.

## Requirements
### Requirement: v1.0.0 Release Charter
The project MUST define a v1.0.0 release charter that clearly states scope, non-goals, KPIs/SLIs, and acceptance criteria.

#### Scenario: Scope clarity
- **WHEN** contributors plan or implement work for `v1.0.0`
- **THEN** they MUST use this charter to decide Must/Should/Could scope
- **AND THEN** they MUST not expand v1.0.0 scope beyond Must without creating a new change proposal

#### Scenario: Acceptance gating
- **WHEN** the team claims `v1.0.0` is ready
- **THEN** all acceptance criteria in this charter MUST be satisfied

### Requirement: v1.0.0 UI Art Direction Deliverable
The project MUST ship a cohesive UI art direction baseline for v1.0.0, including a style guide and implementation in key screens.

#### Scenario: Style guide exists
- **WHEN** v1.0.0 is prepared for release
- **THEN** the team MUST provide a UI style guide that defines colors, typography, icon style, panel materials, and motion rules

#### Scenario: Key screens match the style
- **WHEN** a player uses the v1.0.0 client
- **THEN** the main menu, settings, inventory (carried/safe box), dungeon HUD, and loot prompts MUST follow the style guide
