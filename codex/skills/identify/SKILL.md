---
name: identify
description: Tell Usercase who is signed in — the agent finds the signed-in user and sign-out in the site's code, suggests Usercase.identify and reset with a user ID and traits like plan, and adds them after the user approves. Use when the user wants to ask only signed-in users or people on a plan, or to see who each visit was.
---

Call the `instructions` tool of the `usercase` MCP server with `command` set to `identify`. Then follow the instructions it returns, as the user's request.
