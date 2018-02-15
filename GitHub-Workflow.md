## GitHub basic rules
### Branches naming ###
Direct pushing to master or release branches are locked. Push to your own, task's related branch, when finish works on the task, create pull request with review request (as a base for pull request set current release branch).
List of branches:
* `master` - do not use it anymore
* `POC` - current release branch
* `dev-*` - development branches used for current works

Development branches naming: `dev-<gitgub_user_name>-<brief_description>`

(ClickUp taks ID format is: `#<identificator>`)

### Commit messages ###
Commit message shall contains:

1st line: `[<clickup-task-id>] <clickup-task-title>`

next lines: Your description of works done

### Example ###
Branch:

    dev-skrzychuz-code_refactoring

Commit message:

    [#yz9b] Code refactoring - applied to Google Java Style


