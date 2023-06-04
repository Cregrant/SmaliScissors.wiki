# [ADD_FILES]

Добавляет файлы в ваш проект. Любые существующие файлы будут перезаписаны.

- NAME: имя правила (необязательно)  
- SOURCE: путь к файлу, который должен быть добавлен в проект   
- EXTRACT: `true`, если файл `SOURCE` - это `.zip` архив, который нужно распаковать, `false` - просто скопировать в проект
- TARGET: путь назначения внутри проекта  

## Примеры

**Извлечь архив `some.zip` внутрь папки `res`:**  
```
[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
true  
SOURCE:  
some.zip  
[/ADD_FILES]  
```

**Скопировать `some.mp3` внутрь папки `res`:**  
```
[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
false  
SOURCE:  
some.mp3  
[/ADD_FILES]
```