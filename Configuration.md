## Example

```yaml
log:
  disabled: false
  level: info
daemon:
  disabled: false
  cron_exp: "*/30 * * * *"
clients:
  qbittorrent:
    type: qbittorrent
    config:
      host: http://127.0.0.1:6881
      username: admin
      password: admin
profiles:
  - client: qbittorrent
    strategy:
      - name: crossseed
        filter:
          status: 
            - "uploading"
          tags: cross-seed
        reannounce: true
        delete_delay: 3
        delete_files: true
        mount_path: /downloads
        remove: |
          filter(torrents, disk < bytes("10G") && .size > 100000000 && .time_elapsed > duration("24h"))
```

## Fields

### log

#### `disabled`

Disable logging, default value: `false`

#### `level`

Specify logging level.

Available values: `debug | info | warn | error`, default `info`

---

### daemon

#### `disabled`

Disable daemon mode. If you want to use your system's cron scheduler please set it to `true`.

Default value `false`

#### `cron_exp`

Cron expression. Example: `*/30 * * * *` (run every 30 minutes)

---

### clients

#### `type`

Client type. Available values: `qbittorrent | transmission | deluge`

#### `config`

##### `host`

Listen address of your BitTorrent client. If you are using Deluge, please input your **daemon address** (e.g. `127.0.0.1:58846`).

##### `username`, `password`

Login credentials of your BitTorrent client.

##### `basic_user`, `basic_pass`

Basic auth credentials of your BitTorrent client. Only supported by `qbittorrent`.

##### `insecure_tls`

Disable TLS integrity checks. Only supported by `qbittorrent`.

---

### profiles

#### `client`

Name of the client you are wishing to use.

#### `reannounce`

Reannounce torrents before deletion. Will override strategy settings if set to `true`.

Default value `false`

#### `delete_files`

Delete files associated with the torrent. Will override strategy settings if set to `true`.

Default value `false`

#### `delete_delay`

Time gap between reannounce and deletion (in seconds). Will be overridden by strategy settings.

Default value `5`

#### `mount_path`

Required if you are not using `qbittorrent` and want to use the `disk` variable in the `remove` expression.

#### `strategy`

##### `name`

Strategy name.

##### `filter`

###### `categories`

Torrent categories. Only supported by `qbittorrent`.

###### `tags`

Torrent tags / labels. Only supported by `qbittorrent` and `transmission` (require a recent version).

###### `trackers`

Tracker hostnames.

###### `status`

Torrent status, for available values please see https://github.com/swkisdust/torrentremover/blob/9af42d40ffc2d21bc94f0cced97b0831d865a9b9/model/strategy.go#L65-L105

###### `excluded_categories`, `excluded_tags`, `excluded_trackers`, `excluded_status`

Counterparts of the corresponding settings and override them.

###### `disk`

If the free space (in bytes) on disk is greater than the value of `disk` and the value of `disk` is not `0`, an empty torrent list will be returned, which means skipping the current strategy completely. This filter has the highest priority.

Common data units can be used, for example: `1MiB` `1GB` `1T`

In order to use this filter, you must ensure that `mount_path` is a valid value.

##### `reannounce`

Per-strategy `reannounce` option.

##### `delete_files`

Per-strategy `delete_files` option.

##### `delete_delay`

Per-strategy `delete_delay` setting.

##### `mount_path`

Per-strategy `mount_path` setting.

##### `remove`

The remove expression in [expr-lang](https://expr-lang.org). Needs to return a `[]any` with all elements' type as `model.Torrent` (which is basically an array of filtered torrents).

You can visit https://github.com/swkisdust/torrentremover/wiki/Expr-examples to see the example expressions.

Expression environment:

- `torrents` Array of `model.Torrent` filtered by the strategy rules.
- `bytes` Built-in function to parse common data units to bytes (e.g. `bytes("10MiB")` = `10485760`).
- `cmp` `cmpFloat` Built-in compare functions, used to perform three-way comparisons of 64-bit signed integers and floating-point numbers on 32-bit systems.

`model.Torrent` fields:

- `name` Torrent name.
- `ratio` Share ratio of the torrent.
- `progress` Torrent progress.
- `category` Torrent category (only `qbittorrent` supports this field)
- `tags` Torrent tags / labels. (only `qbittorrent` and `transmission` support this field)
- `status` Torrent status.
- `size` Total file size of the torrent in bytes.
- `leecher` Total leecher count of the torrent.
- `seeder` Total seeder count of the torrent.
- `dl_speed` Download speed of the torrent in Bps.
- `up_speed` Upload speed of the torrent in Bps.
- `avg_dl_speed` Average download speed of the torrent in Bps.
- `avg_up_speed` Average upload speed of the torrent in Bps.
- `downloaded` Downloaded amount of data in bytes.
- `uploaded` Downloaded amount of data in bytes.
- `added_time` Timestamp when the torrent was added.
- `last_activity` Timestamp of the torrent's last activity (download, upload etc.).
- `seeding_time` Duration of the total seeding time in seconds.
- `time_elapsed` Torrent elapsed time in seconds.
