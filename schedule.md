---
description: Let MigrateLift back up your site automatically.
---

# Automatic backups

{% hint style="info" %}
**Prefer video?** [Watch the video tutorial on YouTube](https://youtu.be/aQ9EHazJvjo)
{% endhint %}

Automatic backups are on the **Backups** tab, below your list of backups.

![Automatic backups settings](.gitbook/assets/schedule.png)

*The Automatic backups section.*

## Set them up

1. Turn on **Turn on automatic backups**.
2. Choose **How often**: Every day, Once a week or Only when I ask.
3. For weekly backups, pick the **Day of the week**.
4. Set the **Time** in your site's time zone. Choose a quiet time.
5. Set **How many backups to keep**, from 1 to 60. After a new backup succeeds, older ones above this number are deleted.
6. Under **Save copies in**, choose this server or a [cloud place](cloud-storage.md).
7. Click **Save changes**.

Use **Run schedule now** to test it right away.

## Space and alerts

- **Email me if backups keep failing:** at most one email in 24 hours.
- **Email me when disk space is low:** when less than 50 MB is free.
- **Send emails to:** the address that receives these alerts.

You can also see the free space on your server and about how much your kept backups will need.

## Run at the exact time

WordPress starts timed jobs when someone visits your site, so a night backup may wait for the first visitor. To run it on time, copy the command under **Run at the exact time** into your server's cron jobs.

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
