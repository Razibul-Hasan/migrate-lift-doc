---
description: Keep a copy of your backups outside your server.
---

# Cloud storage

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

A backup that lives only on your server is lost if the server breaks. Add a cloud place to keep a copy somewhere else.

![Choosing a cloud place](.gitbook/assets/cloud.png)

*Pick a place you already use.*

## Supported places

| Place | Notes |
| --- | --- |
| **Google Drive** | Connect with one button, or use your own Google project. |
| **OneDrive** | Personal Microsoft accounts only, not work or school accounts. |
| **Dropbox** | Backups stay in the MigrateLift app folder. |
| **Storage bucket** | Backblaze B2, Cloudflare R2, Amazon S3, Wasabi, DigitalOcean Spaces or another S3-compatible service. Good for very big sites. |

## Add a place

1. Open **Backups** and click **Add cloud storage**.
2. **Choose a place.**
3. **Sign in**, or enter your bucket key.
4. Run the **Quick test**.

After that, choose the place when you [create a backup](backups.md), or for [automatic backups](schedule.md). MigrateLift itself sets no size limit, but your storage plan might, so check your free space first.

## Restore from the cloud

On any site with MigrateLift, connect the same place, open **Restore** and choose **From the cloud**. You don't have to download the backup first.

{% hint style="info" %}
**Google sign-in:** the one-button Google Drive connection goes through a small sign-in helper run by Best Web Expert. Your backups never pass through it. To avoid the helper, open **Settings** and use your own Google project.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
