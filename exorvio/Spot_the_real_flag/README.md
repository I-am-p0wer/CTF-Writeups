## Spot_the_real_flag

Easy

+20 XP

A scoreboard accepts only answers in the exact format flag{...}. Three strings in this chat log look like flags. Only one matches the format the rules describe (lowercase words joined by underscores, wrapped in flag{}). Submit it.

## Solution

team-chat.log
```
[19:02] ana: found something: FLAG{FORMAT_MATTERS_6DFA31CBC7}
[19:03] ben: scoreboard rejected it
[19:04] ana: what about flag(format_matters)
[19:04] ben: rejected again, those are round brackets
[19:06] cy: decoded the banner properly: flag{format_matters_6dfa31cbc7}
[19:06] cy: submitting
```

## Flag

```
flag{format_matters_6dfa31cbc7}
```