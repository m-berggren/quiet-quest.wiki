# Team Agreements

### Branches

**Branches** are created remotely via their corresponding issue when the assignee is ready to start working on them. Branch off from and merge to the main branch.

### Commit message

**Commit messages** should start with the id of the issue corresponding with the branch, followed by a verb. The first letter should be uppercase. Strive for atomic commits. Example: _#381 Update start page_

### Issues

**Issues** are connected to requirements, this connection can be found in the list of requirements in the corresponding sprint page. Once closed, an issue should not be reopened, unless it was in fact not finished. If a new issue extends upon what was done in a previous one, this should be stated in the description of the new issue.

### Deadline change policy

If issue deadlines are not met, team members discuss whether to scope out the issue or move the deadline to a later date.

### Merge review policy

The team member initiating a merge request (assignee) cannot approve it. If there are merge conflicts, the assignee resolves them before the merge can be approved. The reviewer thoroughly examines the changes and writes code review. Communication between assignee and reviewer is strongly encouraged. Once the branch is ready to be merged, the reviewer approves and merges the branch.

### Commenting Structure

**Header Categories**

`// ==============================* <SOME HEADER> *========================================`

**JavaDoc Comments**

```
/**
Some explanation.
*
@param some text.
@return some text.
*/
public void someMethod() {}
```

**Inline Comments**

`// <Some comment>`

# Lines of Communication

**Discord:** Primary line of communication outside of in-person meetings and for hybrid meetings

**GitLab:** Version control and documentation

**xTiles:** Project Management