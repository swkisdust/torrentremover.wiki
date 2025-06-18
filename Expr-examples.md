## Expr examples

### Delete torrents with a 2.0 ratio or higher

```js
filter(torrents, .ratio >= 2.0)
```

Note:

- Use `.field` to access the fields of `torrents`.

### Delete torrents that have been seeded for 10 days or longer

```js
filter(torrents, .seeding_time > duration("240h"))
```

Note:

- The maximum unit for `duration()` is hours (`h`). See https://expr-lang.org/docs/language-definition#duration for details.

### Delete torrents that have seeder-leecher ratio greater than 2

```js
filter(torrents, .seeder / .leecher > 2)
```

### Delete stalled torrents

```js
filter(torrents, .downloaded == 0 && now() - .last_activity > duration("30m"))
```

Note:

- You can set the torrent status in the `filter` block to `Stalled` (or any status that has `StatusStalled` flag) to improve the filtering process.

## Delete slow torrents (cannot reach 2 MiB/s upload speed)

```js
filter(torrents, .up_speed < bytes("2mib"))
```
