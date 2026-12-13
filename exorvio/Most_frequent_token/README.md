## Most_frequent_token

Medium

+30 XP

Captured
The flag word is whichever token appears most often in this log. Count them with a script (or a terminal pipeline), then submit flag{token}.

```
quack count_then_sort bread bread splash quack splash count_then_sort bread splash count_then_sort quack count_then_sort bread count_then_sort bread count_then_sort bread count_then_sort splash count_then_sort bread count_then_sort count_then_sort splash count_then_sort bread splash splash bread count_then_sort quack count_then_sort
```

## Solution


各トークンの出現回数を数えると以下の通り。

• count_then_sort: 13回

• bread: 9回

• splash: 7回

• quack: 4回


最も出現回数が多いトークンは count_then_sort 

## Flag
```
flag{count_then_sort}
```