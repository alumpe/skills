---
name: code-visual-clarity
description: Use whenever creating or changing JavaScript or TypeScript code. Keeps code easy to scan through clear spacing and statement grouping.
---

# Code Visual Clarity

Separate structural units, not every statement, using a single blank line (including inside callbacks and nested blocks).

- **Guards**: Put a blank line before and after each guard clause, including between a declaration and the guard that checks it, and between consecutive guards.
- **Control-flow blocks**: Separate completed `if`, loop, `switch`, and `try` blocks from neighboring statements. Keep attached clauses together (`} else`, `} catch`, `} finally`, `} while`).
- **Braces**: Use braces and multiline bodies for conditional returns, throws, assignments, and side effects, even for a single statement, unless repository rules require otherwise.
- **Short declarations**: Group tightly related one-line declarations (such as range endpoints or summary metrics). Split declarations that represent separate steps.
- **Multiline statements and local helpers**: Put a blank line before and after local helper definitions and any multiline statement (declarations, standalone calls, object or array literals, chains, callbacks). Apply blank lines around whole statements, not between properties, arguments, or chain links.
- **Final returns**: In a short body, keep a final `return` next to a single short declaration that prepares its value, and keep return-only bodies compact. Put a blank line before a final `return` after a control-flow block, side effect, multiline statement, or longer setup.
- **Brace edges**: Do not add blank lines immediately inside opening or closing braces.
- **Actions and phases**: Do not separate every assignment, call, or `await`. Keep tightly related short mutations or calls together when they form one small operation (such as setting a status and its timestamp). Separate distinct operations such as setup, persistence, notification, cleanup, and building a result.
- **Tests**: Separate setup, action, and assertions with blank lines instead of section comments.
- **React components**: Group related state and derived values; separate effects, event handlers, and returned JSX.

## Examples

### Guards, multiline units, and actions

```ts
async function disableAccount(id: string, now: Date) {
  const account = await findAccount(id);

  if (!account) {
    throw new NotFoundError(id);
  }

  if (!account.enabled) {
    return account;
  }

  account.enabled = false;
  account.disabledAt = now;

  const event = {
    accountId: account.id,
    occurredAt: now,
    type: "disabled",
  };

  await eventStore.append(
    account.id,
    event,
    account.version,
  );

  await repository.save(account);

  await sendDisabledNotification(account);

  return account;
}
```

### Declarations, blocks, and returns

```ts
function getTotal(entries: Entry[]) {
  const total = sumAmounts(entries);
  return roundCurrency(total);
}

function summarizeRange(entries: Entry[], range: DateRange) {
  const start = range.start;
  const end = range.end;

  const sortedEntries = sortByDate(entries);

  const activeEntries = sortedEntries.filter((entry) => {
    return entry.enabled && overlaps(entry, start, end);
  });

  const pending: Entry[] = [];

  for (const entry of activeEntries) {
    if (entry.ready) {
      pending.push(entry);
    } else {
      recordSkipped(entry);
    }
  }

  const total = getTotal(pending);
  const count = pending.length;

  return { total, count };
}
```

### Tests

```ts
it("disables the account", async () => {
  const account = createAccount();
  await repository.save(account);

  const result = await service.disable(account.id);

  expect(result.enabled).toBe(false);
  expect(sendDisabledNotification).toHaveBeenCalledWith(account);
});
```

### React components

```tsx
function AccountList({ accounts, onSelect }: Props) {
  const [query, setQuery] = useState("");
  const visibleAccounts = accounts.filter(matchesQuery(query));

  useEffect(() => {
    analytics.track("account_search", { query });
  }, [query]);

  const handleSelect = (account: Account) => onSelect(account.id);

  return (
    <>
      <SearchInput value={query} onChange={setQuery} />
      <AccountTable accounts={visibleAccounts} onSelect={handleSelect} />
    </>
  );
}
```
