# Phase 6 - Find, Filter, and Search

## Objective
Add high-speed in-list find/filter and full search workflows for filenames and file contents.

## Scope
- Incremental find/filter in current list
- Next/previous navigation through matches
- Filename search (`fd` style)
- Content search (`rg` style)
- Selectable search results and navigation back to context

## Implementation Steps
1. Implement in-list incremental matcher with debounced input.
2. Add match index navigation (next/prev) and highlight behavior.
3. Build process adapters for `fd` and `rg` with cancellation support.
4. Parse and normalize search output into domain models.
5. Implement search results view and selection jump behavior.
6. Add fallback behavior if CLI tools are unavailable.

## Deliverables
- Interactive list filtering/find experience
- Asynchronous filename/content search services
- Search results panel integrated with tab navigation

## Exit Criteria
- Large search runs stay cancellable and non-blocking
- Result selection consistently reveals exact path/location
- Missing `fd`/`rg` tools produce clear guidance and fallback paths

## Risks and Mitigation
- Risk: huge result sets causing memory spikes.
- Mitigation: streaming parse and virtualized result rendering.
- Risk: shell command injection risk from user input.
- Mitigation: strict argument escaping and no shell interpolation.
