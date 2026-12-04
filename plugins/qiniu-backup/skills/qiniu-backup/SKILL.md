---
name: qiniu-backup
description: >
  Install or reconfigure a daily Qiniu Kodo backup of a directory. Each run
  uploads one archive and keeps only the newest objects under a prefix.
  Bucket, AK/SK, source directory, suffix, prefix, and retention count are
  configuration. Use when the user asks for a Qiniu backup, 七牛备份,
  对象存储备份, acme.sh backup to object storage, or runs /qiniu-backup.
---

# Qiniu backup

Install a daily backup that uploads one gzip archive to a Qiniu Kodo bucket and deletes older objects under the same prefix. The script uses only the Python standard library.

Do not put AK/SK in the unit files, the repo, command output, or memory. The bucket must be private. The script refuses a public bucket because the archive can contain private keys.

## Settings

Copy `references/qiniu-backup.env.example`. That file is the list of keys and defaults. Fill it from what the user asked. Do not invent AK/SK.

`BACKUP_ROOT` must not contain the env file. With an empty `BACKUP_SUFFIX`, the whole directory is packed.

Retention deletes only objects under `QINIU_PREFIX`. It does not clean the rest of the bucket.

The timer's `OnCalendar` uses the host timezone from `/etc/localtime`. Do not set `Timezone=` in the unit. systemd 252 on Debian 12 ignores that key. Default schedule is `*-*-* 06:40:00` with `RandomizedDelaySec=5min`. Replace `OnCalendar` when the user names a clock time.

## Already installed

If `/usr/local/sbin/qiniu-backup` and `/root/.config/qiniu-backup.env` exist, keep the current AK/SK. Change only the settings the user named. A second backup uses another env file and passes that path as the first argument of `ExecStart`.

## Files

Paths below are relative to this skill's directory. Copy them, then install:

| Skill path | Install path |
| --- | --- |
| `scripts/qiniu-backup` | `/usr/local/sbin/qiniu-backup` |
| `units/qiniu-backup.service` | `/etc/systemd/system/qiniu-backup.service` |
| `units/qiniu-backup.timer` | `/etc/systemd/system/qiniu-backup.timer` |

Write the filled env file to `/root/.config/qiniu-backup.env`, mode `600`, owner root. Install the script mode `755`. If `OnCalendar` changed, edit the timer after copying it.

On a host without systemd, install the script and add a cron line instead of the timer. Use the host timezone:

```
40 6 * * * /usr/local/sbin/qiniu-backup
```

## Prove it

Enable the timer, then run the script once:

```bash
systemctl daemon-reload
systemctl enable --now qiniu-backup.timer
/usr/local/sbin/qiniu-backup
```

A good run prints `qiniu-backup ok` with `region`, `key`, `hash`, `kept`, and `deleted`. List the prefix and confirm the new key is present, its size matches `bytes`, and objects outside the prefix are still there. Do not download the archive.

`systemctl list-timers qiniu-backup.timer` shows the next run. `Persistent=true` runs a missed schedule after boot.

## Memory

Record the bucket, prefix, backup root, suffix, keep count, timer schedule, env path, and that the bucket is private. Do not record AK/SK.
