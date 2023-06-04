# [REMOVE_CODE]

Delete files or folders from the `smali` directories. This is a new type of rule that does **not** exist in ApkEditor.  

- NAME: the name of the rule (optional)  
- TARGET: target path inside the smali folders to be deleted.  

Common deletion is not sufficient for code files. If you are deleting the entire `smali/com/blah/` folder, you should carefully remove all `Lcom/blah/` references from all `.smali` files. This rule tries to remove all of these references automatically. `REMOVE_CODE` is the reason why **SmaliScissors** was created.

## Examples

`com/test/a.smali` - is an `a.smali` file inside `com/test/` folder  
`com/test` - is a `test.smali` file inside `com/` folder  
`com/test/` - is a `test/` folder inside `com/` folder  
_This format can be changed in the future._

**Remove some analytics from a project:**  

[REMOVE_CODE]  
TARGET:  
com/android/installreferrer/  
com/adjust/  
com/blahblah/a.smali  
[/REMOVE_CODE]