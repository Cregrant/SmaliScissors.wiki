# [GOTO]

Всегда переходит к правилу с указанным именем. 

- GOTO: имя правила, с которого продолжится исполнение патча

## Примеры

**Правило [MATCH_REPLACE] никогда не будет выполнено:**  

```
[GOTO]
GOTO:
end
[/GOTO]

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

[DUMMY]
NAME:
end
[/DUMMY]
```