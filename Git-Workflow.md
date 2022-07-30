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