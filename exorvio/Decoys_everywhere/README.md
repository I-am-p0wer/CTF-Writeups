## Decoys_everywhere

Easy

+50 XP

Captured
This config file contains several flag-shaped strings. The comment at the top tells you which one the challenge author marked as real. Submit only that one.


app.conf
```
# The real flag is on the line tagged REAL. Everything else is a decoy.
banner = flag{this_is_a_decoy}
theme = flag{also_a_decoy}
; REAL secret = flag{trust_the_marker_c9eb92b5a8}
footer = flag{nope}
```

## Solution

```
REAL secret = flag{trust_the_marker_c9eb92b5a8}
```

## Flag

```
flag{trust_the_marker_c9eb92b5a8}
```