# [DUMMY]

This rule does not take any action. It is meant to be a label to jump to using `MATCH_GOTO` or `GOTO`.

- NAME: the name of the rule

## Examples

**Infinite loop:**  

```
[DUMMY]
NAME:
hello
[/DUMMY]

[GOTO]
GOTO:
hello
[/GOTO]
```