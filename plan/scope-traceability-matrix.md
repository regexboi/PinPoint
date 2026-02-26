# Scope Traceability Matrix

## Purpose
Map every requested feature to a phase so implementation stays complete and auditable.

## Rule
Any change to the feature definition or UX behavior in this matrix requires explicit product-owner approval.

## P0 Core Mapping
1. 3-pane layout (parent tree/current list/preview, resizable ratios) -> Phase 3
2. Keyboard-first navigation (open/back/forward/jump/reveal) -> Phase 4
3. Multi-tab support (create/close/switch/reorder/swap) -> Phase 3
4. File list controls (hidden/symlink/sort/reverse/dirs-first/line mode) -> Phase 4
5. Selection model (single/toggle-all/visual-range) -> Phase 4
6. File operations (open/open-with/copy/cut/paste/link/hardlink/create/rename/delete) -> Phase 5
7. Incremental find/filter with next/prev -> Phase 6
8. Search (filename `fd`, content `rg`, selectable results) -> Phase 6
9. Preview pane (text/media/docs, scroll/wrap/tab width) -> Phase 7
10. Async task manager (progress/queue/cancel/log) -> Phase 5
11. Metadata inspector spotter (copyable fields) -> Phase 7
12. Shell action from current directory/selection -> Phase 7

## P1 Advanced Mapping
1. Preview preload/cache for image/video/pdf/archive -> Phase 7
2. Preview adapter strategy with robust fallbacks -> Phase 7
3. Plugin runtime with previewer/preloader hooks -> Phase 8
4. Plugin package UX install/list/update/remove -> Phase 8
5. Event bus cross-window/app-instance with persisted message types -> Phase 8
6. Cross-instance yank/paste and operation hooks -> Phase 8
7. VFS support starting with SFTP profiles -> Phase 9
8. Configurable keymap layers -> Phase 9
9. External CLI/scripting bridge -> Phase 9

## P2 UX Mapping
1. Native macOS glass/vibrancy with purple accent -> Phase 10
2. Command palette for all actions -> Phase 10
3. Breadcrumb/path bar with quick jump -> Phase 10
4. Side inspector rich metadata/permissions/tags/optional git status -> Phase 10
5. Batch rename with live preview/regex/validation -> Phase 10
6. Transfer center HUD with queue/throughput/ETA/retries/failures -> Phase 10
7. Enhanced Quick Look with smooth scrubbing -> Phase 10
8. Motion system with subtle performance-tuned animations -> Phase 10

## Ownership and Change Handling
- Implementation details may be adapted by engineers to improve quality.
- Scope and UX intent must remain fixed unless approved by product owner.
- If a requested item is blocked, phase notes must include blocker and recovery plan.
