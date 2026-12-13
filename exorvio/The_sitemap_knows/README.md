The sitemap knows

Easy

+20 Xp

robots.txt lists paths the site would rather crawlers skip. One points at a backup. The matching response is included. Recover the flag

robots.txt
```

User-agent: *
Disallow: /old/
Disallow: /backup/config.bak
Disallow: /admin

```

backup-config.bak.txt
```
DB_HOST=localhost
ADMIN_NOTE=flag{backups_leak_secrets_9b3f6d58d4}
DB_PASS=changeme
```


## Flag

```
flag{backups_leak_secrets_9b3f6d58d4}
```