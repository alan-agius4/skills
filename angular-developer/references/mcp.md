# Angular CLI MCP Server

The Angular CLI includes a Model Context Protocol (MCP) server that enables AI assistants (like Cursor, Gemini CLI, JetBrains AI, etc.) to interact directly with the Angular CLI. It provides tools for project analysis, guided migrations, and running builds/tests.

## Available Tools (Default)

When the MCP server is enabled, AI agents have access to the following tools:

| Name                        | Description                                                                                               |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------- |
| `ai_tutor`                  | Launches an interactive AI-powered Angular tutor.                                                         |
| `devserver_start`           | Asynchronously starts a dev server (`ng serve`). Returns immediately.                                     |
| `devserver_stop`            | Stops the dev server.                                                                                     |
| `devserver_wait_for_build`  | Returns the logs of the most recent build in a running dev server.                                        |
| `get_best_practices`        | Retrieves the Angular Best Practices Guide (crucial for standalone components, typed forms, etc.).        |
| `list_projects`             | Lists all applications and libraries in the workspace by reading `angular.json`.                          |
| `onpush_zoneless_migration` | Analyzes code and provides a plan to migrate it to `OnPush` change detection (prerequisite for zoneless). |
| `run_target`                | Executes a configured target.                                                                             |
| `search_documentation`      | Searches the official documentation at `https://angular.dev`.                                             |

## Configuration

> [!IMPORTANT]
> Configuring the Angular CLI MCP server in an IDE or agent host is a user-managed step. Do not create or modify IDE or agent configuration files automatically.

If the user asks how to enable the Angular CLI MCP server, direct them to the [official Angular MCP Server setup guide](https://angular.dev/ai/mcp), which covers host configuration for Antigravity IDE, Gemini CLI, Cursor, VS Code, and other clients using `ng mcp`.

## Command Options

The MCP server supports the following CLI flags when configured by the user:

- `--read-only`: Only registers tools that do not modify the project.
- `--local-only`: Only registers tools that do not require an internet connection.
