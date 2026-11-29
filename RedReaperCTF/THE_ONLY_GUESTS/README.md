## THE_ONLY_GUESTS

100 pts
199 解決
easy
Author : Shadowmonarch
OSINT

Autumn, 1974. A young horror writer and his wife drive up a mountain road in Colorado and check into a grand old hotel on the very last night of the season. Tomorrow it closes for winter. Tonight, they are the only guests.

The corridors are long and empty. That night, he has a nightmare. By morning, he has the bones of one of the most famous horror novels ever written.

The hotel still stands, and one room is booked months ahead by people hoping something knocks back.

Find the hotel and the number of the room the couple slept in.

Flag format: RxR{HotelName_RoomNumber}. Use one word for the hotel name and leave out the word "Hotel".

Example: RxR{Ritz_101}

Write your answer below. Format: RxR{...} ⁠‍‌‍‌‍‍‌‍‍‌‌‌‌‍‍‍‍‌‍‌‍‍‌‍‍‌‌‌‌‍‌‌‍‌‍‌‍‍‌‍‍‍‌‌‍‌‍‍‍‌‌‍‌‌‍‍‍‌‌‍‌‌‍‍‍‌‌‌‌‍‍‌‍‌‍‌‌‌‌‌‍‌‌‍‌‍‍‌‍‌‍‌‌‌‌‌‍‌‌‍‍‌‌‌‍‍‌‌‍‍‍‍‍‌‌‌‍‌‍‍‍‌‍‌‌‌‌‌‍‍‌‌‍‍‌‍‍‍‌‌‍‍‌‌‍‍‌‌‍‌‍‌‍‌‍‌‌‌‌‌‍‌‌‍‌‍‌‍‍‍‌‌‍‍‍‌‍‌‌‌‍‍‌‌‍‍‌‌‍‍‍‍‍‌‌‍‍‍‌‍‍‌‌‌‌

## Solution

```
「秋」　「1974年」「コロラド州」　「ホテル」
```
で検索すると
スティーヴン・キングのホラー小説『シャイニング』がヒットする。
自身が家族と宿泊したホテルから着想を得たそう。
ホテル名はThe Stanley Hotelであり、原作では217号室、映画では237号室だった。

よって

```
{Stanley_217}
{Stanley_237}
```
の2択になるが、小説なので

```
{Stanley_217}
```
が正解となる。

## Flag

```
RxR{Stanley_217}
```