# Code Structure

## Intended repository layout

```text
app/
├── Application/
│   ├── Command/
│   ├── Query/
│   └── DTO/
├── Domain/
│   ├── Printing/
│   ├── History/
│   └── Shared/
├── Infrastructure/
│   ├── Cups/
│   ├── Persistence/
│   ├── Process/
│   ├── Filesystem/
│   └── Clock/
├── Http/
│   ├── Action/
│   └── Middleware/
├── Translation/
└── Views/
config/
public/
resources/
├── assets/
├── translations/
└── views/
storage/
├── database/
├── logs/
└── temporary/
tests/
├── Unit/
├── Integration/
└── Fixtures/Cups/
docker/
docs/decisions/
```

Directories are added with the first working vertical slice; empty scaffolding is avoided.

## Dependency rules

- `Domain` depends only on language-level types and its own contracts.
- `Application` coordinates domain objects and ports; it does not parse HTTP or command text.
- `Infrastructure` implements ports and owns unstable external formats.
- `Http` maps requests to application DTOs and responses/view models.
- `Views` receive presentation-ready data and never execute CUPS or database calls.
- Translation keys cross application/view boundaries; rendered language strings do not enter the domain.

## Coding conventions

- PHP 8.5, `declare(strict_types=1)`, PSR-4 autoloading, PSR-12 formatting.
- Final classes by default when extension is not a design requirement.
- Constructor injection for clocks, filesystem, process runner, CUPS gateway, and repositories.
- Value objects for queue names, job IDs, MIME types, paths, page ranges, and option selections.
- Exceptions at technical boundaries are mapped to stable application errors before reaching HTTP.
- No service-locator access from domain or application code.
- No global mutable configuration.

## Vertical-slice rule

A feature is complete only when it includes the smallest required route/action, use case, domain validation, adapter behavior, view/fragment, localization strings, tests, and documentation update. Infrastructure abstractions should be introduced by a real use case, not predicted in advance.

## Decision records

Create an ADR when a change affects container boundaries, trust boundaries, persistence/retention, CUPS integration strategy, public routes, compatibility claims, or major dependencies. Small local implementation choices belong in code and tests.
