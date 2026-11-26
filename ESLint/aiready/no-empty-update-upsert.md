Pattern: Empty `update` in `upsert()`

Issue: -

## Description

An `upsert()` with `update: {}` has nothing to change when a matching record already exists. In Prisma Client, an empty update also prevents the operation from using a native database upsert.

If existing records should change, specify the fields to update. If existing records should remain unchanged, use an insert-if-absent operation that handles duplicates rather than adding a dummy update.

## Examples

Example of **incorrect** code:

```javascript
await prisma.user.upsert({
  where: { email },
  create: { email, name },
  update: {},
});
```

Example of **correct** code:

```javascript
await prisma.user.upsert({
  where: { email },
  create: { email, name },
  update: { name },
});
```

## Further Reading

* [Prisma Client - Database upserts](https://www.prisma.io/docs/orm/v6/reference/prisma-client-reference#database-upserts)
