# @promster/undici

## 16.0.3

### Patch Changes

- [#1656](https://github.com/tdeekens/promster/pull/1656) [`2fe8c18`](https://github.com/tdeekens/promster/commit/2fe8c18915d1114bd5aea56f3b51f6dd47aa49b7) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): update dependency dashboard updates (@apollo/server to v5.5.4, undici to v8.14.1, @graphql-tools/schema to v11.0.10, @graphql-tools/utils to v13.2.3)
- Updated dependencies []:
  - @promster/metrics@16.0.3

## 16.0.2

### Patch Changes

- [#1649](https://github.com/tdeekens/promster/pull/1649) [`6920e32`](https://github.com/tdeekens/promster/commit/6920e321f489b7e2aa08093688d7653da108dd33) Thanks [@tdeekens](https://github.com/tdeekens)! - Update dependencies

- [#1643](https://github.com/tdeekens/promster/pull/1643) [`c102858`](https://github.com/tdeekens/promster/commit/c102858fa2a3a78dfe94563c4b47a95452c6b33b) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): update dependency undici to v8.12.2 [security]

- [#1650](https://github.com/tdeekens/promster/pull/1650) [`16825a9`](https://github.com/tdeekens/promster/commit/16825a99ad06e7258106ac95800be0bb7ef04dd1) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): update to Node 26, align engines, graphql, pnpm and tsdown config
- Updated dependencies [[`6920e32`](https://github.com/tdeekens/promster/commit/6920e321f489b7e2aa08093688d7653da108dd33), [`16825a9`](https://github.com/tdeekens/promster/commit/16825a99ad06e7258106ac95800be0bb7ef04dd1)]:
  - @promster/metrics@16.0.2

## 16.0.1

### Patch Changes

- [#1626](https://github.com/tdeekens/promster/pull/1626) [`71b5ac9`](https://github.com/tdeekens/promster/commit/71b5ac983e9b544d868f11dd2d26da341e899baa) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): batch low-risk dependency updates

- [#1630](https://github.com/tdeekens/promster/pull/1630) [`638f953`](https://github.com/tdeekens/promster/commit/638f953c6f83900a69355a5236b8e8ca0b1aa4b5) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): batch medium-risk dependency updates
- Updated dependencies [[`71b5ac9`](https://github.com/tdeekens/promster/commit/71b5ac983e9b544d868f11dd2d26da341e899baa), [`638f953`](https://github.com/tdeekens/promster/commit/638f953c6f83900a69355a5236b8e8ca0b1aa4b5)]:
  - @promster/metrics@16.0.1

## 16.0.0

### Major Changes

- [#1610](https://github.com/tdeekens/promster/pull/1610) [`6a1ae5b`](https://github.com/tdeekens/promster/commit/6a1ae5b196ce1ad793b8459a9f057a15d1e915cf) Thanks [@tdeekens](https://github.com/tdeekens)! - Replace the deprecated `prom-client` peer dependency with `@prometheus-io/client`
  
  **Requires Node.js 22 or newer, and replacing `prom-client` with
  `@prometheus-io/client` in your own dependencies.** Both are breaking, and both
  are unavoidable on this release. Details below.
  
  `prom-client` is deprecated in favour of `@prometheus-io/client`. They are the
  same project: `siimon/prom-client` moved to the Prometheus organization and
  continues there as `prometheus/client_js`.
  
  ## ⚠️ Remove `prom-client` when you upgrade
  
  **Do not leave both packages installed.** Nothing errors if you do, which is
  what makes it dangerous: the two have **separate global registries**, so any
  metric you register against `prom-client` silently disappears from what
  `@promster` exposes.
  
  ```js
  // with both installed
  const counter = new promClient.Counter({ name: 'my_app_total', help: '...' });
  counter.inc();
  
  await promClient.register.metrics(); // contains my_app_total
  await promsterRegister.metrics(); // does NOT contain my_app_total
  ```
  
  There is no warning and no error. Your custom metrics just stop being scraped.
  
  ## Upgrading
  
  ```sh
  npm rm prom-client && npm i @prometheus-io/client
  ```
  
  Then point your own imports at the new package:
  
  ```diff
  -import { Counter } from 'prom-client';
  +import { Counter } from '@prometheus-io/client';
  ```
  
  If you reach the client through promster instead of importing it directly, for
  example via `app.locals.Prometheus` on Express or the Hapi and Fastify
  equivalents, nothing changes.
  
  ## Node.js 22 is now the minimum
  
  `@prometheus-io/client` supports `^22 || ^24 || >=26`, so the `engines` field
  of every package moves from `>=20` to `>=22` rather than promising a runtime
  its own peer refuses. Node 20 reached end of life in April 2026.
  
  The peer range for the client itself is `^0.16.1`, which resolves to
  `>=0.16.1 <0.17.0`. The client is still pre-1.0, where minor releases are
  allowed to break, so the range is deliberately narrow. Expect it to be widened
  by a promster release each time a new minor lands rather than in advance.
  
  ## What does not change
  
  Metric names are unaffected, so dashboards and alerts keep working. The
  default metric set gains `nodejs_eventloop_utilization_histogram` and
  `nodejs_eventloop_utilization_summary` and loses nothing. A new test pins the
  expected set so a future client upgrade cannot drop one unnoticed.

### Patch Changes

- Updated dependencies [[`6a1ae5b`](https://github.com/tdeekens/promster/commit/6a1ae5b196ce1ad793b8459a9f057a15d1e915cf)]:
  - @promster/metrics@16.0.0

## 15.7.0

### Patch Changes

- [#1598](https://github.com/tdeekens/promster/pull/1598) [`94c6183`](https://github.com/tdeekens/promster/commit/94c6183e40aa0602aeb683de3758b4e4840b9128) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): batch low-risk dependency updates
- Updated dependencies [[`26244d6`](https://github.com/tdeekens/promster/commit/26244d6129c1ff9d53937f4f5ad94395493448af), [`a23b5a5`](https://github.com/tdeekens/promster/commit/a23b5a57aecaa00d861e789c566a207dea77cbdf), [`94c6183`](https://github.com/tdeekens/promster/commit/94c6183e40aa0602aeb683de3758b4e4840b9128), [`a23b5a5`](https://github.com/tdeekens/promster/commit/a23b5a57aecaa00d861e789c566a207dea77cbdf)]:
  - @promster/metrics@15.7.0

## 15.6.0

### Patch Changes

- [#1581](https://github.com/tdeekens/promster/pull/1581) [`27773f8`](https://github.com/tdeekens/promster/commit/27773f860af864d762048562d78aea7128f40cf6) Thanks [@tdeekens](https://github.com/tdeekens)! - Update dependencies

- [#1576](https://github.com/tdeekens/promster/pull/1576) [`27fe810`](https://github.com/tdeekens/promster/commit/27fe810d9cfda3cb2ca0535abff17217f5b4f0db) Thanks [@renovate](https://github.com/apps/renovate)! - Update to TypeScript v7

- [#1583](https://github.com/tdeekens/promster/pull/1583) [`773bc5c`](https://github.com/tdeekens/promster/commit/773bc5cf8b77b1f2d3837356235942cf20eea9cd) Thanks [@tdeekens](https://github.com/tdeekens)! - chore(deps): update dependencies from dependency dashboard

- Updated dependencies [[`27773f8`](https://github.com/tdeekens/promster/commit/27773f860af864d762048562d78aea7128f40cf6), [`27773f8`](https://github.com/tdeekens/promster/commit/27773f860af864d762048562d78aea7128f40cf6), [`27fe810`](https://github.com/tdeekens/promster/commit/27fe810d9cfda3cb2ca0535abff17217f5b4f0db), [`773bc5c`](https://github.com/tdeekens/promster/commit/773bc5cf8b77b1f2d3837356235942cf20eea9cd)]:
  - @promster/metrics@15.6.0

## 15.5.2

### Patch Changes

- [#1562](https://github.com/tdeekens/promster/pull/1562) [`6734d9b`](https://github.com/tdeekens/promster/commit/6734d9bf6975b8d0c5d998004ec256e3dc6f3366) Thanks [@tdeekens](https://github.com/tdeekens)! - Migrate the bundler from tsup to tsdown

  Each package now builds with tsdown via a shared `@promster/tsdown-config`
  preset. Output is unchanged: dual ESM (`dist/index.js`) and CJS
  (`dist/index.cjs`) with matching declaration files, so consumers are
  unaffected.

- [#1562](https://github.com/tdeekens/promster/pull/1562) [`6734d9b`](https://github.com/tdeekens/promster/commit/6734d9bf6975b8d0c5d998004ec256e3dc6f3366) Thanks [@tdeekens](https://github.com/tdeekens)! - Refactor build tooling to turborepo and tsup

  Each package is now built with tsup and ships dual ESM and CJS output
  through an `exports` map. The package entry points move from
  `dist/promster-<name>.cjs.js` to `dist/index.js` (ESM) and
  `dist/index.cjs` (CJS); consumers importing via the package name are
  unaffected.

- Updated dependencies [[`6734d9b`](https://github.com/tdeekens/promster/commit/6734d9bf6975b8d0c5d998004ec256e3dc6f3366), [`6734d9b`](https://github.com/tdeekens/promster/commit/6734d9bf6975b8d0c5d998004ec256e3dc6f3366)]:
  - @promster/metrics@15.5.2

## 15.5.1

### Patch Changes

- Updated dependencies [[`bace8d1`](https://github.com/tdeekens/promster/commit/bace8d1eb62f2734a8e606b805f52a2b19f5f4c3)]:
  - @promster/metrics@15.5.1

## 15.5.0

### Minor Changes

- [`0aa79c1`](https://github.com/tdeekens/promster/commit/0aa79c1d50cf771cf1c2ed638843e9e0784a10b6) Thanks [@renovate[bot]](https://github.com/renovate%5Bbot%5D)! - Add support for undici v8.

### Patch Changes

- [#1541](https://github.com/tdeekens/promster/pull/1541) [`d0c1d6b`](https://github.com/tdeekens/promster/commit/d0c1d6bb8ceeb1f29a4a3fe30207a6a429d6eb35) Thanks [@tdeekens](https://github.com/tdeekens)! - Batch dependency maintenance: bump dev tooling (vitest, typescript, oxlint, oxfmt, changesets), `@types/node`, `undici`, pnpm to 10.33.0, and CI actions (`pnpm/action-setup` v6, `codecov/codecov-action` v6).

- Updated dependencies [[`d0c1d6b`](https://github.com/tdeekens/promster/commit/d0c1d6bb8ceeb1f29a4a3fe30207a6a429d6eb35)]:
  - @promster/metrics@15.5.0

## 15.4.7

### Patch Changes

- [#1527](https://github.com/tdeekens/promster/pull/1527) [`9145a22`](https://github.com/tdeekens/promster/commit/9145a22ea0287a3d395d56fbc28b8372bfc4cb89) Thanks [@renovate](https://github.com/apps/renovate)! - fix(deps): update dependency typescript to v6

- [#1529](https://github.com/tdeekens/promster/pull/1529) [`2ac07ae`](https://github.com/tdeekens/promster/commit/2ac07ae7a0ab69933fdff54a768fccda308aaa79) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): update dependencies in monorepo

- Updated dependencies [[`9145a22`](https://github.com/tdeekens/promster/commit/9145a22ea0287a3d395d56fbc28b8372bfc4cb89), [`2ac07ae`](https://github.com/tdeekens/promster/commit/2ac07ae7a0ab69933fdff54a768fccda308aaa79)]:
  - @promster/metrics@15.4.7

## 15.4.6

### Patch Changes

- Updated dependencies []:
  - @promster/metrics@15.4.6

## 15.4.5

### Patch Changes

- Updated dependencies [[`18ffe20`](https://github.com/tdeekens/promster/commit/18ffe203a1ea400a30a4f2b0c87661aa94df6097)]:
  - @promster/metrics@15.4.5

## 15.4.4

### Patch Changes

- Updated dependencies [[`3379ac4`](https://github.com/tdeekens/promster/commit/3379ac4a7dd006a0153c01701f53fe7957d5d8af)]:
  - @promster/metrics@15.4.4

## 15.4.3

### Patch Changes

- [`5bada37`](https://github.com/tdeekens/promster/commit/5bada3712de65fbe71549337cee69560942cfa5f) Thanks [@tdeekens](https://github.com/tdeekens)! - Update all dependencies.

- Updated dependencies [[`5bada37`](https://github.com/tdeekens/promster/commit/5bada3712de65fbe71549337cee69560942cfa5f)]:
  - @promster/metrics@15.4.3

## 15.4.2

### Patch Changes

- [#1416](https://github.com/tdeekens/promster/pull/1416) [`fb030ba`](https://github.com/tdeekens/promster/commit/fb030ba588135da8d0f07938ccc823a608650a8d) Thanks [@M4R7iNP](https://github.com/M4R7iNP)! - Fix to be use `export type *`.

- [#1437](https://github.com/tdeekens/promster/pull/1437) [`5a58e77`](https://github.com/tdeekens/promster/commit/5a58e77df01d1280d3b1b4d0b1266e0591813d71) Thanks [@tdeekens](https://github.com/tdeekens)! - Migrate to Trusted Publishing and update dependencies.

- Updated dependencies [[`fb030ba`](https://github.com/tdeekens/promster/commit/fb030ba588135da8d0f07938ccc823a608650a8d), [`5a58e77`](https://github.com/tdeekens/promster/commit/5a58e77df01d1280d3b1b4d0b1266e0591813d71)]:
  - @promster/metrics@15.4.2

## 15.4.1

### Patch Changes

- Updated dependencies [[`c4c493e`](https://github.com/tdeekens/promster/commit/c4c493eed874ab17c51edfb368a0fe642718b381)]:
  - @promster/metrics@15.4.1
  - @promster/types@15.4.1

## 15.4.0

### Minor Changes

- [#1385](https://github.com/tdeekens/promster/pull/1385) [`b1fe3c3`](https://github.com/tdeekens/promster/commit/b1fe3c3e8ab5f178b4e9db6e608e377103aa5441) Thanks [@tdeekens](https://github.com/tdeekens)! - Adds support for Agent metrics in addition to exposting Pool metrics. Refer to readme for more information.

### Patch Changes

- Updated dependencies []:
  - @promster/metrics@15.4.0
  - @promster/types@15.4.0

## 15.3.1

### Patch Changes

- [#1376](https://github.com/tdeekens/promster/pull/1376) [`a3b96f5`](https://github.com/tdeekens/promster/commit/a3b96f5c724530e9e48d778527cc5b1a8efdfede) Thanks [@tdeekens](https://github.com/tdeekens)! - Fixes types and type checking on CI

- Updated dependencies [[`a3b96f5`](https://github.com/tdeekens/promster/commit/a3b96f5c724530e9e48d778527cc5b1a8efdfede)]:
  - @promster/metrics@15.3.1
  - @promster/types@15.3.1

## 15.3.0

### Minor Changes

- [#1374](https://github.com/tdeekens/promster/pull/1374) [`1159d19`](https://github.com/tdeekens/promster/commit/1159d19d8dffe279ee292f48356d861ce7e2387c) Thanks [@tdeekens](https://github.com/tdeekens)! - Add factory function for creating observed pools

### Patch Changes

- Updated dependencies []:
  - @promster/metrics@15.3.0
  - @promster/types@15.3.0

## 15.2.0

### Minor Changes

- [#1372](https://github.com/tdeekens/promster/pull/1372) [`fb40b62`](https://github.com/tdeekens/promster/commit/fb40b62a63fe5f1d2f89ea0bcad51fd9e304f00c) Thanks [@tdeekens](https://github.com/tdeekens)! - feat(undici): add total number of pools gauge

### Patch Changes

- Updated dependencies []:
  - @promster/metrics@15.2.0
  - @promster/types@15.2.0

## 15.1.0

### Minor Changes

- [#1368](https://github.com/tdeekens/promster/pull/1368) [`a2a8df4`](https://github.com/tdeekens/promster/commit/a2a8df4ff2550d977253fac8f367c970d13b7a12) Thanks [@tdeekens](https://github.com/tdeekens)! - Change so that undici pool metrics are split by stat.

### Patch Changes

- Updated dependencies []:
  - @promster/metrics@15.1.0
  - @promster/types@15.1.0

## 15.0.1

### Patch Changes

- [#1367](https://github.com/tdeekens/promster/pull/1367) [`bfe06cf`](https://github.com/tdeekens/promster/commit/bfe06cfa046a59319931cbdb1cf498add5f9a886) Thanks [@tdeekens](https://github.com/tdeekens)! - Fix to add api as documented

- [#1365](https://github.com/tdeekens/promster/pull/1365) [`f1dcfa0`](https://github.com/tdeekens/promster/commit/f1dcfa04657d1ee5e3146c778703204db80478da) Thanks [@tdeekens](https://github.com/tdeekens)! - To allow pools upon exporter creation to be empty

- Updated dependencies []:
  - @promster/metrics@15.0.1
  - @promster/types@15.0.1

## 15.0.0

### Major Changes

- [#1352](https://github.com/tdeekens/promster/pull/1352) [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8) Thanks [@tdeekens](https://github.com/tdeekens)! - Initial release of undici integration

### Patch Changes

- [#1352](https://github.com/tdeekens/promster/pull/1352) [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8) Thanks [@tdeekens](https://github.com/tdeekens)! - Update dependencies and update documentatation

- Updated dependencies [[`9d3f8b1`](https://github.com/tdeekens/promster/commit/9d3f8b14ba5b2aa4e6094d1cdf09ea049895f44d), [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8)]:
  - @promster/metrics@15.0.0
  - @promster/types@15.0.0

## 15.0.0

### Major Changes

- [#1352](https://github.com/tdeekens/promster/pull/1352) [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8) Thanks [@tdeekens](https://github.com/tdeekens)! - Initial release of undici integration

### Patch Changes

- [#1352](https://github.com/tdeekens/promster/pull/1352) [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8) Thanks [@tdeekens](https://github.com/tdeekens)! - Update dependencies and update documentatation

- Updated dependencies [[`9d3f8b1`](https://github.com/tdeekens/promster/commit/9d3f8b14ba5b2aa4e6094d1cdf09ea049895f44d), [`3e09699`](https://github.com/tdeekens/promster/commit/3e096994cf3c1f77c6f0adec549e0a36d6e15ed8)]:
  - @promster/metrics@15.0.0
  - @promster/types@15.0.0
