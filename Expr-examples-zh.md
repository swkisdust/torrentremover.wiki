## Expr 示例

**注：** 如果你运行的是本程序的 32 位版本，那么你需要把 64 位整数的字面量修改成对应的表达式。这是因为 `expr-lang` 使用 `int` 类型来存储所有的整数字面量。

例如，你需要将以下表达式替换：

```js
filter(torrents, .size > 80000000000)
```

为：

```js
filter(torrents, .size > bytes("80G"))
```

或者手动使用 `cmp` 函数：

```js
filter(torrents, cmp(size, bytes("80G")) == 1)
```

---

### 删除所有种子

```js
map(torrents, #)
```

注：

- 不能直接返回 `torrents`（类型是 `[]model.Torrent`），因为例如 `filter()` 和 `sortBy()` 等 `expr-lang` 的自带数组方法只返回 `[]any`，而大部分过滤操作都需要用到它们，所以你的表达式必须返回 `[]any` 以被程序正确处理。

---

### 删除分享率达到 2.0 或更高的种子

```js
filter(torrents, .ratio >= 2.0)
```

注：

- 可以使用 `.field` 访问 `torrents` 的字段。

---

### 删除做种时间达到 10 天或更久的种子

```js
filter(torrents, .seeding_time > duration("240h"))
```

注：

- `duration()` 的最大单位是小时 (`h`)。详见 <https://expr-lang.org/docs/language-definition#duration>。

---

### 删除做种者与下载者比例大于 2 的种子

```js
filter(torrents, .seeder / .leecher > 2)
```

---

### 删除挂起的种子

```js
filter(torrents, .downloaded == 0 && now() - .last_activity > duration("30m"))
```

注：

- 你可以在 `filter` 设置中将种子状态设置为 Stalled (或任何带有 `StatusStalled` 标志的状态) 以改进过滤过程。

---

### 删除下载速度无法达到 2 MiB/s 的种子

```js
filter(torrents, .up_speed < bytes("2mib"))
```

---

### 删除前 2 个做种时间达到 3 天的最不活跃的种子

```js
sortBy(filter(torrents, .seeding_time > duration("72h")), .last_activity)[:2]
```

或

```js
filter(torrents, .seeding_time > duration("72h")) | sortBy(.last_activity) | take(2)
```

注：

- 如果过滤后的数组长度不足 2 则会直接返回过滤后的数组，不会产生错误。

---

### 根据剩余磁盘空间删种

```js
let min_freed_space = want_space - disk;
let sft = filter(torrents, .ratio > 1.02) | sortBy(.size, "desc") | take(5); // set a limit of 5
map(1..len(sft), {
  let size = sum(sft[:#], .size);
  size <= min_freed_space ? sft[#index] : nil
}) | filter(# != nil)
```

注：

- 建议将此规则与 `strategy.filter.disk` 配合使用，以免出现 `min_freed_space` 小于 `0` 的情况（将使该规则没有实际意义）。

---

### 基于 Tracker 错误信息删种

```js
let status = ["trumped", "deleted", "dupe"];
filter(torrents, any(.trackers, { let m = .message; any(status, { m contains # }) }))
```

---

### 其它

#### 黑车

```js
let rules = [
  { down: 80, up: 50 },
  { down: 70, up: 40 },
  { down: 60, up: 30 },
  { down: 50, up: 25 },
  { down: 40, up: 20 },
  { down: 20, up: 7 },
  { down: 15, up: 5 },
  { down: 10, up: 2 },
  { down: 5, up: 0.5 },
];

filter(torrents, {
  let t = #;
  any(rules, t.dl_speed >= bytes(string(#.down)+"mib") && t.up_speed <= bytes(string(#.up)+"mib"))
})
```

#### 基于流行度删种

From https://catcat.blog/docker-vertex-pt.html

```js
let config = {
  "minSeedTime": duration("168h"),
  "ratioThreshold": 3,
  "ratioDecayPerDay": 0.1,
  "maxUpSpeed": bytes("1mib"),
};

filter(torrents, {
  let t = #; // 当前种子

  let hasMinSeedTime = t.seeding_time >= config.minSeedTime; // 最低做种时间
  let completed = t.seeding_time.Seconds() > 0; // 种子是否开始过做种（完成下载）
  let hasLowUpSpeed = t.up_speed < config.maxUpSpeed; // 种子是否达到预设上传速度

  let overtimeDays = max(0, (t.time_elapsed - config.minSeedTime).Hours()) / 24; // 超出最低做种时间的时长
  let ratioLimit = config.ratioThreshold + overtimeDays * config.ratioDecayPerDay; // 动态分享率上限
  let hasLowRatio = t.ratio < ratioLimit;
  
  hasMinSeedTime && completed && hasLowRatio && hasLowUpSpeed
})
```
