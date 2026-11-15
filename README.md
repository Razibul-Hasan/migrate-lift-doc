---
description: Back up, restore and migrate your WordPress site from one simple dashboard. Start here to find your way around.
---

# MigrateLift Documentation

{% embed url="https://youtu.be/_j4BCOmvWJE" %}

## What is MigrateLift?

MigrateLift packs your WordPress **database** and **wp-content** folder (themes, plugins and uploads) into one compressed archive. You can keep it as a backup, restore it later, or move it to another host or domain with automatic URL replacement.

- [**Getting started**](getting-started.md) — Install, activate and open the plugin in two minutes.
- [**Create a backup**](backups.md) — One click, six safe steps, a verified archive.
- [**Import & restore**](import-restore.md) — Upload an archive and restore with a safety checkpoint.
- [**Migrate to a new site**](migrate.md) — Pair two sites and transfer directly over HTTPS.
- [**Scheduled backups**](schedule.md) — Daily or weekly automatic backups with retention.
- [**Settings**](settings.md) — Compression, formats and exclusion rules.

## Key features

- **One archive:** database and wp-content in a single `.tgz` or `.zip` file.
- **Automatic URL replacement** that keeps PHP-serialized data intact.
- **Direct site-to-site migration** over HTTPS with single-use pairing keys, no cloud storage account needed.
- **Chunked uploads** with resume support for large archives.
- **Restore safeguards:** preflight checks, a safety checkpoint, staged file replacement and database table swapping.
- **Scheduled backups** with WP-Cron and rolling retention (1 to 60 copies).

{% hint style="info" %}
**Before you begin:** a restore replaces data on the destination site. Always keep a separate verified backup before restoring or migrating a production website.
{% endhint %}

## Requirements

- WordPress 6.6 or newer
- PHP 7.4 or newer
- Single-site WordPress (multisite networks are not supported)
- HTTPS on both sites for direct site-to-site migration

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
