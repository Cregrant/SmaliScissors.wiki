# [REMOVE_CODE]

Удаляет файлы или каталоги из smali папок. Это новый тип патча, которого не существует в ApkEditor.  
Очевидно, что вы не можете просто взять и удалить что-то внутри каталогов smali, используя для этого другое правило REMOVE_FILES, поскольку это приведет к ошибкам в вашем приложении. REMOVE_CODE - это основная функция, ради которой был создан SmaliScissors.

- NAME: имя правила (необязательно)  
- TARGET: путь для удаления внутри smali папок

## Примеры

com/adjust/a.smali - это путь к a.smali внутри папки com/adjust/  
com/adjust - это путь к adjust.smali внутри папки com/  
com/adjust/ - это папка adjust/ внутри другой папки com/  
_В будущем этот формат может быть изменен._

**Удалить немного аналитики из проекта:**  

[REMOVE_CODE]  
TARGET:  
com/android/installreferrer/  
com/adjust/  
com/blahblah/a.smali  
[/REMOVE_CODE]