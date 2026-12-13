## Change_the_number

Medium

+30 XP

A receipt page loads /receipt?id=1001 for your own order. The access log shows what happened when someone changed the id. The flag is in the response for the id that was not theirs

access.log
```
GET /receipt?id=1001 -> 200 "your receipt: pond bread x2"
GET /receipt?id=1002 -> 200 "receipt 1002: flag{idor_is_changing_the_id_e6f73cad6e}"
GET /receipt?id=9999 -> 404 "no such receipt"
```

## Flag

```
flag{idor_is_changing_the_id_e6f73cad6e}
```