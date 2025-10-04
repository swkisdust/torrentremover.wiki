## 示例

```yaml
log:
  disabled: false
  level: info
daemon:
  disabled: false
  cron_exp: "0 */30 * * * *"
clients:
  qbittorrent:
    type: qbittorrent
    config:
      host: http://127.0.0.1:6881
      username: admin
      password: admin
      insecure_tls: false
  transmission:
    type: transmission
    config:
      host: http://127.0.0.1:9091/transmission/rpc/
  deluge:
    type: deluge
    config:
      host: 127.0.0.1:8112
      username: localclient
      password: admin
      v2: true
profiles:
  - client: qbittorrent
    reannounce: true
    delete_files: true
    delete_delay: 10
    mount_path: /downloads
    strategy:
      - name: tl
        filter:
          trackers:
            - tracker.torrentleech.org
            - tracker.tleechreload.org
          status: Uploading
          excluded_tags: cross-seed
          disk: 100GiB
        expr: |
          filter(torrents, (.seeding_time > duration("192h") && .ratio < 1.03) || (.seeding_time > duration("1h") && .ratio >= 1.03 && .up_speed < bytes("1mib")))
      - name: remove stalled
        filter:
          status: StalledDL
        expr: |
          filter(torrents, now() - .last_activity > duration("30m"))
      - name: crossseed
        filter:
          status:
            - Uploading
            - Error
          tags: cross-seed
          disk: 100GiB
        expr: |
          filter(torrents, .downloaded == 0 && .seeding_time > duration("30m") && .up_speed < bytes("512kib"))
      - name: limit cross-seed up speed
        action: throttle
        limit: 20MiB
        filter:
          status: Uploading
          tags: cross-seed
        expr: |
          filter(torrents, .up_speed >= bytes("25mib"))
```

## 字段

### log

#### `disabled`

禁用日志记录，默认值：`false`

#### `level`

指定日志记录级别。

可用值：`debug | info | warn | error`，默认值 `info`

---

### daemon

#### `disabled`

禁用守护进程模式。如果你想使用系统自带的 cron 调度器，请将其设置为 `true`。

默认值 `false`

#### `cron_exp`

Cron 表达式。示例：`0 */30 * * * *` (每 30 分钟运行一次)

---

### clients

#### `type`

客户端类型。可用值：`qbittorrent | transmission | deluge`

#### `config`

##### `host`

你的 BitTorrent 客户端的监听地址。如果你正在使用 Deluge，请输入你的 **守护进程地址** (例如 `127.0.0.1:58846`)。

##### `username`, `password`

你的 BitTorrent 客户端的登录凭据。

##### `basic_user`, `basic_pass`

你的 BitTorrent 客户端的 Basic Auth 凭据。仅支持 `qbittorrent`。

##### `insecure_tls`

禁用 TLS 完整性检查。仅支持 `qbittorrent`。

##### `v2`

使用 Deluge V2+ 客户端。仅支持 `deluge`。

---

### profiles

#### `client`

你希望使用的客户端名称。

#### `reannounce`

在删除前重新宣告 torrent。如果设置为 `true`，将覆盖策略设置。

默认值 `false`

#### `delete_files`

删除与 torrent 相关联的文件。如果设置为 `true`，将覆盖策略设置。

默认值 `false`

#### `delete_delay`

重新宣告和删除之间的时间间隔（单位：秒）。将被策略设置覆盖。

#### `mount_path`

如果你没有使用 `qbittorrent` 并且想在 `remove` 表达式中使用 `disk` 变量，则此项为必填。

默认值 `5`

#### `strategy`

##### `name`

策略名称。

##### `action`

策略行为。可选值有 `throttle`，`resume`，`pause` 以及 `remove`。

默认值 `remove`

##### `limit`

如 `action` 设为 `throttle` 后需要设置的上传或下载速度。

可以使用常见数据单位，例如 `1MiB` `1GB` `1T` 等。

##### `filter`

###### `categories`

Torrent 分类。仅支持 `qbittorrent`。

###### `tags`

Torrent 标签。仅支持 `qbittorrent` 和 `transmission` (需要最新版本)。

###### `trackers`

追踪器主机名。

###### `status`

Torrent 状态，可用值请参见 https://github.com/swkisdust/torrentremover/blob/9af42d40ffc2d21bc94f0cced97b0831d865a9b9/model/strategy.go#L65-L105

###### `excluded_categories`, `excluded_tags`, `excluded_trackers`, `excluded_status`

上列过滤器的排除版本，并且有更高优先级。

###### `disk`

当磁盘剩余空间（字节）大于 `disk` 且 `disk` 不为 `0` 时，返回空的种子列表（即跳过该策略）。拥有最高优先级。

可以使用常见数据单位，例如 `1MiB` `1GB` `1T` 等。

需要正确配置 `mount_path` 才能使用该过滤器。

##### `reannounce`

每策略的 `reannounce` 选项。

##### `delete_files`

每策略的 `delete_files` 选项。

##### `delete_delay`

每策略的 `delete_delay` 设置。

##### `mount_path`

每策略的 `mount_path` 设置。

##### `remove`

当前策略的 [expr-lang](https://expr-lang.org) 表达式。需要返回一个 `[]any` 值，其中所有元素类型都为 `model.Torrent` (本质上是一个经过过滤的 torrent 数组)。

你可以访问 [Expr examples](https://github.com/swkisdust/torrentremover/wiki/Expr-examples-zh) 查看示例表达式。

表达式环境：

- `torrents` 经策略规则过滤后的 `model.Torrent` 数组。
- `disk` 磁盘剩余空间（字节）。
- `want_space` `strategy.filter.disk` 的值。
- `stats` 选中客户端的会话数据。可用以下字段：
  - `total_dl_speed`: 总下载速度。
  - `total_up_speed`: 总上传速度。
- `bytes` 内置函数，用于将常用数据单位解析为字节（例如 `bytes("10MiB")` = `10485760`）。
- `cmp` 内置比较函数，用于比较 `int64`。当一些条件被满足时会被自动使用。

`model.Torrent` 字段：

- `name` Torrent 名称。
- `ratio` Torrent 的分享率。
- `progress` Torrent 进度。
- `category` Torrent 分类 (仅 `qbittorrent` 支持此字段)
- `tags` Torrent 标签。(仅 `qbittorrent` 和 `transmission` 支持此字段)
- `status` Torrent 状态。
- `size` Torrent 的总文件大小（字节）。
- `leecher` Torrent 的总下载者数量。
- `seeder` Torrent 的总做种者数量。
- `dl_speed` Torrent 的下载速度（Bps）。
- `up_speed` Torrent 的上传速度（Bps）。
- `avg_dl_speed` Torrent 的平均下载速度（Bps）。
- `avg_up_speed` Torrent 的平均上传速度（Bps）。
- `downloaded` 已下载数据量（字节）。
- `uploaded` 已上传数据量（字节）。
- `added_time` Torrent 添加时的时间戳。
- `last_activity` Torrent 最后活动时间戳（下载、上传等）。
- `seeding_time` 总做种时长（秒）。
- `time_elapsed` Torrent 经过时长（秒）。
- `trackers` 种子 Tracker 数组。包含以下字段：
  - `url` Tracker 的 announce URL。
  - `status` Tracker 状态码。（`deluge` 不含该字段）
  - `message` 上一次 Tracker announce 的响应消息。
