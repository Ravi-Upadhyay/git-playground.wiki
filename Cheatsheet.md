# GIT Cheatsheet (personal)

## Index
- Ignore directories from commit 

### Ignore directories from commit

For example, A very common task, ignoring all changes in node_modules
`touch .gitignore && echo "node_modules/" >> .gitignore && git rm -r --cached node_modules` 

touch will generate the .gitignore file if it doesn't already exist.

echo and >> will append node_modules/ at the end of .gitignore, causing the node_modules folder and all subfolders to be ignored.

git rm -r --cached removes the node_modules folder from git control if it was added before. Otherwise, this will show a warning pathspec 'node_modules' did not match any files, which has no side effects and you can safely ignore. The flags cause the removal to be recursive and include the cache.