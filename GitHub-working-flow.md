**Initiate new branch**

```
## Take yy1533 as example, change to your own branch name as you like
git checkout -b yy1533
# dev
git add . 
git commit -m 'abcdefg'
git push origin yy1533
```

**Working on your branch**

```
## fetch new updates from group members
git checkout master
git pull
## merge new updates into your dev branch
git checkout yy1533
git merge master
## fix possible conflicts and dev
# dev
git add . 
git commit -m 'ABCEDFG'
## Always push to your own branch
git push origin yy1533
```

**Discuss with group members and merge PR**

Back to GitHub, merge the Pull-Request to master branch.