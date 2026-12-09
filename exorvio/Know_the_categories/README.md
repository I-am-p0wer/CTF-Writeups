## Know_the_categories

Easy

+20 XP

Captured
Jeopardy CTFs sort challenges into categories. Match each description in the quiz to its category, then take the first letter of each answer in order to build the flag word. Submit it as flag{word}.


quiz.txt
```
Categories: Web, Reversing, OSINT, Crypto, Forensics, Pwn

1. Ciphers, keys and hashes. The flag is hidden by maths.
2. Work out what a program does without its source code.
3. Find facts from public information about a (fictional) target.
4. Inspect a website: its source, cookies, requests and logic.

Answer = first letters of answers 1 to 4, lowercase.
```

## Solution

1~4それぞれの解答の頭文字を全て小文字にして繋げる。

```
1. Ciphers, keys and hashes. The flag is hidden by maths.
```

crypto

```
2. Work out what a program does without its source code.
```

reversing

```
3. Find facts from public information about a (fictional) target.
```

osint

```
4. Inspect a website: its source, cookies, requests and logic.
```

web

## Flag

```
flag{crow}
```