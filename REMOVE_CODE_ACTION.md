# [REMOVE_CODE_ACTION]

Additional rule for REMOVE_CODE. It might be applied before it. This is a new type of patch that does not exist in ApkEditor.  
Suppose that your REMOVE_CODE rule contains 300 signatures, four of which are triggered on your project and break it.  
This rule will allow you to stepwise apply the five rules, identify the problem number after compilation, and skip it.  

- NAME: the name of the rule (optional)  
- ACTION: APPLY or SKIP some number of lines found in the project defined in the next REMOVE_CODE rule 

## Examples

[REMOVE_CODE_ACTION]  
ACTION:  
APPLY 1  
[/REMOVE_CODE_ACTION]  

[REMOVE_CODE_ACTION]  
ACTION:  
SKIP 4  
[/REMOVE_CODE_ACTION]  


**Clear pending actions:**  

[REMOVE_CODE_ACTION]  
ACTION:  
APPLY 0  
[/REMOVE_CODE_ACTION]  

**Find problem lines**  

Step 1: Run APPLY 1, then your REMOVE_CODE patch. Only one line found by REMOVE_CODE will be removed.  
Step 2: Compile and run your project. If the app is working normally, then go to step one.  
Step 3: In case of a runtime error, disassemble your project again to restore it to a functional state.  
Run APPLY as many times as the number of previously successfully removed lines, run your REMOVE_CODE patch.  
Run SKIP 1 to skip a line that will break your app. Run the REMOVE_CODE patch again. Go to step 1 to continue to search for errors.  

**Apply 1, 2, 3, 5 lines found in a REMOVE_CODE rule**  

Run APPLY 3 or APPLY 1 three times  
Run the REMOVE_CODE rule  
Run SKIP 1  
Run the REMOVE_CODE rule  
Run APPLY 2 or APPLY 1 twice  
