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

### 如果磁盘上的可用空间小于 15 GiB，则删除所有种子

```js
filter(torrents, disk < bytes("15gib"))
```

注：

- `disk` 是一个全局变量，不以点开头。
- 如果不使用 `qbittorrent`，你必须正确配置你的驱动器的 [挂载点](https://github.com/swkisdust/torrentremover/wiki/Configuration-zh#mount_path)。
- 你不必使用 `filter()` 来实现完全相同的行为，但由于 `filter()` 是此场景中最常用的函数，并且你可以将其与其他条件结合使用，我仍然使用 `filter()` 来演示此功能。
