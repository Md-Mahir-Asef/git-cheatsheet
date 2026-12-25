# Git Cheatsheet
This is a cheat sheet for git commands and git workflows.

## Common Git Commands
### Branches
1. Create a new branch and checkout to that:
```bash
git checkout -b branch-name
```
2. Checkout to an existing branch:
```bash
git checkout branch-name
```
3. Delete a branch:
```bash
git branch -D branch-name
```
4. List only local branches:
```bash
git branch
```
5. List only remote branches:
```bash
git branch -r
```
6. List all branches (local + Remote):
```bash
git branch -a
```
7. Show branches with last commit info (more detailed):
```bash
git branch -vv
```

### Status
Command:
```bash
git status
```
Example Response:
```bash
On branch feature/responsive-util-menu
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   client/src/components/UtilMenu.tsx

no changes added to commit (use "git add" and/or "git commit -a")
```

### Restore
Restore to the last commit or remove uncommited changes:
```bash
git reset --hard HEAD
```

## Git Workflows
### Git Branch Workflow
1. Check out from the current branch and create a new branch. 
```bash
git checkout -b type/name
```
2. After finishing the work 
```bash
git add .
git commit -m "type: short description about the work you have done."
```
3. Push the branch to the remote so it is backed up.
```bash
git push -u origin type/name
```
4. Then open a PR (Pull Request) if you are done.
5. Merge to main according to team rules and permissions.

#### If you want to merge
```bash
git checkout main
git pull origin main
git merge feat/image-upload-ui
git push origin main
```

#### If you need to back out before the merge.
You can easily come back because your main is untouched.
```bash
git checkout main
```
You can again go to the main branch.
```bash
git checkout main
```
You can also delete the previous branch.
```bash
git branch -D type/name
```

## Merge Conflicts
A merge conflict happens when 2 branches change the code in a single line. The best practice is to resolve merge conflicts in VS Code.
##### Current Change --> Code on my computer 
##### Incoming Change --> Code that I upstreamed or pulled from the git repo.
If you want to merge from both, then just remove the following symbols and then git add, commit and push accordingly.
```bash
<<<<<<<< HEAD (Current Change)
<Codes>
=============================
<Codes>
>>>>>>>> 42j4h32 Changes (Incoming change)
```
But you have to push forcefully.
```bash
git add .
git commit -m "Comment"
git push -f -u origin <branchname>
```
