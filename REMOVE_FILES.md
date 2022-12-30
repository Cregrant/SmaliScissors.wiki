## [REMOVE_FILES]

Delete files or folders from the project.

- NAME: the name of the rule.  
- TARGET: target paths inside the project to be deleted.  

### Examples

**Delete the mp3 file from the res folder and some unused libs:**  

[REMOVE_FILES]  
TARGET:  
res/raw/file.mp3  
lib/armeabi-v7a  
[/REMOVE_FILES]