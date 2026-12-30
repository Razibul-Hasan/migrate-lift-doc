---
description: Move a site to a new host or domain by connecting two WordPress sites.
---

# Migrate to a new site

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

## Before you start

- Install and activate MigrateLift on **both** sites, ideally the newest version.
- Both sites need a valid HTTPS address.

![The Migrate tab](.gitbook/assets/migrate.png)

*The Migrate tab.*

## Step 1: Connect the two sites

1. On the **new** site, open **Migrate**, choose **Receive a site** and make a key. It starts with `MLPAIR:` and works for 15 minutes.
2. On the **old** site, open **Migrate**, keep **Send this site** selected, paste the key and click **Connect to the new site**.

The sites talk directly to each other and no passwords are shared. Only the old site can send, and the new site can't change the old one.

## Step 2: Choose, check and transfer

1. **Contents:** make a fresh backup (best choice) or use one you already have.
2. **Checks:** review what the new site reports about itself, such as its free space.
3. **Transfer:** the copy waits in a protected folder on the new site. Keep the page open on the old site until it finishes. The new site isn't changed yet.

## Step 3: Switch over

1. **Options:** choose how to replace files and the database. You can keep the new site's administrator account.
2. **Confirm** the switch.
3. **Finish:** the new site is switched over and checked. It shows a short maintenance page while this happens.

You can undo the move for **7 days**, on the new site under **MigrateLift → Restore**.

{% hint style="success" %}
**After migrating:** check pages, links, media and key features. Point your domain to the new host when you are ready, then disconnect the two sites. An unused connection also ends by itself after 90 days.
{% endhint %}

## Prefer a manual move?

[Create a backup](backups.md), download it, then upload it on the new site under [Restore](import-restore.md).

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
