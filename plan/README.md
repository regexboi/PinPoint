# macOS File Explorer V1 Plan (Swift)

## Goal
Build a macOS-first, keyboard-first file explorer inspired by Yazi, with:
- Glassy purple visual system
- Dark and light modes only
- High performance and polished interaction as default behavior

## Product Constraints (Non-Negotiable)
- Feature scope is defined by P0, P1, and P2 from the handoff.
- Engineers may change implementation details when it improves reliability, performance, or maintainability.
- Engineers must not change product features, workflow behavior, or UX semantics without explicit approval from product owner.
- macOS is the only target platform for V1.
- Swift is the implementation language for all app layers.

## Technical Direction
- UI layer: SwiftUI-first with AppKit interop where needed for performance and native integration.
- Concurrency: Swift Concurrency (`async/await`, structured tasks, actors).
- Persistence: local config/state in JSON or SQLite (team choice per module) with migration support.
- Process integration: `Process` + pipes for CLI tools (`fd`, `rg`, optional media helpers).
- Plugin boundary: isolated runtime process model with strict contract and timeouts.
- Performance strategy: lazy rendering, incremental data loading, aggressive cancellation of stale work.

## Phase Execution Rules
- Phases are executed strictly in sequence.
- Each phase has an entry checklist, implementation scope, and exit criteria.
- Do not start the next phase until exit criteria and quality gates pass.
- If a phase uncovers hidden dependency gaps, resolve inside the phase if possible; otherwise record a blocking issue in phase notes.

## Quality Gates (Every Phase)
- Build passes on latest stable Xcode and Swift toolchain.
- Unit tests for domain logic added/updated.
- Integration tests added where process boundaries exist.
- Manual keyboard navigation verification for impacted flows.
- No known crashers introduced.
- Performance impact documented if measurable.

## Phase Index
1. [Phase 1 - Foundation and Architecture](/Users/mishca/scripts/pinpoint/plan/phase-01-foundation-and-architecture.md)
2. [Phase 2 - Core Filesystem and State](/Users/mishca/scripts/pinpoint/plan/phase-02-core-filesystem-and-state.md)
3. [Phase 3 - Three-Pane UI and Tabs](/Users/mishca/scripts/pinpoint/plan/phase-03-three-pane-ui-and-tabs.md)
4. [Phase 4 - Navigation, Selection, and List Controls](/Users/mishca/scripts/pinpoint/plan/phase-04-navigation-selection-and-list-controls.md)
5. [Phase 5 - File Operations and Task System](/Users/mishca/scripts/pinpoint/plan/phase-05-file-operations-and-task-system.md)
6. [Phase 6 - Find, Filter, and Search](/Users/mishca/scripts/pinpoint/plan/phase-06-find-filter-search.md)
7. [Phase 7 - Preview, Spotter, and Shell Actions](/Users/mishca/scripts/pinpoint/plan/phase-07-preview-spotter-and-shell-actions.md)
8. [Phase 8 - Plugins, Events, and Cross-Instance](/Users/mishca/scripts/pinpoint/plan/phase-08-plugins-events-cross-instance.md)
9. [Phase 9 - VFS, Keymaps, and CLI Bridge](/Users/mishca/scripts/pinpoint/plan/phase-09-vfs-keymaps-cli-bridge.md)
10. [Phase 10 - UX Polish, Performance Tuning, and Release Hardening](/Users/mishca/scripts/pinpoint/plan/phase-10-polish-performance-release.md)

## Scope Tracking
- [Scope Traceability Matrix](/Users/mishca/scripts/pinpoint/plan/scope-traceability-matrix.md)

## Change Control Policy
- Allowed without approval:
  - Internal refactors
  - Dependency swaps
  - Data model normalization
  - Performance optimizations
  - Test strategy adjustments
- Requires approval before implementation:
  - Feature additions/removals
  - Keyboard behavior changes that alter workflows
  - Visual/interaction changes that modify intended UX
  - Scope movement between P0/P1/P2
  - Default behavior changes (sorting, preview, selection, navigation semantics)
