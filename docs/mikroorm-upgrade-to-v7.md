# Migration from MikroORM v6 to v7

MikroORM is upgraded from 6.6.20 to 7.2.15 in two stacked pull requests. Stored data, indexes and API responses stay the same.

1. **Preparation (v6):** TypeScript and Jest setup, replace APIs that v7 removes
2. **Upgrade (v7):** packages, decorator imports, configuration

## What changes and why

- **ESM:** MikroORM v7 is published as ESM only. The project stays CommonJS, but `tsconfig.json` now uses `nodenext`.
- **Jest:** Tests run with `--experimental-vm-modules` and need Node 24.9 or later. `ts-jest` no longer checks types, `npm run typecheck` does this instead.
- **Decorators:** They are imported from `@mikro-orm/decorators/legacy`. Every MikroORM configuration sets `metadataProvider: ReflectMetadataProvider`.
- **Startup:** v7 connects on the first query by default. `DatabaseModule` therefore connects in `onModuleInit()`, so that a missing database still stops the app and the indexes exist before the first request.

## Good to know

- `persistAndFlush()` is gone. Use `em.persist(entity).flush()`.
- Changed entities are no longer written automatically before a query. Call `em.persist(entity)` or `flush()` first.
- `Object.keys()` of a loaded entity only contains fields that exist in the stored document.

See also the [MikroORM upgrading guide](https://mikro-orm.io/docs/upgrading-v6-to-v7).