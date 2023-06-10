# [MERGE]

❌**The rule is not supported!**  

This rule merges the specified resources with your project. All identical IDs will be automatically renamed to avoid conflicts.  

- NAME: the name of the rule (optional)  
- SOURCE: the path to `.zip` archive with resources to merge. The archive must contain `res/values/public. xml`.

## Examples

 **Add `.xml` and `.smali` files from `extra.zip`:**
```
[MERGE]
SOURCE:
extra.zip
[/MERGE]
```