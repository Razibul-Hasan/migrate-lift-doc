---
description: Quick answers to common questions.
---

# FAQ and troubleshooting

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

## Frequently asked questions

<details>

<summary>Can I move my site to a new host or domain?</summary>

Yes. Use a backup file or a direct site-to-site move. Web addresses are replaced, including inside serialized data.

</details>

<details>

<summary>What is inside a backup?</summary>

The WordPress database and the wp-content folder. Caches, logs, other backups, `.git` and `node_modules` folders are left out.

</details>

<details>

<summary>Where can I keep my backups?</summary>

On your server, in Google Drive, OneDrive (personal accounts), Dropbox or an S3-compatible storage bucket.

</details>

<details>

<summary>Are my backups encrypted?</summary>

No. Keep them somewhere only you can open.

</details>

<details>

<summary>Do I have to keep the page open?</summary>

Not for a backup or a restore. During a direct move, keep the page open on the old site while the copy is transferred.

</details>

<details>

<summary>Can I undo a restore?</summary>

Yes, for 7 days, on the Restore tab. Anything added since the restore is lost.

</details>

<details>

<summary>Can I upload very large backups?</summary>

Yes. Uploads are sent in small parts and can resume. You can also copy the file to the server with SFTP.

</details>

<details>

<summary>Does it work on multisite?</summary>

No. WordPress multisite networks are not supported.

</details>

<details>

<summary>What happens if I delete the plugin?</summary>

Deactivating keeps your backups and settings. Deleting removes the plugin's data, including backups on this server. Backups in the cloud stay.

</details>

<details>

<summary>My automatic backup did not run on time.</summary>

WordPress starts timed jobs when your site gets visits. Add the command under **Run at the exact time** to your server's cron jobs, and check the Activity tab for errors.

</details>

<details>

<summary>The two sites cannot connect.</summary>

Check that both sites use HTTPS, that MigrateLift is active on both, and that the key is fresh. Keys expire after 15 minutes.

</details>

<details>

<summary>Restore says it is blocked.</summary>

The Checks step lists what to fix, such as low disk space. Fix it and try again.

</details>

<details>

<summary>I am running out of disk space.</summary>

Keep fewer automatic backups, delete old ones on the Backups tab, or keep copies in the cloud.

</details>


---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
