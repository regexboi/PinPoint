# Phase 3 - Three-Pane UI and Tabs

## Objective
Ship the structural UI shell for P0: parent tree pane, current directory list pane, and preview pane, plus multi-tab management.

## Scope
- Three-pane layout with adjustable splitter ratios
- Parent tree browsing and current directory list rendering
- Preview placeholder area with state wiring
- Tab create/close/switch/reorder/swap behavior
- Keyboard focus management across panes/tabs

## Implementation Steps
1. Build pane container using performant split view primitives.
2. Implement parent tree pane using lazy loading nodes.
3. Implement current directory list pane with virtualized row rendering.
4. Add preview pane state binding and loading states.
5. Create tab bar model and drag-based reorder/swap logic.
6. Add keyboard focus ring and active pane indicators.

## Deliverables
- Fully working three-pane window with resizable ratios
- Multi-tab interactions and keyboard switching
- Focus model integrated with state store

## Exit Criteria
- Panes resize smoothly on large windows and small widths
- Tab operations behave predictably with no state corruption
- Keyboard focus changes are visible and deterministic
- Performance remains responsive with large folders

## Risks and Mitigation
- Risk: SwiftUI list performance at scale.
- Mitigation: AppKit interop for heavy list rendering if needed.
- Risk: split view persistence bugs.
- Mitigation: ratio persistence with validity checks.

