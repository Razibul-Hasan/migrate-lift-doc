---
description: Choose how backups are packed and what is left out.
---

# Settings

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

![Settings page](.gitbook/assets/settings.png)

*The Settings tab. Click **Save settings** after a change.*

## Compression

**How to pack:**

- **Balanced** (best choice): a good mix of size and speed.
- **Fastest:** quick and light, good for shared hosting.
- **Smallest:** smaller files, more work for the server.

**File type:**

- **.tgz** (best choice): works well for big sites.
- **.zip:** opens on any computer.

Cloud backups are always saved as `.zip` pieces.

**Don't pack photos and videos again** (best choice) saves time, because they are already small.

## What to leave out

- **Cache folders**
- **Log files**
- **Backups from other plugins** (UpdraftPlus, All-in-One WP Migration, WPvivid)
- **Your own list:** one folder or pattern inside wp-content on each line, such as `uploads/large-temp-folder` or `*.bak`

## Other sections

- **Cloud storage:** [add a place](cloud-storage.md), or set up Google Drive with your own Google project.
- **Clean up:** removes leftover files from backups and uploads that didn't finish. Your backups stay.
- **Your server:** details that are useful when you ask for support.

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
