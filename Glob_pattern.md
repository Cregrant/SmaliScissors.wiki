# Glob (search) pattern

If you don't know the exact path to the file, you can use a search pattern. Supported characters:
* `*` - zero or any number of any characters (including the `/` path symbol)
* `?` - any single character (including the `/` path sign)

## Examples

`smali*/*.smali` or `smali*.smali`  
✔️smali/abc.smali  
✔️smali/a/b/c/d/e/f.smali  
✔️smali_classes2/abc.smali  
❌smali/abc.zip  
❌lib/x86/lib.so

`smali*/com/example/SomeClass*.smali`  
✔️smali/com/example/SomeClass.smali  
✔️smali/com/example/SomeClass/ab/WrongClass.smali  
✔️smali_classes2/com/example/SomeClass.smali  
✔️smali_classes2/com/example/SomeClass$InnerClass.smali  
❌smali/abc.smali 

`smali/???.smali`  
✔️smali/abc.smali  
✔️smali/a/b.smali  
❌smali_classes2/abc.smali  
❌smali/ab.smali  
❌smali/abc.jpeg 
