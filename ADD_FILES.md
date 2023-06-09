# [ADD_FILES]

Add files to a project folder. Any existing files will be overwritten.

- NAME: the name of the rule (optional)  
- SOURCE: the path to a file that will be copied to the project.  
- EXTRACT: `true` if `SOURCE` is a `.zip` archive that should be extracted, `false` - simply copy into the project
- TARGET: target path inside the project.

## Examples

**Extract the `some.zip` archive inside the `res` folder:**  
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

**Copy the `some.mp3` file inside the `res` folder:**  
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