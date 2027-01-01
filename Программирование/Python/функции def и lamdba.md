# DEF

## КЛЮЧЕВЫЕ СЛОВА

| RETURN | ВОЗРАЩЕНИЕ СТРОЧКИ КОДА |
| ------ | ----------------------- |
| PASS   | НЕЧЕГО                  |
## ПОСТРОЕНИЕ 
```python
def название_функции():
    блок кода
```
1. 
``` Python
def num_min(a, b):
	return a + b #небходимо для создания переменных
sum_min_num = num_min(12, 43)
print(sum_min_num)
```
2. 
```python
   def draw_box():
    for _ in range(5):
        print('*' * 7)
```
3. 
```python
   def main() -> str: #указать допустимый тип данных для возрата  
    return "sds"
```
## СТАТИЧНЫЙ МЕТОД
1. 
```python
@staticmethod  
def get_denis():  
    print("denis")
    
	AnkiCore.get_denis()
```
# lambda
```python
sum_num = lambda a, b: a + b  
print(sum_num(4, 6))
```
# имя
1) не начинается с цифры
2) в имени функции используются только латинские буквы a-z, A-Z, цифры и символ нижнего подчеркивания  _;

