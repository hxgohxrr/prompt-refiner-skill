# Example: Feature request for a coding agent

## User's initial request

"Add notifications to my app."

## Good follow-up questions

- "What kind of notifications: in-app, push, email, or a combination?"
- "What events should trigger them?"
- "Does the app already have authentication and a backend?"
- "Should users be able to configure notification preferences?"

## Example final prompt

You are a senior software engineer working inside an existing application.

### Objective
Implement an extensible notification system that informs users about the events they have selected.

### First steps
1. Inspect the repository, architecture, existing notification-related code, and project instructions.
2. Identify the current authentication, data, and messaging infrastructure.
3. Summarize the implementation approach before making broad architectural changes.

### Requirements
- Support the notification channels confirmed by the user.
- Trigger notifications only for the agreed events.
- Respect user preferences and notification permissions.
- Prevent duplicate notifications where practical.
- Handle delivery failures and provide useful logs.
- Keep secrets and credentials out of source control.

### Constraints
- Preserve existing conventions and unrelated functionality.
- Do not introduce a new paid service without approval.
- Do not claim a notification was delivered unless delivery is confirmed by the available provider.

### Validation
- Add or update tests for triggers, preferences, and failure cases.
- Run relevant tests and report their actual results.

### Final handoff
Summarize files changed, behavior implemented, tests run, configuration still required, and known limitations.
