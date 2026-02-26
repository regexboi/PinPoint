# Phase 9 - VFS, Keymaps, and CLI Bridge

## Objective
Complete advanced interaction and remote filesystem support for power workflows.

## Scope
- VFS architecture and first backend: SFTP profiles
- Configurable keymap layers: manager/tasks/input/picker/help
- External CLI/scripting bridge for app actions

## Implementation Steps
1. Define VFS protocol surface (list/read/write/stat/move/delete).
2. Implement SFTP profile management and credential strategy via Keychain.
3. Integrate remote paths into existing tab/navigation/state models.
4. Build keymap layer resolver and user override config format.
5. Implement CLI bridge binary/entrypoint for triggering app actions.
6. Add permission and validation controls for external action invocation.

## Deliverables
- SFTP profile CRUD and remote browsing baseline
- Configurable layered keymap system
- CLI bridge commands with documentation

## Exit Criteria
- Remote browsing feels consistent with local flows
- Keymap override works without breaking defaults
- CLI bridge can execute core actions safely and predictably

## Risks and Mitigation
- Risk: remote latency degrading UX.
- Mitigation: optimistic placeholders, cancellable operations, cache windows.
- Risk: insecure credential handling.
- Mitigation: strict Keychain usage and no plaintext secret persistence.
