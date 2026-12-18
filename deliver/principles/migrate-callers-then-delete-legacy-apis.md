# Migrate Callers Then Delete Legacy APIs

- Migrate all callers to the new API in the same change instead of leaving parallel paths behind
- Delete the legacy API, shims, and compatibility aliases once callers are migrated
- Update tests to assert the new contract, and delete tests that only protect pre-refactor implementation details

**When this applies:**
- No external users depend on backward compatibility
- The project can absorb coordinated breaking changes
- The new API is part of a simplification or refactor initiative
