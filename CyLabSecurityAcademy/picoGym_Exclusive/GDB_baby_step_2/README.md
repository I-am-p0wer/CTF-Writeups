## GDB_baby_step_2

Reverse Engineering
Easy

by LT 'syreal' Jones
Can you figure out what is in the eax register at the end of the main function? Put your answer in the academy flag format: academy{n} where n is the contents of the eax register in the decimal number base. If the answer was 0x11 your flag would be academy{17}. Debug this

## Solution

Mainにbreak

![](Pasted%20image%2020261211124213.png)

Mainの最後は`0x401142`

![](Pasted%20image%2020261211124248.png)


mov eax,[rbp-4]
の後にbreakさせる

![](Pasted%20image%2020261211124746.png)

![](Pasted%20image%2020261211124426.png)

EAXは`0x4af4b`

10進数に直すと

```
307019
```

また、

```
cmp eax,[rbp-0Ch]
```

における
```
[rbp-0Ch]
```
は

![](Pasted%20image%2020261211125458.png)

```
0x00007fffffeffd70- 0x0C = 0x00007fffffeffd64
```

となり

`0x00007fffffeffd64`をメモリマップで見ると、

![](Pasted%20image%2020261211125830.png)


```
メモリ上： 5f 02 00 00
整数値：   00 00 02 5f
```

となるので、`[rbp-0Ch]`は`607`となる。

## Flag

```
academy{307019}
```