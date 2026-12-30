---
description: Save a full copy of your site and keep it on your server or in the cloud.
---

# Create and manage backups

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

## Create a backup

1. Open **MigrateLift** in the WordPress menu, then **Backups**.
2. Click **Create backup**.
3. Choose where to save it: this server, or a [cloud place](cloud-storage.md) you have added.
4. Click **Start backup**.

![Create a full site backup window](.gitbook/assets/create.png)

*Choose where the backup goes, then start.*

![Backup progress with six steps](.gitbook/assets/progress.png)

*A backup is packed and checked in small pieces.*

MigrateLift works through these steps:

1. **Get ready and check disk space.**
2. **Scan files and leave out what isn't needed**, such as caches and other backups.
3. **Export the database:** posts, settings, users and orders.
4. **Pack and send the files** in small pieces, one at a time.
5. **Check every piece.**
6. **Finish and add to your list.**

You can **Run in background**, **Pause** or **Cancel**. You can also close the page: the backup goes on by itself on your server. On a site with few visitors it can go more slowly while the page is closed.

## Manage your backups

Every backup appears under **Your backups**. Search by file name or date, filter by status or type, and change the sort order. Each backup has **Restore**, **Verify**, **Details**, **Download** and **Delete** buttons.

![The list of backups](.gitbook/assets/backups.png)

*A verified backup, ready to restore.*

### Backup details

Click **Details** to see the size, the check result, the site it came from, how many database tables and files are inside, and where it is kept. From here you can also **Verify now**, **Restore**, **Delete backup** or **Download as one file**. That one file can be uploaded on any site with MigrateLift.

![Backup details window](.gitbook/assets/manifest.png)

*Backup details.*

{% hint style="info" %}
**What is included?** The database and the wp-content folder. Caches, logs, other backups, `.git` and `node_modules` folders are left out. WordPress core files are not part of the backup.
{% endhint %}

{% hint style="warning" %}
**Backups are not encrypted.** They hold personal data such as names, email addresses and orders. Keep them somewhere only you can open.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
