# DiskAPI development roadmap

Completed items have implementation and the available local verification. Checks that require PostgreSQL or Docker remain open until those environments are available.

1. [ ] Validate EF Core migrations against clean and existing PostgreSQL databases, including rollback.
2. [ ] Verify identity constraints and query indexes on clean/existing databases; implementation is present.
3. [x] Test password hashing, legacy-hash migration, repository filtering/pagination, and password changes.
4. [ ] Expand HTTP integration coverage for authorization, validation, errors, and CRUD endpoints.
5. [ ] Run PostgreSQL integration tests with Testcontainers in CI.
6. [x] Apply per-IP login rate limiting and verify the 429 response.
7. [ ] Add persistent login-attempt tracking, progressive lockout, and security audit events.
8. [ ] Add account recovery with one-time expiring tokens and a delivery abstraction.
9. [x] Implement session listing, single-session revocation, and revoke-all behavior.
10. [ ] Add file/folder ownership and enforce owner-scoped operations.
11. [x] Stream downloads and support HTTP range requests.
12. [ ] Add an S3-compatible storage adapter and adapter-specific tests; local storage abstraction is implemented.
13. [x] Validate upload size/type/signatures and normalize display names.
14. [ ] Verify upload atomicity and orphan reconciliation with crash-simulation integration tests.
15. [ ] Verify trash/restore endpoints and retention cleanup with API and storage integration tests.
16. [x] Implement bounded search, sorting, and filters for files and folders.
17. [x] Return consistent safe JSON errors with a correlation identifier.
18. [x] Add request metrics, trace identifiers, health/readiness endpoints, and secret-safe logs.
19. [ ] Verify the full CI workflow, including solution-wide formatting and a successful Docker image build.
20. [x] Document architecture, setup, API examples, and demo scenarios in the README.

## Verification status

- The .NET solution has passed a local build and 22 tests; the NuGet vulnerability audit is clean.
- CI is configured for build, formatting, analyzers, tests, dependency audit, and Docker image build.
- PostgreSQL migration upgrades/rollbacks and Docker/Testcontainers integration have not been verified in the local environment.
