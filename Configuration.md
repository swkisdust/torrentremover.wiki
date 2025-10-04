## Example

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

Cron expression. Example: `0 */30 * * * *` (run every 30 minutes)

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

##### `v2`

Use Deluge v2+ client. Only supported by `deluge`.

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

##### `action`

Strategy action. Available values are `throttle`, `resume`, `pause`, and `remove`.

Default value `remove`

##### `limit`

Upload / Download speed to set if `action` was set to `throttle`.

Common data units can be used, for example: `1MiB` `1GB` `1T`.

##### `filter`

###### `categories`

Torrent categories. Only supported by `qbittorrent`.

###### `tags`

Torrent tags / labels. Only supported by `qbittorrent` and `transmission` (require a recent version).

###### `trackers`

Tracker hosts.

###### `status`

Torrent status, for available values please see https://github.com/swkisdust/torrentremover/blob/9af42d40ffc2d21bc94f0cced97b0831d865a9b9/model/strategy.go#L65-L105

###### `excluded_categories`, `excluded_tags`, `excluded_trackers`, `excluded_status`

Counterparts of the corresponding settings and override them.

###### `disk`

If the free space (in bytes) on disk is greater than the value of `disk` and the value of `disk` is not `0`, an empty torrent list will be returned, which means skipping the current strategy completely. This filter has the highest priority.

Common data units can be used, for example: `1MiB` `1GB` `1T`.

In order to use this filter, you must ensure that `mount_path` is a valid value.

##### `reannounce`

Per-strategy `reannounce` option.

##### `delete_files`

Per-strategy `delete_files` option.

##### `delete_delay`

Per-strategy `delete_delay` setting.

##### `mount_path`

Per-strategy `mount_path` setting.

##### `expr`

The strategy expression in [expr-lang](https://expr-lang.org). Needs to return a `[]any` with all elements' type as `model.Torrent` (which is basically an array of filtered torrents).

You can visit [Expr examples](https://github.com/swkisdust/torrentremover/wiki/Expr-examples) to see the example expressions.

Expression environment:

- `torrents` Array of `model.Torrent` filtered by the strategy rules.
- `disk` Free space on disk in bytes.
- `want_space` Value of `strategy.filter.disk`.
- `stats` Current session status of the selected client. Available fields:
  - `total_dl_speed`: Total download speed.
  - `total_up_speed`: Total upload speed.
- `bytes` Built-in function to parse common data units to bytes (e.g. `bytes("10MiB")` = `10485760`).
- `cmp` Built-in compare function to compare `int64` values. This is mainly used on 32-bit systems, and it will be automatically used when specific conditions are met. View [Expr examples](https://github.com/swkisdust/torrentremover/wiki/Expr-examples) for details.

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
- `trackers` Array of torrent trackers. Contains the following fields:
  - `url` Tracker announce URL.
  - `status` Tracker status code. (Not available in `deluge`)
  - `message` Response message of the last tracker announce.
