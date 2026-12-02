## NUM83R5_3

40

19 5 3 14 5 9 18 5 16 24 5 18 21 15 25 20 21 15 2 1 23 15 14 11 5 13 20 5 12 5 19 1 5 12 16 25 3 1 7 5 12 19 9 7 1 12 6 5 8 20 18 1 6 15 19 5 13 1 7 19 9 8 20 7 14 9 25 15 10 14 5 5 18 1 21 15 25 5 16 15 8 25 12 12 1 5 18 9 25 1 19 15 20 4 5 20 14 1 23 20 19 21 10 9

E.g., {somestring}

```python
num = '19 5 3 14 5 9 18 5 16 24 5 18 21 15 25 20 21 15 2 1 23 15 14 11 5 13 20 5 12 5 19 1 5 12 16 25 3 1 7 5 12 19 9 7 1 12 6 5 8 20 18 1 6 15 19 5 13 1 7 19 9 8 20 7 14 9 25 15 10 14 5 5 18 1 21 15 25 5 16 15 8 25 12 12 1 5 18 9 25 1 19 15 20 4 5 20 14 1 23 20 19 21 10 9'.split(' ')
alp ='abcdefghijklmnopqrstuvwxyz'

result =''
for i in num:
	#配列は0から始まるので-1する
	result += str(alp[int(i)-1])
	
print(result)
```

```
secneirepxeruoytuobawonkemtelesaelpycagelsigalfehtrafosemagsihtgniyojneerauoyepohyllaeriyasotdetnawtsuji
```

```Python
text = 'secneirepxeruoytuobawonkemtelesaelpycagelsigalfehtrafosemagsihtgniyojneerauoyepohyllaeriyasotdetnawtsuji'

print(text[::-1])
```

```
ijustwantedtosayireallyhopeyouareenjoyingthisgamesofartheflagislegacypleaseletmeknowaboutyourexperiences
```

## Flag

```
{legacy}
```