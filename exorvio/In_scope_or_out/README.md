## In_scope_or_out

Easy

+20 XP

Captured
The brief lists what you may test. The flag is the hostname that is in scope, written as flag{hostname} with dots replaced by underscores.

## Solution

brief.txt

```
Challenge: Bread Login
Target: http://lab.pondside.test/login (practice target, built to be broken)

Out of scope:
- the scoreboard at scoreboard.pondside.test
- the organisers' email
- any site that is not listed above

If in doubt, ask in #help before testing.
```

Hostは`lab.pondside.test`なので`.`を`_`に置き換える。

## Flag

```
flag{lab_pondside_test}
```