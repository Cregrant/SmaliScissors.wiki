# [MATCH_GOTO]

Пробует найти заданный текст в файлах и, в случае успеха, переходит к правилу с указанным именем. 

- NAME: имя правила (необязательно)  
- TARGET: путь к файлам для поиска в них. Поддерживает [Переменные](https://github.com/Cregrant/SmaliScissors/wiki/MATCH_ASSIGN-ru-RU), [Шаблон поиска](https://github.com/Cregrant/SmaliScissors/wiki/Glob_pattern-ru-RU) и [Постоянные замены](https://github.com/Cregrant/SmaliScissors/wiki/Static_replacements-ru-RU)
- MATCH: текст, который будет искаться в файле
- REGEX: `true` если текст в поле `MATCH` это регулярное выражение. Иначе `false`
- GOTO: имя правила, с которого продолжится исполнение патча

## Примеры

**Заменить все буквы `f` на `j` внутри папки `res/layout/` только если имя пакета `com.blahblah`:**  

```
[MATCH_GOTO]
TARGET:
AndroidManifest.xml
MATCH:
<manifest.+package=\"com\.blahblah\"
REGEX:
true
GOTO:
run
[/MATCH_GOTO]

[GOTO]
GOTO:
end
[/GOTO]

[MATCH_REPLACE]
NAME:
run
TARGET:
res/layout/*
MATCH:
f
REGEX:
false
REPLACE:
j
[/MATCH_REPLACE]

[DUMMY]
NAME:
end
[/DUMMY]
```