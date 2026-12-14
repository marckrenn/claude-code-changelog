# Tool Description: mcp-task-check

- Name: McpTaskCheck
- Source: native-prompt-markdown-tool

## Summary

Checks the status of a background MCP task.

# Raw Prompt Text
Asks the MCP server one time for the status of a background MCP task, also of one that was stopped. Use it only when the user asks about the task: how it is going, whether it has finished, or whether a stop worked. Never use it to wait for a task or to poll it: the result comes in a task notification.
{
  "$schema": "${URL}
  "type": "object",
  "properties": {
    "task_id": {
      "description": "The id of the background task, the same as for TaskStop.",
      "type": "string"
    }
  },
  "required": [
    "task_id"
  ],
  "additionalProperties": false
}
