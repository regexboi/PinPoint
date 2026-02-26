# Phase 1 - Foundation and Architecture

## Objective
Create the project foundation, module boundaries, and engineering guardrails so all later phases can be implemented without rework.

## Scope
- Xcode workspace and Swift package/module layout
- App lifecycle skeleton
- Shared domain contracts for filesystem entities, tabs, selection, tasks, previews, and search results
- Config and preferences framework with schema versioning
- Logging, diagnostics, and metrics hooks
- Theme system foundation for glassy purple in dark/light

## Suggested Module Layout
- `AppShell`: app entry, window lifecycle, scene wiring
- `Domain`: pure models and protocols
- `FileCore`: filesystem access, watchers, path ops
- `UIComponents`: reusable panes, lists, controls
- `TaskEngine`: async job queue and cancellation
- `PreviewCore`: preview adapters and cache contracts
- `SearchCore`: filename/content search services
- `PluginCore`: plugin APIs and runtime contracts
- `Integration`: CLI bridge, event bus, external tool adapters

## Implementation Steps
1. Create workspace and targets with clear dependency direction (UI depends on domain/services, not vice versa).
2. Define core protocols for each subsystem with mockable interfaces.
3. Introduce config store with versioned schema and migration entrypoint.
4. Add structured logger and event tracing categories.
5. Build app-level dependency container for runtime wiring.
6. Add visual token system for colors, materials, spacing, corner styles, motion timings.

## Deliverables
- Compilable app shell with placeholder panes
- Documented module dependency graph
- Config schema v1 with migration test
- Logging and metrics utility wired in root app
- Theme tokens for dark/light glassy purple baseline

## Exit Criteria
- Clean build and tests passing
- Startup opens a stable shell window with no crashes
- Module boundaries enforce unidirectional dependencies
- Config migration test green

## Risks and Mitigation
- Risk: architecture over-design.
- Mitigation: implement only contracts needed for upcoming two phases.
- Risk: premature UI abstraction.
- Mitigation: keep component API minimal and evolve in place.

