# Phase 2 - Core Filesystem and State

## Objective
Implement robust filesystem primitives and navigation state models required by pane rendering and keyboard workflows.

## Scope
- Path normalization and security-scoped access behavior where applicable
- Directory listing service with metadata enrichment
- File watcher integration for refresh and invalidation
- Navigation history model (back/forward/jump)
- Tab session state model and persistence hooks

## Implementation Steps
1. Build filesystem service abstraction with local filesystem backend.
2. Implement directory read pipeline with pagination/lazy metadata load.
3. Add watcher service (FSEvents/Dispatch sources) with debounced updates.
4. Build navigation state machine with deterministic back/forward behavior.
5. Define tab state model and serialization contracts.
6. Add failure taxonomy for permission errors, broken links, missing files, and IO failures.

## Deliverables
- `FileCore` service APIs with tests
- Watcher-driven refresh events
- History and tab-state reducers
- Error mapping and user-visible error model

## Exit Criteria
- Fast directory changes in test fixtures without UI freeze
- Back/forward correctness verified by tests
- Session restore can rebuild tabs and paths
- Broken symlink and permission errors handled predictably

## Risks and Mitigation
- Risk: watcher storms on large directory churn.
- Mitigation: coalescing and stale update drop policy.
- Risk: metadata lookups causing stalls.
- Mitigation: staged metadata loading and cancellation.

