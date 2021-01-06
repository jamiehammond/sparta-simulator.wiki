# Progress track to be followed
### Follow those who apply for you in the next order:

1. Create issue for every bug/method request/invalid code/test error/etc. (assign it to the project board)
2. Pick up the unassigned issue you want to work on and assign it to yourself!
3. Create new branch using issue title (eg. Issue title: Assigner Bug Fix -> branch name: assigner-bug-fix)
4. Pull in the new branch from **dev** branch.
5. Move the issue to the most recent status whenever there is progress!
>Whenever you create a public method in the class, update the issue and put the method fingerprint (e.g static(if it's static) ReturnedObjectType methodName(); -> static int getMonth();)
6. When the issue is solved, close the issue. (automation will move it to "DONE").
7. Commit the changes with a descriptive comment as: "Issue #44 has been solved." (#44 being the issue id)"
8. Push the changes to current issue's branch.
9. Create a pull request to **dev** branch. (should look like: base: dev - compare to: assigner-bug-fix)
10. Put a relevant pull request title, and optionally write a descriptive comment.
11. DO NOT AUTOMATICALLY MERGE YOURSELF! The scrum master is going to review the code and merge it to **dev** branch.
##  Scrum master only - delete issue's branch after merging to **dev**
***
**ISSUES**
1. TITLE - relevant and short!
(optional) - The title should also include the name of the class you request the enhancement for.
2. BODY - We are trying to follow the user story format, but when that is not possible due to the nature of request, try to make it as clear as possible.

## ISSUE EXAMPLE
TITLE - Centre Factory <p>
BODY - We need a centre factory which will create objects that inherit from Centre.java. 
> METHODS NEEDED: _(always talking about the public method, specify if it has to be static)_
>
> static Centre getCentre(TypeCentre);
>
>TypeCentre.java is an enum class containing the possible types of centres.
>
>Centre is a abstract base class.
