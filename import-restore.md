---
description: Upload an archive, check it, and restore it with a safety checkpoint.
---

# Import and restore

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

## Import an archive

Open **Import & Restore**. You have three options:

- **Upload from browser:** choose a `.tgz`, `.tar.gz` or `.zip` made by MigrateLift, or drop it on the uploader. Large files upload in 2 MB chunks with automatic retry and checksum verification.
- **Already uploaded to server:** use an archive you placed on the server with cPanel or SFTP.
- **Restore Wizard:** restore from your Backup Library.

![Import and restore page](.gitbook/assets/import.png)

*The Import & Restore page.*

{% hint style="success" %}
**Good to know:** importing only validates the archive and adds it to your Backup Library. It does not replace your live site until you run the Restore Wizard.
{% endhint %}

## The Restore Wizard

1. **Select backup:** pick an archive from the library.
2. **Integrity & manifest verification:** confirms the archive passed its checks and shows the source URL, database prefix and WordPress version.
3. **Destination preflight:** flags blockers that must be fixed, and non-blocking warnings.
4. **Replacement strategy:** choose how files and the database are replaced.

### File replacement options

- **Overwrite matching files, keep destination-only files** (recommended).
- **Add missing only**, preserving every existing file.
- **Synchronize managed WordPress content**, which removes destination-only files in themes, plugins and uploads. You must explicitly confirm this one.

### Database replacement options

- **Replace mapped WordPress tables** (recommended): tables are staged first, then swapped in one atomic step.
- **Keep destination database**: restore files only.

Before anything changes, MigrateLift creates a verified recovery checkpoint of the destination. It then stages files, applies URL search and replace, enters maintenance mode and swaps tables.

{% hint style="warning" %}
**Important:** a restore overwrites destination data. Keep a separate verified backup first, and avoid restoring while a shop or booking site is taking new orders.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
