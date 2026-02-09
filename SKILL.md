---
name: xcode-mcp
description: Operational reference for Xcode MCP tools, tabIdentifier workflow, and connection troubleshooting.
---

# Xcode MCP

## What this skill does

Use this skill as a practical guide for working with Xcode MCP tooling:
- project browsing in Xcode navigator context
- build/test execution through MCP
- diagnostics and issue triage
- SwiftUI preview rendering
- recovery when MCP connection fails

## Available tools

### Workspace discovery
- `xcode_XcodeListWindows`: lists open Xcode windows and returns workspace metadata.

### Project browsing and search
- `xcode_XcodeLS`: lists files/folders in project navigator paths.
- `xcode_XcodeRead`: reads file contents from project paths.
- `xcode_XcodeGlob`: file matching with wildcard patterns.
- `xcode_XcodeGrep`: regex search across project files.

### Editing and file operations
- `xcode_XcodeWrite`: create/overwrite a file.
- `xcode_XcodeUpdate`: replace text in an existing file.
- `xcode_XcodeMV`: move/rename/copy in project navigator.
- `xcode_XcodeRM`: remove files/directories.
- `xcode_XcodeMakeDir`: create directories/groups.

### Build, tests, and diagnostics
- `xcode_BuildProject`: build active scheme.
- `xcode_GetBuildLog`: fetch build logs and issues.
- `xcode_RunAllTests`: run all tests in active test plan.
- `xcode_RunSomeTests`: run selected tests by identifier.
- `xcode_GetTestList`: list all available tests.
- `xcode_XcodeListNavigatorIssues`: read Issue Navigator problems.
- `xcode_XcodeRefreshCodeIssuesInFile`: refresh diagnostics for one file.

### Runtime and docs helpers
- `xcode_RenderPreview`: render a SwiftUI preview snapshot.
- `xcode_ExecuteSnippet`: run a Swift snippet in file context.
- `xcode_DocumentationSearch`: semantic search in Apple docs.

## Standard workflow

1. Start with `xcode_XcodeListWindows`.
2. Capture the returned `tabIdentifier`.
3. Pass that `tabIdentifier` to all Xcode MCP calls.
4. Use read/search tools for exploration.
5. Use build/test tools for validation.
6. Use build log and issue tools for triage.

## Troubleshooting

If `xcode_XcodeListWindows` fails, check:
- Xcode is running.
- A project/workspace window is open.
- MCP bridge/session is healthy.

Recovery sequence:
1. Open (or refocus) Xcode with a project window.
2. Retry `xcode_XcodeListWindows`.
3. If it still fails, restart the MCP bridge/session and retry.

## Notes

- Paths are Xcode project navigator paths, not raw filesystem paths.
- Most tools require a valid `tabIdentifier`.
- Prefer Xcode MCP tools over shell commands for project-aware operations.
