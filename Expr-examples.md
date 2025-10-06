## Expr examples

**Note:** For users running 32-bit binaries, integer literals that overflows 32-bit range cannot be used. This is because `expr-lang` stores integer literals in `int`.

To fix it, You have to replace the expression below:

```js
filter(torrents, .size > 80000000000)
```

with:

```js
filter(torrents, .size > bytes("80G"))
```

or using `cmp` function manually:

```js
filter(torrents, cmp(size, bytes("80G")) == 1);
```

---

### Delete all torrents

```js
map(torrents, #)
```

Note:

- You can't directly return `torrents` (whose type is `[]model.Torrent`). That's because `expr-lang`'s built-in array functions, like `filter()` and `sortBy()`, return `[]any`, and you'll often need to use them. Therefore, the program only expects an `[]any` value from the expression.

---

### Delete torrents with a 2.0 ratio or higher

```js
filter(torrents, .ratio >= 2.0)
```

Note:

- Use `.field` to access the fields of `torrents`.

---

### Delete torrents that have been seeded for 10 days or longer

```js
filter(torrents, .seeding_time > duration("240h"))
```

Note:

- The maximum unit for `duration()` is hours (`h`). See https://expr-lang.org/docs/language-definition#duration for details.

---

### Delete torrents that have seeder-leecher ratio greater than 2

```js
filter(torrents, .seeder / .leecher > 2)
```

---

### Delete stalled torrents

```js
filter(torrents, .downloaded == 0 && now() - .last_activity > duration("30m"))
```

Note:

- You can set the torrent status in the `filter` block to `Stalled` (or any status that has `StatusStalled` flag) to improve the filtering process.

---

### Delete slow torrents that cannot reach 2 MiB/s upload speed

```js
filter(torrents, .up_speed < bytes("2mib"))
```

---

### Delete the least 2 active torrents which have reached 3 days seeding time

```js
sortBy(filter(torrents, .seeding_time > duration("72h")), .last_activity)[:2]
```

or

```js
filter(torrents, .seeding_time > duration("72h")) | sortBy(.last_activity) | take(2)
```

Note:

- If the length of the filtered array is less than 2, the array itself will be returned (without errors).

---

### Delete torrents based on the remaining space on disk

```js
let min_freed_space = want_space - disk;
let sft = filter(torrents, .ratio > 1.02) | sortBy(.size, "desc") | take(5); // set a limit of 5
map(1..len(sft), {
  let size = sum(sft[:#], .size);
  size <= min_freed_space ? sft[#index] : nil
}) | filter(# != nil)
```

Note:

- It is recommended to use this expression in conjunction with `strategy.filter.disk` to prevent the value of `min_freed_space` from being less than `0`, as this would render the expression meaningless.

---

### Delete torrents based on tracker error responses

```js
let status = ["trumped", "deleted", "dupe"];
filter(torrents, any(.trackers, { let m = .message; any(status, { m contains # }) }))
```
