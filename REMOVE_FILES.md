# [REMOVE_FILES]

Delete files or folders from a project.

- NAME: the name of the rule (optional)  
- TARGET: target paths inside the project to be deleted.  

## Examples

**Delete a file from the `res` folder and some unused libs:**  

[REMOVE_FILES]  
TARGET:  
res/raw/file.mp3   
lib/armeabi-v7a  
[/REMOVE_FILES]