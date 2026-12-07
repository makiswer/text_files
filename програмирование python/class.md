## синтаксис и пример кода
```
class fedoro:
	# self — это сам создаваемый объект
	
    def __init__(self, mame: str):

        self.mame = mame 
        
    def get_mame(self):

        return self.mame
          
arduino = input()

app = fedoro(arduino)

print(app.get_mame)
```