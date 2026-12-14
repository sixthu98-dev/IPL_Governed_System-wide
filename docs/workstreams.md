# Workstreams

## Repository and deployment baseline

Establish source ownership, data classification, branch protection, environment
policy, checksum collection, and promotion evidence.

## Runtime architecture

Implement and verify provider-neutral runtime contracts for:

- LangGraph checkpoint interruption and resume;
- OpenAI approval interruptions through run state;
- Google ADK function confirmation and resumable runner sessions.

## Native conformance

Preserve native framework behavior and test missing SDK dependencies as explicit
skipped cases. Test success must not represent a missing package as success.

## Staging E2E

Exercise:

- environment configuration;
- staging credentials;
- SSO connection and tenant mapping;
- lifecycle and interruption behavior;
- artifact digest validation; and
- independent approval evidence.

## Enterprise architecture

Document cloud evolution as a staged provider-neutral implementation. Proposed
adapters and roadmap items remain non-production until acceptance evidence exists.
