## Brute_a_one_byte_key

Hard
+40 XP
Captured
The flag was XOR-ed with an unknown single byte. There are only 256 possible keys. Try them all and keep the result that starts with flag{.

cipher.txt
```
3c363b3d212933343d363f0538232e3f0538282f2e3f056f623c393c3c3e3f626b27
```

## Solution

```
data = bytes.fromhex('3c363b3d212933343d363f0538232e3f0538282f2e3f056f623c393c3c3e3f626b27')

for k in range(256):
 out = bytes(b ^ k for b in data)
 if out.startswith(b'flag{'):
  print(k, out)
```

```
90 b'flag{single_byte_brute_58fcffde81}'
```

## Flag

```
flag{single_byte_brute_58fcffde81}
```