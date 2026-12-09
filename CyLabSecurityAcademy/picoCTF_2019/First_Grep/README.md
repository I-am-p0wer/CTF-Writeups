## First_Grep

picoCTF 2019
Can you find the flag in the file? This would be really tedious to look through manually, something tells me there is a better way.

## Solution

```bash
localhost:~# grep -Eo 'picoCTF\{[^}]+\}' file
picoCTF{grep_is_good_to_find_things_e3C4b360}
```

## Flag

```
picoCTF{grep_is_good_to_find_things_e3C4b360}
```

