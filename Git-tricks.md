1. Git cherry pick one newest file in another branch that's changed by multiple commits
```
git checkout feature-branch -- src/example.js
git add src/example.js
git commit -m "Cherry-picked latest file"
```

2. git check if one branch contains all commits in another branch: run below to see if branchB is in the list
```
git branch --contains branchB
```

3. git got back to merge before

```
#find the hash before the merge, looking for the one before "merge yourBranchName"
git reflog
git reset --hard TheHash
```
