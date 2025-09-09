
```
git config --global core.autocrlf false
git rm --cached -r .
git config core.fileMode false
```

```
git clean -fdx
git reset --hard HEAD
git stash clear
```