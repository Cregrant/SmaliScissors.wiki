# [REMOVE_CODE_ACTION]

A rule for the manual control of `REMOVE_CODE`. This is a new type of patch that does not exist in **ApkEditor**.  

- NAME: the name of the rule (optional)  
- ACTION: `APPLY` or `SKIP` several targets found in the project, which will be specified in the following `REMOVE_CODE` rule  

## Usage

Let's assume that your `REMOVE_CODE` rule has 300 targets, five of which are triggered and removed from the project, after which it doesn't work anymore.  
This rule allows you to step-by-step delete these five targets, find the one after which the project is no longer functional, and skip it. After that, you can create a special `REMOVE_CODE` patch with 299 targets that won't break this project in the future.

**How to find the faulty targets?**

**Step 1**: Run the example with `APPLY 1`, then your `REMOVE_CODE` patch. Only one target found in `REMOVE_CODE` will be removed.  
**Step 2**: Compile and run your project. If the application works fine, go back to **Step 1**.  
**Step 3**: If an error occurs while the application is running, decompile the project again to return it to its original state.  
Execute `APPLY` as many times as previously successfully deleted targets, then run the `REMOVE_CODE` patch.  
Run `SKIP 1` and then the `REMOVE_CODE` patch to skip the target that will break your application. Go back to **Step 1** to continue searching for errors.   

**Delete 1, 2, 3, and 5 targets found in the `REMOVE_CODE` patch. Skip the 4th target:**  

Run `APPLY 3` or `APPLY 1` three times  
Run the `REMOVE_CODE` patch  
Run `SKIP 1`  
Run the `REMOVE_CODE` patch  
Run `APPLY 2` or `APPLY 1` twice  
Run the `REMOVE_CODE` patch  

## Examples
**Remove the next target found in the project:**  

[REMOVE_CODE_ACTION]  
ACTION:  
APPLY 1  
[/REMOVE_CODE_ACTION]  

**Skip deleting the next 4 targets found:**  

[REMOVE_CODE_ACTION]  
ACTION:  
SKIP 4  
[/REMOVE_CODE_ACTION]  

**Cancels stops and clears all scheduled actions. The next run of `REMOVE_CODE` will work through to the end:**  

[REMOVE_CODE_ACTION]  
ACTION:  
APPLY 0  
[/REMOVE_CODE_ACTION]