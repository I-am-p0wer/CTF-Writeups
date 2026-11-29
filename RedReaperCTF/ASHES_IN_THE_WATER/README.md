## ASHES_IN_THE_WATER
100 pts
117 解決
easy
Author : Shadowmonarch

New England, 1892. "Consumption" is wiping out a farming family one by one: first the mother, then the eldest daughter, then a 19-year-old girl buried in the dead of winter. Now the only son is coughing blood.

The neighbours whisper that one of the dead isn't resting. On a cold March day, the men of the village go to the family plot with shovels. Two of the bodies are just what you'd expect. The third, two months in the ground, still has blood in her heart.

They cut the heart out, burn it on a nearby rock, stir the ashes into water, and give it to the dying brother to drink.

The Reaper wants three things for the ledger:

The town where this happened
The first name of the brother who drank the ashes
The exact date the bodies were dug up
Flag format: RxR{Town_FirstName_DDMMYYYY}

Example: RxR{Salem_John_31101700} 

## Solution

Wikipediaがみつかる

[マーシー・ブラウンの吸血鬼事件](https://en.wikipedia.org/wiki/Mercy_Brown_vampire_incident)

```
In Exeter, Rhode Island, several members of George and Mary Brown's family suffered tuberculosis infections in the final two decades of the 19th century. Tuberculosis was called "consumption" at the time, and was a devastating and much-feared disease.
```

```
In Exeter, Rhode Island
```
より`The town where this happened`は`Exeter`

```
George Brown was persuaded to give permission to exhume several bodies of his family members. Villagers, the local doctor (Dr. Harold Metcalf), and a newspaper reporter exhumed the bodies on March 17, 1892.[1] The bodies of both Mary Eliza and Mary Olive exhibited the expected level of decomposition, so they were thought not to have been the cause. During examination, Dr. Metcalf reported that Mercy Brown's body was also at a normal level of decomposition, and although blood had dripped out of her heart and liver, the amount was to be expected from a corpse buried for the same length of time.[2]
```

より

```
March 17, 1892
```

よって
`The exact date the bodies were dug up`は
```
17031892
```

```
As superstition dictated, Mercy's heart and liver were burned, and the ashes were mixed with water to create a tonic which was given to Edwin in an effort to resolve his illness and stop the influence of the undead. The young man died two months later.[1] What remained of Mercy's body was buried in the cemetery of the Baptist Church in Exeter.
```

`The first name of the brother who drank the ashes`は

```
Edwin
```
## Flag

```
RxR{Exeter_Edwin_17031892}
```