## Project Structure: feature branch strategy
The project uses the feature branch strategy for our version control.
* main - Contains the release versions of the game.
* develop - Updated at the end of each sprint with the latest stable version of the game.
* feature/ - Every feature has their own branch, when creating a feature branch ALWAYS make sure develop is used as its base.
* art/ - Similar to feature branches, all art get their own branches. 
* bug/ - Bug branches are very short lived branhes (preferably less than a day) that contain very quick and small fixes. the develop branch is always used as the base for these branches.

### Feature branches
All branches are written in lower case and do not contain special characters. Spaces are replaced by simple dashes. See below for example:
<br>
```feature/name-of-new-feature```
<br><br>
Each User Story only has one accompanying feature branch. Any exceptions to this rule must be discussed with the product owner.
<br><br>
Workflow rules:
* Feature branches are deleted after they are merged and are marked as completed at the end of a sprint.
* DO NOT merge feature branches into other feature branches. This can and will cause major merge issues.

### Pull Requests
Every branch should have an accompanying pull request, the sooner after creation of the branch this pull request is made, the better. This allows others to review the progress on a feature as well as actively review the current state of said feature branches.
<br><br>
Merging to the develop or main branches is only possible with the approval of the product owner or one of the Git Masters. This is because the develop and main branches are protected.
<br><br>
Pull Request Review Points:
* Code Convention
* Code Structure
* Definition of Done

### Commits
Commit regularly as this creates active backups of your work and allows version control to do its job even better. However, be careful when working on the same branch with multiple people as you want to prevent having to constantly merge your work with that of your partner.
<br><br>
Commit messages should always answer the question "what did I just make?" or "what does this code add?"
###### Commit Message example
    "Created base for jump mechanic"
    "Added double jump"
    "Implemented code feedback"