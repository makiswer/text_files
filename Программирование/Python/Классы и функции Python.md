---
tags:
  - python
  - программирование
  - ооп
---

# класс
## синтаксис и пример кода
```
class fedoro:
	# self — это сам создаваемый объект
	# name — то, что мы передаем при создании
    def __init__(self, mame: str):

        self.mame = mame # <-- "Приклей" переданное имя к этому объекту навсегда
        
    def get_mame(self):

        return self.mame
          
arduino = input()

app = fedoro(arduino)

print(app.get_mame)
```
## что такое класс
обьединяет функции и данные кладя в своеобразную коробку все функции в классе называються методами и вызываються как метод
## что такое функции
это хранилище данных при функции def внутри может взаимодействовать с ними но при выведение return забывает обо всем
# dwd
```python

import json

from pathlib import Path

  
  

BASE_DIR = Path(__file__).resolve().parent.parent.parent

DECKS_FILE = BASE_DIR / "data" / "decks.json"

  

with open(DECKS_FILE, "r", encoding="utf-8") as file:

    data = json.load(file)

  

class AnkiCore:

    def __init__(self, decks:dict, user="ананимус", value=0):

            # данные пользователя

            self.user = user

            self.value = value

            # карточки

            self.cards = decks

  

    def get_question(self, num_card,):

        answer = self.cards[num_card]["description"]

        return answer

unku = AnkiCore(decks=data)  

num_card = int(input())

print(unku.get_question(num_card))
```


```json
[

  

{

  

    "id": 1,

    "name": "question of the century",

    "description": "denikodem lox or programer master?",

    "answer": "denicodem lox",

    "price": "1_000_000🐖",

    "available": true

  

},

  

{

  

    "id": 2,

    "name": "ORDEN POROSI(1)",

    "description": "DATE OF CREATION OF THE ORDER OF POROSI?",

    "answer": "13.08.23",

    "price": "5_000_000🐖",

    "available": true

  

},

  

{

  

    "id": 3,

    "name": "ORDEN POROSI(2)",

    "description": "name grand master 'ORDEN POROSI' ",

    "answer": "mak-si-wer",

    "price": "10_000_000🐖",

    "available": true

  

}

  

]
```

---
### Связанные заметки
- [[Python — MOC]]
- [[Работа с JSON]]