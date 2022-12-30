## [ADD_FILES]

Add files to the project folder.

- NAME: the name of the rule.  
- SOURCE: the name of the file inside the archive to be copied to the project.  
- EXTRACT: true if SOURCE is a .zip archive that should be extracted
- TARGET: target path inside the project.

### Examples

**Extract _some.zip_ archive inside the res folder:**  

[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
true  
SOURCE:  
some.zip  
[/ADD_FILES]  


**Copy _some.mp3_ file inside the res folder:**  

[ADD_FILES]  
TARGET:  
res  
EXTRACT:  
false  
SOURCE:  
some.mp3  
[/ADD_FILES]