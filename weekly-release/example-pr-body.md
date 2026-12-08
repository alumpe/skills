## Summary

- Add location filters to the employee list. ([#1234](https://github.com/gastromatic/hr-manager/pull/1234))
- Fix overnight shifts being counted twice in payroll exports. ([#2345](https://github.com/gastromatic/hr-manager-service/pull/2345), [#2346](https://github.com/gastromatic/hr-manager-service/pull/2346))
- Preserve manual page breaks in employment contracts. ([#3456](https://github.com/gastromatic/document-render-service/pull/3456))

## Scripts to Run

### MikroORM schema migrations

```bash
./scripts/dcli-exec.sh production npm run migrations:status
```

- [ ] [Migration20260819090000.ts](https://github.com/gastromatic/hr-manager-service/blob/<develop-sha>/src/migrations/Migration20260819090000.ts): Add an index to employee records.

```bash
./scripts/dcli-exec.sh production npx mikro-orm migration:up -o Migration20260819090000
```

### Data migrations

- [ ] [258-backfill-employee-status.ts](https://github.com/gastromatic/hr-manager-service/blob/<develop-sha>/scripts/migrations/258-backfill-employee-status.ts): Backfill missing employee statuses.
- [ ] [259-normalize-location-names.ts](https://github.com/gastromatic/hr-manager-service/blob/<develop-sha>/scripts/migrations/259-normalize-location-names.ts): Normalize existing location names.

```bash
# Dry run
./scripts/dcli-exec.sh production npx ts-node scripts/execute-migrations.ts --startWith 258 | tee -a migration-$(date +%F-%H%M).log

# Live run
./scripts/dcli-exec.sh production npx ts-node scripts/execute-migrations.ts --startWith 258 --live | tee -a migration-$(date +%F-%H%M).log
```

## Release Order

1. [hr-manager-service](<service-release-PR-URL>)
2. [hr-manager](<hr-manager-release-PR-URL>)
3. gastromatic-web (no changes)
4. [document-render-service](<document-render-service-release-PR-URL>)
