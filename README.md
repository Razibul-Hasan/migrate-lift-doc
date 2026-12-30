---
description: Back up, restore and migrate your WordPress site from one simple dashboard. Start here to find your way around.
---

# MigrateLift Documentation

{% embed url="https://youtu.be/aQ9EHazJvjo" %}

## What is MigrateLift?

MigrateLift copies your WordPress **database** and **wp-content** folder (themes, plugins and uploads) into a checked backup. Keep it on your server or in the cloud, restore it later, or move your site to another host or domain.

- [**Getting started**](getting-started.md): install, activate and open the plugin.
- [**Create a backup**](backups.md): packed and checked in small pieces.
- [**Cloud storage**](cloud-storage.md): keep a copy outside your server.
- [**Restore**](import-restore.md): check a backup, restore it, and undo if needed.
- [**Migrate to a new site**](migrate.md): connect two sites and transfer directly over HTTPS.
- [**Automatic backups**](schedule.md): daily or weekly, with a limit on how many to keep.
- [**Settings**](settings.md): compression and what to leave out.

## Key features

- **Full site backups:** database and wp-content.
- **Cloud backups:** Google Drive, OneDrive, Dropbox or an S3-compatible bucket.
- **Automatic URL replacement** that keeps PHP-serialized data intact.
- **Direct site-to-site migration** over HTTPS, with no cloud account needed.
- **Undo a restore** for 7 days.
- **Work that carries on:** backups and restores continue when you close the page.

{% hint style="info" %}
**Before you begin:** a restore replaces data on the site. Keep a separate verified backup before restoring or migrating a production website.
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
