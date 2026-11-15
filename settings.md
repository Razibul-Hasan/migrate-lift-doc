---
description: Control archive format, compression level and what gets left out.
---

# Settings and compression

{% hint style="info" %}
**Prefer video?** [Watch the 1-minute tutorial on YouTube](https://youtu.be/_j4BCOmvWJE)
{% endhint %}

![Settings page](.gitbook/assets/settings.png)

*The Settings tab.*

## Compression mode

- **Balanced (default):** a good mix of archive size and server load.
- **Fastest:** lowest CPU use, ideal for shared hosting.
- **Smallest practical:** smallest archives, with higher CPU use.

## Archive format

- **TAR.GZ (.tgz):** the recommended streaming format.
- **ZIP (.zip):** the most portable format.

## Safe exclusions

Turn these on to keep archives small:

- Cache directories (wp-content/cache, LiteSpeed, Wordfence logs and similar)
- Debug and error logs
- Archives from other backup plugins (UpdraftPlus, All-in-One WP Migration, WPvivid)

### Custom exclusion rules

Add one path or wildcard per line, relative to wp-content. For example `uploads/large-temp-folder` or `*.bak`.

## Storage and environment

This section shows your site home URL, the chunked upload buffer size and server diagnostics so you can see what your host supports.

---

{% hint style="success" %}
**Need a hand with your migration?** Talk to a real person, or let our WordPress team handle the move for you.
{% endhint %}

<a href="https://bestwebexpert.com/" class="button primary" data-icon="comments">Live chat with us</a> <a href="https://bestwebexpert.com/" class="button secondary" data-icon="user-plus">Hire bestwebexpert</a> <a href="https://bestwebexpert.com/migrate-lift/" class="button secondary" data-icon="box">MigrateLift product page</a>
