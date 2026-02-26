# Phase 5 - File Operations and Task System

## Objective
Deliver safe, asynchronous file operations and task visibility with cancellation and logs.

## Scope
- Open and open-with picker
- Copy, cut, paste
- Symlink and hardlink creation
- Create file/folder
- Rename and delete
- Async task manager with queued jobs, progress, cancel, and log

## Implementation Steps
1. Implement operation command handlers with preflight validation.
2. Build `TaskEngine` queue with priorities, progress reporting, and cancellation tokens.
3. Add operation conflict policies (overwrite, skip, rename strategy).
4. Build task manager UI with active/queued/completed states.
5. Add structured task logs with timestamps and operation metadata.
6. Wire operation results back to list refresh and notifications.

## Deliverables
- Working operation commands for all required actions
- Task manager panel with queue and cancel
- Persistent or exportable task log format

## Exit Criteria
- Long copy/move operations remain responsive
- Cancel stops work quickly and safely
- Error cases surfaced clearly (permissions, existing paths, device boundaries)
- No silent failures in operation pipeline

## Risks and Mitigation
- Risk: partial failures in recursive operations.
- Mitigation: transactional reporting and per-item result model.
- Risk: hardlink behavior edge cases.
- Mitigation: explicit unsupported-case errors and preflight checks.
