# Phase 8 - Plugins, Events, and Cross-Instance

## Objective
Enable extensibility and multi-instance coordination required by P1.

## Scope
- Plugin runtime for functional plugins
- Previewer and preloader plugin hooks
- Plugin package UX: install/list/update/remove (CLI-compatible)
- Event bus for cross-window/app-instance messages
- Persisted message-type subscriptions
- Cross-instance yank/paste and operation hooks (rename/move/delete/trash)

## Implementation Steps
1. Define plugin manifest, versioning, and capability permissions.
2. Build sandboxed plugin execution process with timeout/kill policies.
3. Implement plugin registry and package lifecycle commands.
4. Build event bus transport (local IPC) with typed payload schema.
5. Implement cross-instance yank buffer service and conflict rules.
6. Add operation hooks and auditing for destructive actions.

## Deliverables
- Plugin runtime and package management flows
- Stable event bus with persistence for selected message types
- Cross-instance clipboard/yank integration
- Hook system for rename/move/delete/trash events

## Exit Criteria
- Plugin failure cannot crash host app
- Plugin package operations are deterministic and observable
- Cross-instance actions remain coherent under concurrent use
- Event subscription persistence survives restart

## Risks and Mitigation
- Risk: plugin trust and security exposure.
- Mitigation: permission model, constrained APIs, signed package option.
- Risk: IPC race conditions.
- Mitigation: ordered message IDs and idempotent handlers.
