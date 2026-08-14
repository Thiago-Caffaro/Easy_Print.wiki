# Contributing

The repository `CONTRIBUTING.md` is the normative workflow. This page adds project-specific orientation.

## Before implementation

1. Choose an accepted Issue from the Project.
2. Verify its outcome, non-goals, dependencies, and printer/CUPS validation needs.
3. Move it to `In progress` only when work actually begins.
4. Record an ADR proposal before changing a major boundary.

## Pull-request shape

- One cohesive outcome; avoid splitting a vertical slice into administrative micro-PRs.
- Link the Issue and preserve its acceptance criteria.
- Include automated results and safe manual evidence.
- Identify CUPS compatibility, security, retention, localization, and documentation impact.
- Keep the PR draft until it is complete enough to review.

## Printer evidence

Do not print to physical hardware without explicit authorization. When authorized, use the smallest safe document, avoid personal content, record the queue/driver/CUPS versions, and update the compatibility matrix without claiming untested options.

## Documentation updates

- README: public promise or onboarding change.
- Wiki: cross-cutting architecture/operations change.
- ADR: a durable decision and its tradeoffs.
- Issue/PR: implementation plan and review evidence.
- Tests/fixtures: executable external-format and behavior contracts.

