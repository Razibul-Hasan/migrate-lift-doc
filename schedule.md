---
description: Let MigrateLift back up your site automatically.
---

# Scheduled backups

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

![Backup schedule page](.gitbook/assets/schedule.png)

*The Schedule tab.*

## Set up automatic backups

1. Open the **Schedule** tab and switch on **Enable Automated Backups**.
2. Choose a **Backup Frequency**: Every Day, Once a Week, or Manual Only.
3. For weekly backups, pick the **Day of the Week**.
4. Set the **Execution Time** in your site timezone. Off-peak hours are best.
5. Set the **Retention Limit** from 1 to 60 snapshots. Older backups are removed automatically.
6. Click **Save Changes**.

Use **Run Schedule Now** to test the process immediately.

## Alerts and storage

- **Alert on repeated failures:** emails the administrator if an automated backup still fails after retries (at most once every 24 hours).
- **Alert on low disk space:** emails a warning when free space drops below 50 MB.
- The Server Storage Capacity panel shows free space and the estimated space your retained backups use.

{% hint style="info" %}
**Note:** schedules run on WP-Cron, so timing depends on site traffic and your hosting environment.
{% endhint %}

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
