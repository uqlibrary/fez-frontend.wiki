Git cherry pick one newest file in another branch that's changed by multiple commits
```
git checkout feature-branch -- src/example.js
git add src/example.js
git commit -m "Cherry-picked latest file"
```

git check if one branch contains all commits in another branch: run below to see if branchB is in the list
```
git branch --contains branchB
```