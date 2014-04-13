# Beta Testing

## Knowing the status for issues

You can get the live issues status following this link : https://huboard.com/RasPlex/RasPlex/#/

## What do the 4 columns mean ?
here is waht columns mean :

+ Column 1 : BackLog - This colums contains all the registeres issues that have not been processed yet.
+ Column 2 : Ready -  Means that issue has enough information to be processed
+ Column 3 : Working - Means that a devere ahs started to work on the issue
+ Column 4 : Done - Means that devs have come up with a fix that has been pushed, the fix should be tested?

## How issues workflow should be ?

### Issue has been created (BackLog)
One an issue gets in the first column, we need to gather as much information and details. 
This will help us reproducing this issue so that it can be fixed.

Beta testers can and have to help in that matter. Feel free to ask details to the OP.
+ Logs if they would be helpfull
+ Version of Rasplex
+ Version for PMS
+ Any type of info that you think could be useful
+ Wether this happens or not in PHT (upstream issue ?)

It's also nice to try to reproduce this issue if possible. 
if you can reproduce this issue, drop a note : Go in the issue on HuBoard (click on it) and tick "Ready for Next Stage".
This way devs can look into it as there should be enough information or even a reproducible scenario to check it.

### Issue has been clarified / reproduced (Ready)

The "Ready for Next Stage" flag has been set, devs will check it and move it to the "Ready" column if they feel that there is enough information.
Once in there, issues will be picked and moved to the "Working" column so that a fix is investigated.

### Issue is being worked on (Working)

Devs will try to fix that issue and eventually add requests to the issue. They will also enter the milestone where this issue will be fixed.

### A fix has been found, yeah ! (Done)

Devs will commit & push the fix to GitHub. They will reference the fix in the issue.
The issue will be then moved to the last column "Done".
This means that beta testers need to double check that the issue is fixed.

+ if the issue fix was validated, the beta tester should tick again "Ready For Next Stage" and confirm that it's been checked in the issue comments.
+ if the issue is not fixed, the beta tester should tick "Mark As blocked" and input some comment in the GH issue.


### General Comments
+ Never move issues around, otherwise this will get messy :)
+ Make sure that the most information has been retrieved.
+ Check that solved issues have been really solved, this allows to close them at some point and keep going.
 

