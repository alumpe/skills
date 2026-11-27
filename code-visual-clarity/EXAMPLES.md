# TypeScript Visual Spacing Examples

## 1. Separate declarations, guards, and the normal path

```ts
const account = await findAccount(id);

if (!account) {
  throw new NotFoundError(id);
}

if (!account.enabled) {
  return [];
}

return loadEntries(account);
```

## 2. Separate multiline units; group related short declarations

```ts
const start = range.start;
const end = range.end;

const activeEntries = entries.filter((entry) => {
  return entry.enabled && overlaps(entry, start, end);
});

const total = sumAmounts(activeEntries);
const count = activeEntries.length;
```

Same for multiline object literals and calls (no blank lines between properties or arguments):

```ts
const now = clock.now();

const event = {
  accountId: account.id,
  occurredAt: now,
  type: "disabled",
};

await eventStore.append(
  account.id,
  event,
  expectedVersion,
);

logger.info("Account disabled");
```

## 3. Keep short return preparation compact

```ts
function getTotal(entries: Entry[]) {
  const total = sumAmounts(entries);
  return roundCurrency(total);
}
```

## 4. Group small mutations; separate distinct effects

```ts
account.enabled = false;
account.disabledAt = now;

await repository.save(account);

await sendDisabledNotification(account);
```

## 5. Separate completed blocks, not attached branches

Keep `} else {` together (same for `catch` and `finally`), with no blank lines immediately inside opening or closing braces:

```ts
const pending: Entry[] = [];

for (const entry of entries) {
  if (entry.ready) {
    pending.push(entry);
  } else {
    recordSkipped(entry);
  }
}

await saveEntries(pending);

return pending.length;
```

## 6. Separate setup, action, and checks in tests

```ts
it("disables the account", async () => {
  const account = createAccount();
  await repository.save(account);

  const result = await service.disable(account.id);

  expect(result.enabled).toBe(false);
  expect(sendDisabledNotification).toHaveBeenCalledWith(account);
});
```

## 7. Separate the main parts of a React component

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
