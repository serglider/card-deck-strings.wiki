## How to get a card string

### Deck
To get a card string you can use a name or id. The both are case insensitive.
```js
const as = CardDeck.getCard('AS');
const aceOfSpades = CardDeck.getCard('Ace of Spades');
````

Name | ID | Name | ID | Name | ID | Name | ID
--- | --- |--- | --- | --- | --- |--- | --- 
Ace of Spades | as | Ace of Hearts | ah | Ace of Clubs | ac | Ace of Diamonds | ad
Two of Spades | 2s | Two of Hearts | 2h | Two of Clubs | 2c | Two of Diamonds | 2d
Three of Spades | 3s | Three of Hearts | 3h | Three of Clubs | 3c | Three of Diamonds | 3d
Four of Spades | 4s | Four of Hearts | 4h | Four of Clubs | 4c | Four of Diamonds | 4d
Five of Spades | 5s | Five of Hearts | 5h | Five of Clubs | 5c | Five of Diamonds | 5d
Six of Spades | 6s | Six of Hearts | 6h | Six of Clubs | 6c | Six of Diamonds | 6d
Seven of Spades | 7s | Seven of Hearts | 7h | Seven of Clubs | 7c | Seven of Diamonds | 7d
Eight of Spades | 8s | Eight of Hearts | 8h | Eight of Clubs | 8c | Eight of Diamonds | 8d
Nine of Spades | 9s | Nine of Hearts | 9h | Nine of Clubs | 9c | Nine of Diamonds | 9d
Ten of Spades | 10s | Ten of Hearts | 10h | Ten of Clubs | 10c | Ten of Diamonds | 10d
Knight of Spades | kns | Knight of Hearts | knh | Knight of Clubs | knc | Knight of Diamonds | knd
Jack of Spades | js | Jack of Hearts | jh | Jack of Clubs | jc | Jack of Diamonds | jd
Queen of Spades | qs | Queen of Hearts | qh | Queen of Clubs | qc | Queen of Diamonds | qd
King of Spades | ks | King of Hearts | kh | King of Clubs | kc | King of Diamonds | kd

### Back

```js
const back = CardDeck.getCardBack();
````

### Jokers
To get a joker string you can use a name or id. The both are case insensitive.
```js
const whiteJoker = CardDeck.getJoker('wj');
const redJoker = CardDeck.getJoker('Red Joker');
````
Name | ID | Name | ID | Name | ID 
--- | --- |--- | --- | --- | --- 
Red Joker | rj | White Joker | wj | Black Joker | nj 

### Trumps
Trump strings are obtained by id. See the trump list [here](https://en.wikipedia.org/wiki/Playing_cards_in_Unicode).  The Fool index is 0.
```js
const fool = CardDeck.getTrump(0);
````