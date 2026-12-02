## Can_You_Repeat_That_1

35

Tango Hotel Echo (space) Foxtrot Lima Alfa Golf (space) India Sierra (space) Papa Hotel Oscar November Echo Tango India Charlie

## Solution 

```Python
text = 'Tango Hotel Echo (space) Foxtrot Lima Alfa Golf (space) India Sierra (space) Papa Hotel Oscar November Echo Tango India Charlie'
result = ''

for i in text:
	if i.isupper():
		result +=i
print(result)
```

```
THEFLAGISPHONETIC
```

## Flag

```
{PHONETIC}
```