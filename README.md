# xcode-mcp skill

Public skill for agents that operate through the Xcode MCP bridge.

## What you get

- A complete Xcode MCP tool inventory.
- A reliable `tabIdentifier` usage pattern.
- A quick troubleshooting flow for connection failures.

## Example prompts

- "Load `xcode-mcp` and list open Xcode windows."
- "Use `xcode-mcp` to get a `tabIdentifier`, then read a Swift file."
- "Use `xcode-mcp` to build and summarize errors."
- "Use `xcode-mcp` to run a specific test and report failures."
- "Use `xcode-mcp` to render a SwiftUI preview and summarize results."

## Standard MCP sequence

1. Call `xcode_XcodeListWindows`.
2. Extract `tabIdentifier`.
3. Include that `tabIdentifier` in every Xcode MCP call.

If window listing fails, ensure Xcode is open with a project window, then retry.
