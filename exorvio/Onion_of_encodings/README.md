## Onion_of_encodings

Medium

+30 XP

Three layers this time: one base64, one hex and one reversal. Peel them in the right order. Tip: after each step, ask what the output looks like now.

onion.txt
```
N2Q2MzYxNjQzODY0MzU2MjMxMzAzMTVmNzI2NTc5NjE2YzVmNzk3MjY1NzY2NTVmNmM2NTY1NzA3YjY3NjE2YzY2
```

## Solution 

Base64 decode

```
7d636164386435623130315f726579616c5f79726
576655f6c6565707b67616c66
```

Hex to text

```
}cad8d5b101_reyal_yreve_leep{galf
```

Reverse text

```
flag{peel_every_layer_101b5d8dac}
```

## Flag

```
flag{peel_every_layer_101b5d8dac}
```