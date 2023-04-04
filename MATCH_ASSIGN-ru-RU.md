# [MATCH_ASSIGN]

Сохраняет найденный текст как переменную для других правил.

- NAME: имя правила (необязательно)  
- TARGET: путь к изменяемому текстовому файлу. Знак `?` означает любой символ, знак `*` означает несколько любых символов
- MATCH: текст, который будет искаться в файле
- REGEX: `true` если текст в поле `MATCH` это регулярное выражение. Иначе `false`
- ASSIGN: задает имя и значение переменной, например `p1 = ${GROUP1}`. Если их несколько, то каждая должна начинаться с новой строки.

## Примеры

**Загрузить текст из `smali/p.smali` и удалить его из всех `.smali` файлов:**  

```
[MATCH_ASSIGN]
TARGET:
smali/p.smali
MATCH:
The text is (.+)
REGEX:
true
ASSIGN:
text=${GROUP1}
[/MATCH_ASSIGN]  

[MATCH_REPLACE]
TARGET:
smali*/*.smali
MATCH:
${text}
REGEX:
true
REPLACE:
[/MATCH_REPLACE]
```