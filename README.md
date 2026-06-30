# safe-guardian
A safe security layer plugin for OpenClaw that intercepts dangerous tool calls (exec, write, edit) through multi-layer blacklist/whitelist filtering and intent validation with comprehensive audit logs.

## Social Automation Guardrail Example

Use Safe Guardian as a review gate for account-changing social automation plugins. For example, an OpenClaw workspace can allow read-only TweetClaw tools for search, media review, and follower export while requiring explicit user approval before post or reply actions run.

A useful policy should log:

- Target account or handle
- Action type, such as post or reply
- Final text or media summary shown to the user
- Approval timestamp and approving user

Treat missing approval, changed content after approval, or an unknown target account as blocked.
