---
description: Quick answers to common questions.
---

# FAQ and troubleshooting

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

## Frequently asked questions

<details>

<summary>Can I move my site to a new host or domain?</summary>

Yes. Use an exported archive or direct site-to-site migration. URLs and file paths are replaced automatically, including inside serialized data.

</details>

<details>

<summary>What is inside a backup?</summary>

The WordPress database and the wp-content folder. Caches, logs, other plugins' backups and existing backup folders are excluded.

</details>

<details>

<summary>Which formats are supported?</summary>

`.tgz` (tar.gz) and `.zip`.

</details>

<details>

<summary>Can I upload very large archives?</summary>

Yes, MigrateLift uploads in chunks and can resume. Your host's own limits and resources still apply.

</details>

<details>

<summary>Does it work on multisite?</summary>

No. WordPress multisite networks are not supported.

</details>

<details>

<summary>What happens if I delete the plugin?</summary>

Deactivating keeps your backups and settings. Deleting the plugin removes its data, including stored archives, so download any backups you need first.

</details>

<details>

<summary>My scheduled backup did not run on time.</summary>

Schedules use WP-Cron, which runs when your site gets visits. On quiet sites, set up a real server cron job to trigger WP-Cron, and check the Activity tab for errors.

</details>

<details>

<summary>The migration cannot connect to the destination.</summary>

Check that both sites use HTTPS, that MigrateLift is active on both, and that the pairing key is fresh. Keys work once and expire after 15 minutes.

</details>

<details>

<summary>Restore says it is blocked.</summary>

The preflight step lists what to fix, such as low disk space or an unsupported PHP version. Fix the blockers, then run the wizard again.

</details>

<details>

<summary>I get a "free disk space is low" warning.</summary>

Lower the retention limit on the Schedule tab, or delete old archives from the Backups tab.

</details>

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
