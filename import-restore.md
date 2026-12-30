---
description: Choose or upload a backup, check it, then restore it with a way back.
---

# Restore a backup

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

## Choose a backup

Open the **Restore** tab. Nothing on your site changes until you confirm.

![The Restore tab](.gitbook/assets/import.png)

*The Restore tab.*

- **Choose a backup:** pick one from your list.
- **Upload from this computer:** a `.tar`, `.tgz` or `.zip` file made by MigrateLift. It is sent in small parts, so your server's upload limit doesn't matter. If the connection drops, choose the same file and it goes on.
- **Already on the server:** copy the file with SFTP or your host's file manager into the private folder shown on screen. Best for very big backups.
- **From the cloud:** restore from a [cloud place](cloud-storage.md).

{% hint style="success" %}
**Good to know:** uploading only adds the backup to your list. It doesn't change your site.
{% endhint %}

## The restore steps

1. **Choose** a backup.
2. **Verify:** MigrateLift checks that the backup is complete and shows the site it came from.
3. **Checks:** your server is checked before anything changes.
4. **Options:** choose what to replace.
5. **Confirm:** type your site's address, for example `example.com`, so the wrong site isn't restored.
6. **Restore.**
7. **Report:** see what happened.

![Restore checks](.gitbook/assets/restore-checks.png)

*Step 3: checks.*

## Choose what to replace

![Restore options](.gitbook/assets/restore-options.png)

*Step 4: the best choices are already selected.*

**Files** (themes, plugins and uploads):

- **Replace matching files, keep your extra ones** (best choice).
- **Only add missing files.**
- **Make it exactly like the backup**, which deletes extra themes, plugins and uploads.

**Database** (posts, pages, users and settings):

- **Replace the database** (best choice).
- **Keep the current database and restore only files.**

Turn on **Keep your administrator account** so you don't get locked out. **What will change** shows how many files and tables are affected.

![Restore confirmation](.gitbook/assets/restore-confirm.png)

*Step 5: confirm.*

The new files and tables are prepared beside your live site, then switched over. Visitors see a short maintenance page. Web addresses are updated for you if the backup came from another address.

## Undo a restore

If your home page breaks after a restore, the old site comes back by itself. You can also undo a restore by hand on the **Restore** tab for **7 days**.

{% hint style="warning" %}
**Important:** anything added after the restore, such as new orders or posts, is lost if you undo. For those 7 days the old files and tables also need space on your server.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
