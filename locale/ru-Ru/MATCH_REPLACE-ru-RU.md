# [MATCH_REPLACE]

Позволяет редактировать текстовые файлы в вашем проекте, например `.smali` и `.xml`.

- NAME: имя правила (необязательно)  
- TARGET: путь к изменяемому текстовому файлу. Поддерживает [Переменные](https://github.com/Cregrant/SmaliScissors/wiki/MATCH_ASSIGN-ru-RU), [Шаблон поиска](https://github.com/Cregrant/SmaliScissors/wiki/Glob_pattern-ru-RU) и [Постоянные замены](https://github.com/Cregrant/SmaliScissors/wiki/Static_replacements-ru-RU)
- MATCH: текст, который будет искаться в файле
- REGEX: `true` если текст в поле `MATCH` это регулярное выражение. Иначе `false`
- REPLACE: найденный в файле результат будет заменён этим текстом. Если пусто, то найденный результат будет удалён. Поддерживаются [Переменные](https://github.com/Cregrant/SmaliScissors/wiki/MATCH_ASSIGN-ru-RU). Поддерживаются выражения формата `${GROUP0}`, `${GROUP1}` и т.д.

## Примеры

**Удалить отладочную информацию из всех `.smali` файлов:**  
```
[MATCH_REPLACE]
TARGET:
smali*/*.smali
MATCH:
\.source .+|    \.line \d+|        \.local .+|    nop|    \.prologue|    \.end local .+|    \.restart local .+
REGEX:
true
REPLACE:
[/MATCH_REPLACE]
```

**Заменить каждые 2 пустые строки на одну в файле `abc.smali`, путь до которого точно не известен:**  
```
[MATCH_REPLACE]
TARGET:
smali*/abc.smali
MATCH:
\R\R
REGEX:
true
REPLACE:

[/MATCH_REPLACE]
```

**Заменить все буквы `f` на `j` внутри папки `res/layout/`:**  
```
[MATCH_REPLACE]
TARGET:
res/layout/*
MATCH:
f
REGEX:
false
REPLACE:
j
[/MATCH_REPLACE]
```

**Удалить все пробелы ` ` внутри всех activity приложения:**  
```
[MATCH_REPLACE]
TARGET:
[ACTIVITIES]
MATCH:
 
REGEX:
false
REPLACE:
[/MATCH_REPLACE]
```