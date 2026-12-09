---
name: pr-check-style
description: Style and design review checklist for backend PRs — G1–G30 naming, complexity, documentation, test design, type precision, DB schema, plus the team reviewer conventions Haidar keeps flagging (constants, file placement, shared helpers, bundle logger, Statsig). Use when you want to check code quality and readability. For the full review workflow, use pr-review.
---

# PR Check — Design Review (G1–G30)

## Overview

Checks for naming clarity, method complexity, documentation gaps, test design issues, type precision, and DB schema quality — the things a thoughtful human reviewer consistently flags.

---

## Required Workflow

### Step 1: Understand the diff

Run `git diff main...HEAD` or read the list of modified files to understand the scope of changes.

### Step 2: Apply the Checklist

Work through each category below. Flag every issue found with the file path and line number.

---

## Checklist

### G1. Method Complexity
- Methods longer than ~40 lines with multiple concerns — extract to focused helpers.
- Deeply nested `if/else` blocks that could be a private method.

### G2. Named Constants
- Magic strings for status/state values — check if constants already exist before adding new inline strings.

### G3. Naming Specificity
- Vague or mismatched names — method named for X that contains logic for Y.
- Names that require reading the body to understand.

### G4. Documentation
- New method similar to an existing one — explain the difference in a comment.
- New state transitions — update state machine or architecture docs.
- Complex helpers without JSDoc or inline explanation.
- **API contract docs**: if SQL queries, computation logic, or response shapes in `.md` contract files are copy-pasted from an earlier draft, verify they still match the final implementation. A bug fix that changes query logic must update the contract doc too.

### G5. Test Data Realism
- Numeric fields (price, quantity, dimensions, weight) using `faker.string.alphanumeric()` instead of number generators.
- Currency fields using random strings instead of `faker.finance.currencyCode()`.
- URL fields using dummy but realistic shapes.

### G6. Test Naming Clarity
- Vague words: "completely", "properly", "correctly", "edge" without specifics.
- Grammar errors in test descriptions.
- Preferred: `should <do something> when <condition>`.

### G7. No Real URLs or Credentials in Tests or Service Defaults
- All test URLs must be clearly dummy (`https://example.com`, `https://test.invalid`).
- API keys and tokens must be obviously fake placeholders.
- No production-looking base URL hardcoded as a service default — use `ConfigService` only.

### G8. Test Assertion Completeness
- Crypto/signature operations: validate the output value, not just that the function ran.
- Skip paths: assert downstream was not called.
- Retry/token-refresh flows: add a test for when the retry itself also fails.

### G9. `.env.example` Completeness
- All new env vars added to `.env.example` with a descriptive placeholder.

### G10. Type Precision
- `||` chains that should be `as const` arrays or union literal types.
- Optional fields that should be required.
- When a field only needs on/off, prefer `boolean` with a descriptive `is_` name.

### G11. Logical Grouping
- New types/constants placed in the section matching their domain (auth, payment, logistics, etc.).

### G12. Idempotency of External Calls in Retry Contexts
- In cron/retry-driven pushes: if the call succeeds externally but fails to record locally, the next retry creates a duplicate.
- Check whether the external API supports idempotency keys, or check if the resource already exists before creating.

### G13. Log Level for Security Failures
- Failed HMAC validation, invalid auth, unauthorized access → `error`, not `warn`.
- Warnings imply "unusual but possibly ok" — security failures are always errors.

### G14. Use Existing Helpers Consistently
- Before constructing a cache key, identifier, or formatted string inline, check if a helper already exists.
- Inconsistent construction means a future change to the format only applies in some places.

### G15. YAGNI — Avoid Implementing Unbuilt Features
- Constants, entity fields, or logic for features not yet built should be deferred.
- "We'll need this later" is not enough — add it when the feature is actually being implemented.

### G16. Database Schema & Migration Quality
- Entity column decorators must match the actual DB type (`timestamptz`, `bigint`, `smallint`).
- Numeric columns for whole numbers: use `int`/`bigint`/`smallint`, not `float`/`decimal`.
- Migration `varchar` columns: specify explicit length where the domain has a known maximum (hash, code, slug).
- Column defaults: nullable columns should default to `null`; non-nullable columns should have an explicit default.
- Index design: UNIQUE index on lookup columns (hash, token, code); don't index columns never used as a query filter.
- **Index coverage**: for every new JOIN or `WHERE` clause in the PR, check if the column already has an index. Missing indexes on FK columns (`order_uuid`, `client_uuid`, `shipment_uuid`) cause full table scans.
- **Composite vs single-column index**: if a query filters on two columns together, evaluate a composite index — document the decision in the migration comment. A single-column FK index is always foundational; composite can be deferred when a cache (e.g., 1-hour Redis) keeps DB hit frequency low.
- **CONCURRENTLY**: large production tables may need `CREATE INDEX CONCURRENTLY`. Use `queryRunner.connection.query()` with `{ transaction: false }` since TypeORM's `createIndex()` does not support it natively.

### G17. Large Function Refactor
- New or modified public methods longer than ~40 lines that handle multiple distinct concerns should be split into focused private helpers.
- Signs a method is too large: more than one level of nesting, mixed IO + business logic + formatting in one body, or a comment that says "step 1 / step 2".
- Each helper should do one thing and be nameable with a clear verb phrase (e.g., `resolveTimezone`, `buildCacheKey`, `queryMonthlyMetrics`).

### G18. JSDoc on Public Methods
- Every new public function or method in services, helpers, guards, and `libs/` exports must have a JSDoc block.
- Minimum required: one-sentence imperative summary + `@param` for non-obvious params + `@returns` when the return type alone is not self-explanatory.
- Add `@throws` for every NestJS HTTP exception that can escape the method.
- Add `@see {@link Symbol}` to link to the primary collaborator when relevant.
- Private methods only need a comment if the logic is non-obvious; they do not require full JSDoc.
- This is the most repeated nit from Haidar ("JSdoc", "jsdoc?" on #775, #1537, #2085, #2770). Check mechanically: `git diff "$BASE...HEAD" -U3 -- '*.ts' ':!*.spec.ts' | grep -B3 -E "^\+\s*(export (async )?function|export const \w+ = (async )?\(|(public |async )+\w+\()"` and confirm each hit has `/**` right above it.
- Large flows (push/sync/return pipelines) also need a short JSDoc on the class or entry method describing the flow steps (#775).

### G19. Test Constant Naming Convention
- Top-level fixture constants in `*.spec.ts` files must be prefixed with `TEST_` or `MOCK_` to distinguish them from production constants at a glance.
- Examples: `TEST_CLIENT_UUID`, `MOCK_ORDER_UUID`, `TEST_API_KEY`.
- Check: scan new spec files for bare `const CLIENT_UUID`, `const ORDER_UUID`, etc. without a prefix.

### G20. Repeated Inline Type Casts
- When the same type assertion appears 2+ times in a file (e.g., `req as Request & { user?: { sub: string } }`), extract it to a named type in `src/types/`.
- Inline casts scattered across multiple methods are easy to get out of sync when the JWT payload shape changes.
- Pattern to flag: the same `as X & { ... }` expression in more than one method in the same file.

### G21. `import type` for Type-Only Imports
- When an import is used only as a type annotation (never instantiated or called at runtime), use `import type { Foo } from '...'` instead of `import { Foo } from '...'`.
- Common cases: entity classes used only as `Repository<Entity>` type params, Express `Request`/`Response` used only in type positions, interfaces or types from external packages.
- `import type` is erased entirely at compile time — zero runtime cost and prevents accidental runtime dependency on the imported module.

---

## Team Reviewer Conventions (G22–G30)

Distilled from every review Haidar (`mhaidarhanif`) left on Gadani's bundle-backend PRs up to Dec 2026 (230 PRs, 165 inline comments). Each item came back on several PRs; PR numbers are the evidence. Treat a hit as **blocking for self-check** — these are the comments that keep coming back as "changes requested".

### G22. No Magic Values (~20 comments: #326, #604, #775, #1512, #1923, #2085, #2128, #2306, #2768, #3089)
- Every literal with meaning goes into a `*.constant.ts`, not only status strings: HTTP header names, API paths, cron expressions, Redis args (`'PX'`, `'NX'`, `'OK'`), TTLs/timeouts/limits/retry counts, regexes, reason codes, log labels, error messages, role names.
- Search `apps/<app>/src/constants/` and `libs/constants/` first; reuse the existing one.
- Runtime conditionals compare against the constant (`ROLE_NAME.CLIENT_ADMIN`), not a string literal. A TS union type alone does not count — "enum/type not for conditional" (#604).
- Raw HTTP status numbers: use `HttpStatus` from `@nestjs/common`, or comment why the raw value is kept (#1564).
- Verify (candidates only, justify or fix each hit):
  ```bash
  git diff "$BASE...HEAD" -- '*.ts' ':!*.spec.ts' ':!*.constant.ts' ':!*.types.ts' ':!*migrations*' ':!*.dto.ts' \
    | grep -E "^\+" | grep -v -E "^\+\+\+|^\+\s*(import|export \{|\*|/\*|//)|from '|logger\.|Logger\(|bundleLogMessage|@(Api|Is|Column|Index|Entity)" \
    | grep -E "(===?|!==?|case|:|\()\s*'[A-Za-z_][A-Za-z0-9_:/.-]{2,}'|[^.\w\[-][0-9]{3,}[^0-9_]"
  ```

### G23. Group Related Constants Into One Object (#1181, #775, #2868, #3020, #3052, #3236)
- Several sibling exports (`FOO_TIMEOUT_MS`, `FOO_MAX_RETRIES`, `FOO_LOCK_KEY`) → one `FOO_CONFIG = { TIMEOUT_MS, MAX_RETRIES, LOCK_KEY } as const`.
- Messages → one `FOO_MESSAGES` object. Endpoints → one `FOO_API_PATHS` object, like `SHOPEE_API_PATHS` (`apps/order/src/constants/shopee.constant.ts`) and `WAVE_API_PATHS` (`apps/warehouse/src/constants/wave.constant.ts`).
- Same prefix and word order across a family (`MINTSOFT_SCALE3PL_*`, not a mix of `SCALE3PL_MINTSOFT_*`). Keep related constants next to each other in the file.

### G24. Types and Constants Live in `*.types.ts` / `*.constant.ts` (~20 "move?" comments: #775, #862, #1512, #1537, #2321, #2368, #2417, #2457, #2756, #2868, #3088, #3108, #3287)
- No `interface`, `type`, or `const` map declared inside `*.service.ts`, `*.helper.ts`, `*.processor.ts`, `*.controller.ts`, DTO files, or shared spec fixtures — move them to the feature's `*.types.ts` / `*.constant.ts`.
- Inline string-literal unions (`source: 'odoo_live' | 'unable_to_query'`) → `as const` map in `*.constant.ts` + derived type in `*.types.ts`: `export type X = (typeof X_MAP)[keyof typeof X_MAP]` with `import type { X_MAP } from '../constants/...'`.
- **No re-exports.** Do not `export { X } from` / `export type { X } from` another module "for convenience" — consumers import from the owning file (#604, #3108). Note: repo CLAUDE.md "Derived unions" still says to re-export the type from the constants module; Haidar rejects that. Follow Haidar until CLAUDE.md is updated.

### G25. Prefer Existing Files Over New Narrow Ones (#2868, #3020, #3107, #1537, #3287)
- Before creating a new `*.types.ts`, `*.constant.ts`, `*.error.ts`, or `*.helper.ts`, look for the domain's existing file and add to it (`scale3pl-mintsoft-lock.types.ts` → `mintsoft.types.ts`).
- One error file per domain holding several classes (`sftp-config.error.ts` + `sftp-operation.error.ts` → `sftp.error.ts`; tag errors → `tag.error.ts`).
- Generic logic (token renewal, error classification, string/date/hash utils, redaction) goes in `libs/utils/src/...`, not a vendor file.
- Every new file you keep should have a reason you can state in one line in the PR description.

### G26. Reuse Shared Utilities (extends G14) (#653, #1423, #1537, #2085, #2417, #2457, #2713, #3052, #3105, #775)
- **Logging**: prefix messages with `bundleLogMessage(BUNDLE_PREFIX.<AREA>.<LOG|ERROR|WARNING>, msg)` from `libs/utils/src/logger/bundle-log.helper.ts`; add a `BundleLogCategory` for a new flow instead of a hand-written `[FOO]` prefix. Haidar asks for this on every PR that adds or touches log lines ("use bundle logger", "while on it").
- **Dates/durations**: `libs/utils/src/datetime.util.ts` (`MS_PER_SECOND`, `SECONDS_PER_DAY`, `addUtcDays`, `utcDayWindow`, `buildMonthWindows`, …) and `timezone.util.ts`. No inline `24 * 60 * 60 * 1000` or date maths in a service.
- **Hashing/compare**: `sha256Hex`, `timingSafeStringEqual` in `libs/utils/src/crypto.util.ts`.
- **Strings**: `libs/utils/src/string.util.ts`. **Errors**: `getErrorClassName` (`libs/utils/src/logger/error-class.helper.ts`), `isUnauthorizedAxiosError` (`libs/utils/src/auth/unauthorized-error.helper.ts`).
- **Redaction**: `redactSensitiveParams` / `redactSensitiveUrlParams` (`apps/warehouse/src/helpers/axios.helper.ts`); partial redaction is fine when it helps debugging.
- A regex or parser used in two places → one exported constant/helper.

### G27. Generic Flows Stay Generic (#1512, #1585, #2366, #3052, #3108)
- No client or vendor names (Showpo, Takomo, Scale3PL, DealerSend) in shared flows (`order.service.ts`, `order-open-api.service.ts`, registries) — not in code and not in comments.
- Client-specific behaviour = an opt-in capability named for the behaviour, enabled per client through Statsig, not a client branch in the shared path.
- If a client-specific guard/handler is in scope, leave a one-line comment that it can become generic later, and say in the PR that the generic version is a follow-up ticket.

### G28. Config Placement and Feature Flags (#1146, #1435, #1512, #1642, #2366)
- `.env` is for secrets and service URLs only. Client IDs, toggles, thresholds, allow-lists → Statsig (gate or dynamic config), even if the value never changes.
- A behaviour change that can hurt live clients ships behind a gate, default off. Expect "should this be feature flagged?" if it is not.
- Schedules that may need changing without a deploy: note `SchedulerRegistry` as the option instead of a fixed `@Cron()`.

### G29. Optional vs Nullable, Bounded Types (extends G10) (#1512, #1585, #2306)
- In types/DTOs/metadata shapes (not entities), do not make a field both `?:` and `| null`. Use `field?: T` unless `null` has its own meaning already used elsewhere.
- Bounded values are not `string`: months, kinds, sources → const map + derived union (or `number` for a month index).
- Entity nullable columns keep the CLAUDE.md rule (`field?: T | null`).

### G30. Naming Haidar Flags (extends G3) (#326, #775, #1512, #2084, #2128, #2306, #2368, #3052, #3287)
- Booleans: `is/has/should` + subject — `isSelfAllocatingOrder`, not `selfAllocates`.
- No stutter (`outcome.outcome`) and no vague nouns (`driver`, `race`, `data`, `item`, `result`) — say what it is (`returnItem`, `registerDto`).
- `*_at` columns name the event without `last_` (`reservation_written_at`), unless sibling `first_`/`next_` timestamps exist.
- File names say the capability (`token-renewal.helper.ts`, not `renewing-token-session.helper.ts`).
- Comments and log text must not name a tool the code does not use ("reported", not "reported to Sentry" when nothing goes to Sentry) (#3108).

---

## Step 3: Report Findings

For each issue found:

```
[G3] path/to/file.ts:42
Issue: method name is too vague — doesn't communicate what it does without reading the body.
Fix: rename to something that describes the actual behaviour.
```

If no issues in a category, skip it.

## Step 4: Summary

- Total issues found (blocking / nit)
- Files most affected
- Verdict: ready for review / needs changes before submitting
