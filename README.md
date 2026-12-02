# Meridian Platform

Meridian is the internal commerce platform that powers checkout, payments, identity,
notifications, search and the public API gateway.

## Repository layout

```
meridian-platform/
├── services/            # One directory per deployable service
│   └── <service>/
│       └── service.json # Service metadata and pinned runtime dependencies
├── licenses/
│   ├── licenses.json    # Package -> SPDX licence identifier
│   └── policy.json      # Licence policy: approved / restricted / denied
└── docs/
    ├── DEPENDENCY_REPORT.md   # Human readable dependency audit
    └── dependency_report.json # Machine readable dependency audit
```

## Release trains

- `main` - the currently deployed platform snapshot.
- `release/2026.11` - the November 2026 release train (additional services and
  bumped dependency pins).

## Dependency policy

Every service pins its production dependencies in `services/<service>/service.json`.
Before a release train ships, `docs/DEPENDENCY_REPORT.md` and
`docs/dependency_report.json` must be regenerated from the manifests and the licence
policy so that the security review has an up-to-date audit trail.
