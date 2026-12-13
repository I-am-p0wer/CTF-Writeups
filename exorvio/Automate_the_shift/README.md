## Automate_the_shift

Medium

+30 XP

Each character's code was increased by 5 (mod 256). Decoding 40 numbers by hand is slow. Write a short script (Python on your own machine), or use the Decimal bytes tool with adjustment -5: read the numbers, subtract 5, and print the characters. The output is the flag

numbers.txt
```
107 113 102 108 128 120 104 119 110 117 121 110 115 108 100 103 106 102 121 120 100 109 102 115 105 100 105 106 104 116 105 110 115 108 100 102 60 54 105 104 57 56 54 106 55 130
```

## Solution

```
num = '107 113 102 108 128 120 104 119 110 117 121 110 115 108 100 103 106 102 121 120 100 109 102 115 105 100 105 106 104 116 105 110 115 108 100 102 60 54 105 104 57 56 54 106 55 130'

flag=""
str = num.split(' ')

for i in str:
	flag += (chr(int(i)-5))
	
print(flag)
```

## Flag

```
flag{scripting_beats_hand_decoding_a71dc431e2}
```