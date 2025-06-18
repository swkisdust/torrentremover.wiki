## Expr 示例

### 删除分享率达到 2.0 或更高的种子

```js
filter(torrents, .ratio >= 2.0)
```

注：

- 可以使用 `.field` 访问 `torrents` 的字段。

### 删除做种时间达到 10 天或更久的种子

```js
filter(torrents, .seeding_time > duration("240h"))
```

注：

- `duration()` 的最大单位是小时 (`h`)。详见 https://expr-lang.org/docs/language-definition#duration。

### 删除做种者与下载者比例大于 2 的种子

```js
filter(torrents, .seeder / .leecher > 2)
```

### 删除挂起的种子

```js
filter(torrents, .downloaded == 0 && now() - .last_activity > duration("30m"))
```

注：

- 你可以在 `filter` 设置中将种子状态设置为 Stalled (或任何带有 `StatusStalled` 标志的状态) 以改进过滤过程。

### 删除下载速度无法达到 2 MiB/s 的种子

```js
filter(torrents, .up_speed < bytes("2mib"))
```
