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
## что такое
обьединяет функции и данные кладя в своеобразную коробку 