
## Bases

This challenge can be completed in the browser with CyberChef
General Skills
Easy
by Sanjay C/Danny T
·
picoCTF 2019
What does this bDNhcm5fdGgzX3IwcDM1 mean? I think it has something to do with bases.

## Solution

```Python
import base64

print(base64.b64decode('bDNhcm5fdGgzX3IwcDM1'))
```

```
b'l3arn_th3_r0p35'
```

## Flag
```
picoCTF{l3arn_th3_r0p35}
```