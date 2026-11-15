---
description: Save a full snapshot of your site in one click and keep it safely on your server.
---

# Create and manage backups

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

## Create a backup

1. Open **Tools → MigrateLift → Backups**.
2. Click **Create Backup**. A progress panel opens and the backup starts automatically.

![Backup progress panel with six steps](.gitbook/assets/progress.png)

*The progress panel runs six safe steps.*

MigrateLift works through these steps for you:

1. **Initialize & disk check**: confirms there is enough free space.
2. **Scan files & exclusions**: finds what to include and skips caches and logs.
3. **Database export**.
4. **Stream archive files**: adds your wp-content files to the archive.
5. **Integrity & checksum verification**.
6. **Finalize & register**: adds the archive to your library.

You can **Run in Background**, **Pause** or **Cancel** at any time.

## When it finishes

You see **Snapshot Stored & Verified** with the archive name, final size and space saved. Choose **Download Archive** to keep a copy, or **View Manifest Details** to see what is inside.

![Backup complete](.gitbook/assets/complete.png)

*A verified backup, ready to download.*

## Manage stored archives

Every backup appears in **Server Archives**. Search by file name or date and filter by status or type. Each row has **Verify**, **Details**, **Download** and delete buttons.

![Server archives list](.gitbook/assets/backups.png)

*The Server Archives list.*

### Archive details

Click **Details** to see the checksum status, the origin site's URLs, table prefix and WordPress, PHP and MySQL versions, plus counts of tables and files included.

![Archive details drawer](.gitbook/assets/manifest.png)

*Archive details and manifest.*

{% hint style="info" %}
**What is included?** The database and the wp-content folder. Caches, logs, other backup plugins' archives and existing backup folders are excluded. WordPress core files are not part of the export.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
