# Phase 7 - Preview, Spotter, and Shell Actions

## Objective
Ship a robust preview and metadata experience with operational shell integration.

## Scope
- Preview pane for text/media/docs
- Preview scroll behavior, wrap toggle, tab width control
- Metadata inspector (spotter) with copyable fields
- Shell action from current directory/selection
- Preload/cache foundations for image/video/pdf/archive previews
- Adapter fallback strategy by environment capability

## Implementation Steps
1. Build preview controller with adapter protocol per content type.
2. Implement text preview with wrap/tab-width controls and persistent settings.
3. Add media/doc adapters using native frameworks first, external helpers second.
4. Add preview preloading and bounded cache with eviction policy.
5. Build spotter side panel with standardized metadata sections.
6. Implement shell action dispatcher with path-safe argument passing.

## Deliverables
- Functional preview pane for core file types
- Spotter inspector with copy interactions
- Shell action entry point bound to selection/context
- Adapter fallback matrix documentation

## Exit Criteria
- Preview opens quickly for common file types
- Cache reduces repeat preview latency without stale content bugs
- Metadata copying works reliably
- Shell action launches with correct working directory and selected items

## Risks and Mitigation
- Risk: preview adapter instability by machine environment.
- Mitigation: capability detection and layered fallback chain.
- Risk: large binary previews affecting responsiveness.
- Mitigation: size caps and background decoding.
