# [ADD_FILES]

Добавляет файлы в ваш проект.

- NAME: имя правила (необязательно)  
- SOURCE: имя файла внутри патча, который должен быть скопирован в проект   
- EXTRACT: true, если SOURCE - это .zip-архив, который нужно извлечь, false - просто скопировать  
- TARGET: путь назначения внутри проекта  

## Примеры

**Извлечь _some.zip_ архив внутрь папки res:**  

[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
true  
SOURCE:  
some.zip  
[/ADD_FILES]  


**Скопировать _some.mp3_ файл внутрь папки res:**  

[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
false  
SOURCE:  
some.mp3  
[/ADD_FILES]