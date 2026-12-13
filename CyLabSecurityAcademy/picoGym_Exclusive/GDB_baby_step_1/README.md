## GDB_baby_step_1

Reverse Engineering

Easy

by LT 'syreal' Jones
Can you figure out what is in the eax register at the end of the main function? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}. 

## Solution

[Binb]
https://69.bzh/

Mainにブレークポイントを仕掛ける。

![](Pasted%20image%2020261211120203.png)

Mainでブレーク

![](Pasted%20image%2020261211120410.png)

Mainの範囲は`0x1129-0x114c`まで

EAXに最後に入る数値は`0x86342`

![](Pasted%20image%2020261211120717.png)

![](Pasted%20image%2020261211120904.png)

これを10進数に変換すると

```
549698
```

## Flag

```
academy{549698}
```
