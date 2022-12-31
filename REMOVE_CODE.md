# [REMOVE_CODE]

Delete files or folders from the smali directories. This is a new type of patch that does not exist in ApkEditor.  
Obviously, you can't just delete something inside smali directories using the other REMOVE_FILES rule, or this action will make your app crash. REMOVE_CODE is the core feature for which SmaliScissors was created.  

- NAME: the name of the rule (optional)  
- TARGET: target path inside the smali folders to be deleted.  

## Examples

com/adjust/a.smali - is a a.smali file inside com/adjust/ folder  
com/adjust - is a adjust.smali file inside com/ folder  
com/adjust/ - is a adjust/ folder inside com/ folder  
_This format can be changed in the future._

**Remove some analytics from a project:**  

[REMOVE_CODE]  
TARGET:  
com/android/installreferrer/  
com/adjust/  
com/blahblah/a.smali  
[/REMOVE_CODE]