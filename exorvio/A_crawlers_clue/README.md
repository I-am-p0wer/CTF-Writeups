## A_crawlers_clue

Easy

+20 XP

Find the path in robots.txt, then inspect the matching response artifact. Recover its flag.

robots.txt
```
User-agent: *
Disallow: /archive/handoff
```

## Solution

handoffをみる。

```
archive-handoff.http
```

```
HTTP/1.1 200 OK
Content-Type: text/plain

Archived handoff: 
flag{robots_is_not_a_lock_21cab0ba48}
```

## Flag
```
flag{robots_is_not_a_lock_21cab0ba48}
```