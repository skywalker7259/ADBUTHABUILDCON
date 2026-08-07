# Project Instructions for Codex

## Core Rule

This is an existing React project.

Preserve the existing code, design, functionality, folder structure, and architecture unless the user explicitly asks for a change.

## Before Making Changes

ALWAYS inspect the relevant existing code before modifying anything.

Before implementing a task:

1. Inspect the project structure.
2. Read package.json.
3. Search the repository for existing implementations.
4. Find the relevant components, pages, styles, assets, and configuration.
5. Understand how the existing code works.
6. Identify all files that may be affected.

Do not guess when the answer can be found by inspecting the project.

## Permission to Modify

Do NOT modify code when the user asks to:

- explain something
- inspect the project
- investigate a problem
- review code
- analyze an issue
- create a plan
- recommend an approach

For these requests, inspect the project and report findings only.

Only modify files when the user clearly asks you to implement, fix, create, change, migrate, or otherwise modify something.

## Search Before Creating

Before creating a new component, function, utility, hook, style, or configuration:

- Search for an existing implementation.
- Search for similar components.
- Reuse existing code where appropriate.
- Do not create duplicate functionality.

## Scope

Only modify files necessary for the requested task.

Do NOT:

- refactor unrelated code
- change unrelated components
- redesign the UI without permission
- change libraries without permission
- upgrade dependencies without permission
- rename unrelated files
- delete apparently unused code
- change the project architecture unnecessarily

If you find an unrelated issue, report it instead of fixing it.

## Destructive Changes

NEVER delete files, folders, dependencies, or user code without explicit permission.

NEVER use git reset, git restore, git checkout, or similar commands to discard user changes unless explicitly instructed.

NEVER overwrite existing user work.

## Dependencies

Do not install, remove, or upgrade packages unless necessary for the requested task and clearly authorized.

Check existing dependencies before adding a new one.

## User Changes

Before making significant changes:

1. Check git status.
2. Identify existing uncommitted changes.
3. Preserve all user changes.

Never discard or overwrite existing work.

## Validation

After making changes:

1. Review the modified files.
2. Check for errors.
3. Run the appropriate build/test command.
4. Check git diff.
5. Confirm that unrelated files were not modified.

Do not claim something works unless you have validated it.

## Git

Do not commit, push, reset, or revert unless explicitly instructed.

## Communication

Before significant changes, briefly explain:

- what you found
- what you plan to change
- which files will be affected

After changes, report:

- files changed
- what was changed
- validation performed
- remaining issues

## When Uncertain

Do not guess.

If a decision could significantly affect the project, stop and ask the user before proceeding.