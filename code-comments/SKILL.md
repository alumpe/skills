---
name: code-comments
description: >
  Guides when and how to write purposeful code comments that explain intent,
  constraints, or non-obvious logic flow, plus brief doc comments on exported
  functions and modules. Use when writing, modifying, or reviewing code,
  deciding whether something needs a comment, or tempted to explain vague code
  with a comment instead of renaming it.
---

# Code Comments

Comment only to add intent, constraints, contracts, or an overview of non-obvious logic that names, types, and structure do not show.

- **Fix the code first**: Rename unclear identifiers or simplify muddled control flow before explaining them with a comment.
- **No noise**: Do not narrate straightforward statements, leave commented-out code, add decorative dividers or phase banners (`// --- Helpers ---`, `// Validation`), or write diff-style comments about what changed (`// Now validates email`). Describe how the code works today.
- **Constraints and decisions**: Explain what the code cannot express: invariants, ordering or precedence rules, external sync dependencies, performance rationale, rejected alternatives, or workarounds (with a ticket and removal condition).
- **Algorithm overviews**: Orient readers with a brief overview of a non-obvious multi-step flow. Comments do not have to explain only why.
- **Prevent drift**: Never invent rationale, guarantees, or ticket IDs. Prefer stable intent and contracts over volatile implementation details that go out of sync, keep comments next to the code they describe, and update or remove them when behavior changes.
- **TODOs**: Do not add `TODO` comments unprompted. When asked, state why and the condition to revisit.
- **Doc comments**: Add brief `/** ... */` comments on modules, exported functions, non-trivial helpers, and non-obvious type fields. Briefly state what it does when helpful and document contract details the signature cannot show: units, formats, nullability, error modes, side effects, ownership, ordering, or call preconditions.
- **No JSDoc boilerplate**: Omit `@param` and `@returns` lines that restate parameter names and types. Skip doc comments for trivial inline code and obvious local helpers.

## Examples

### Intent, ordering, and algorithm overviews

```ts
async function submitCharge(payment: Payment) {
  // Reuse one key across attempts so retries identify the same
  // payment rather than a new charge.
  const idempotencyKey = crypto.randomUUID();

  return withRetry(() => charge(payment, { idempotencyKey }), {
    attempts: 2,
  });
}

export async function syncTimesheets(date: Date) {
  // Fetch remote first so a slow provider call cannot hold a stale local snapshot.
  const remote = await provider.fetchTimesheets(date);
  const local = await db.timesheets.forDate(date);

  // Remote wins on key collisions because the provider is the source of truth.
  const merged = mergeByKey(local, remote, timesheetKey);

  await db.timesheets.replaceAll(merged);

  return { updated: merged.length };
}

function allocateBudget(totalCents: number, weights: readonly number[]) {
  // Largest-remainder method: floor each share first, then hand out leftover
  // cents to the entries with the biggest fractional remainders so the total is exact.
  const weightSum = sum(weights);
  const exact = weights.map((weight) => (totalCents * weight) / weightSum);
  const shares = exact.map(Math.floor);

  let remainder = totalCents - sum(shares);

  const order = exact
    .map((value, index) => ({ index, fraction: value - shares[index] }))
    .sort((a, b) => b.fraction - a.fraction);

  for (const { index } of order) {
    if (remainder === 0) {
      break;
    }

    shares[index] += 1;
    remainder -= 1;
  }

  return shares;
}
```

### External constraints and workarounds

```ts
// Keep in sync with the scripts block in package.json.
export const commandNames = ["build", "test", "lint"] as const;

// WORKAROUND(API-1234): the v2 endpoint repeats events across pages.
// Remove deduplication once the provider fix ships to production.
const events = dedupeBy(await fetchEvents(cursor), (e) => e.id);
```

### Doc comments

```ts
/**
 * Converts provider timesheets into payroll entries.
 * Normalizes dates and rounding; persistence belongs to the caller.
 */

export interface SessionToken {
  value: string;
  /** Unix timestamp in seconds (not milliseconds). */
  expiresAt: number;
}

/**
 * Returns the price in cents, excluding tax.
 * Throws if the product has no active price for the currency.
 */
export function unitPrice(product: Product, currency: Currency): number;

/**
 * Writes the report as CSV to destination.
 * Leaves the stream open; the caller is responsible for closing it.
 */
export function writeReport(report: Report, destination: Writable): Promise<void>;

/** True when the subscription covers the whole period, ignoring proration. */
function coversPeriod(subscription: Subscription, period: DateRange): boolean;
```
