# Phase 4 - Navigation, Selection, and List Controls

## Objective
Implement keyboard-first directory traversal and list behavior controls to complete core file-manager ergonomics.

## Scope
- Open/back/forward/jump/reveal target path
- Hidden file toggle
- Symlink display mode
- Sorting mode, reverse sort, dirs-first
- Line mode rendering options
- Selection model: single toggle, toggle-all, visual/range mode

## Implementation Steps
1. Map command registry to keyboard actions with conflict handling.
2. Implement reveal/jump path resolver with canonicalization.
3. Add list control state in tab context and persist user defaults.
4. Build selection engine supporting anchor-based range logic.
5. Add UI affordances for visual mode, selected counts, and state resets.
6. Ensure all actions are undo-friendly where practical.

## Deliverables
- Full keyboard navigation command set
- File list control panel or command entries
- Selection engine with deterministic behavior tests

## Exit Criteria
- Keyboard-only traversal works across panes and tabs
- Toggle-all and range selection correct under sort/filter changes
- Hidden/symlink/sort settings apply instantly without stale rows

## Risks and Mitigation
- Risk: ambiguous key handling across contexts.
- Mitigation: explicit keymap layer precedence and diagnostics.
- Risk: selection drift after dynamic refresh.
- Mitigation: stable item identity strategy.
