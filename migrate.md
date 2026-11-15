---
description: Move a site to a new host or domain by pairing two WordPress installs and sending the archive directly.
---

# Migrate to a new site

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

## Before you start

- Install and activate MigrateLift on **both** sites.
- Both sites need a valid HTTPS address.
- Keep the Migrate screen open while the transfer runs.

![Migrate Site page](.gitbook/assets/migrate.png)

*The Migrate Site page.*

## Step 1: Pair the sites

1. On the **destination** site, open **Migrate Site → Receive Site** and click **Generate New Pairing Key**. The key starts with `MLPAIR:`, works once and expires after 15 minutes.
2. On the **source** site, open **Send Site**, paste the key and click **Connect to Destination**.

The connection is authenticated with HMAC-SHA256 request signing. No passwords or cloud accounts are stored.

## Step 2: Check the destination

MigrateLift runs remote preflight checks, including free disk space and PHP version on the destination, and shows a preview of the changes.

## Step 3: Transfer and restore

1. MigrateLift creates a full backup snapshot of the source.
2. The archive is sent over HTTPS and verified with a SHA-256 checksum.
3. The destination site is **not changed until you confirm the restore**.
4. After confirmation, the destination creates a safety checkpoint, replaces files and swaps database tables, and URLs are updated automatically.

{% hint style="success" %}
**After migrating:** check pages, links, media and key features on the new site.
{% endhint %}

## Prefer a manual move?

Create a backup, download the archive, then upload it on the destination under [Import & Restore](import-restore.md).

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
