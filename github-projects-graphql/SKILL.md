---
name: github-projects-graphql
description: Integrate GitHub Projects V2 data with GraphQL, then enrich selected projects with repository and issue data. Use when building project dashboards, project-aware issue tools, or GraphQL-first GitHub views.
---

# GitHub Projects GraphQL

Use this skill when a project needs GitHub Projects V2 as a primary data source.

## What This Skill Covers

- loading GitHub Projects V2 through GraphQL
- mapping project items into app-friendly types
- bulk project fetches
- targeted hydration for a selected project
- deriving related repositories and repository issues

## Preferred Loading Strategy

Use two levels of fetch:

1. Bulk query:
   - fetch viewer projects
   - fetch organization projects
   - include the first page of items per project
2. Targeted hydration:
   - when a project is selected, fetch the full paginated item list for that single project
   - then derive related repositories and repository issues

This keeps the overview fast while letting the active project become complete.

## Recommended Data Model

Define typed structures for:

- connection metadata
- project
- project item
- repository graph
- repository issue
- dashboard payload

Keep raw GitHub response types separate from normalized app types.

## Query Guidance

For bulk project views:

- query `viewer.projectsV2`
- query `viewer.organizations.nodes[].projectsV2`
- include project metadata and a first page of items

For full project hydration:

- query one `ProjectV2` node by ID
- page through `items(first: 100, after: $cursor)`

## Related Repository Flow

After a project is selected:

1. collect unique `repositoryName` values from hydrated items
2. fetch repository graph details for those repositories
3. fetch repository issues for those repositories
4. reconcile repo issues against project items

That reconciliation is what lets the UI distinguish:

- already in project
- outside project

## REST + GraphQL Split

Use GraphQL for:

- projects
- project items
- project structure

Use REST when it is simpler for:

- repository issue lists
- issue creation
- issue state updates
- labels

## Refresh Pattern

Support both:

- global refresh for dashboard metadata and project list
- selected-entity refresh for the currently focused project, repo, or issue

When a selected project refreshes, update:

- project items
- repository graph
- repository issues

in that order.

## Error Handling

Handle these separately:

- GraphQL parser/query errors
- permission errors on org projects
- secondary repository fetch failures
- stale cache cases

If organization project access fails, degrade gracefully instead of failing the whole dashboard.

## Good Defaults

- normalize project items into `draftIssue | issue | pullRequest`
- carry the GitHub content node ID when available
- keep pagination helpers reusable
- cache dashboard payloads, but never let an empty cache prevent a real GraphQL fetch
