## Basic
#### Configuration
global
```bash
git config --list
git config --global user.name "Name"
git config --global user.email "sample@gmail.com"
```
```bash
git config --get remote.origin.url
```
git ignore global
```bash
git config --global core.excludesfile ~/.gitignore_global
```
local repository only
```bash
git config user.name "name"
git config user.email "email@example.com"
```

## Advance

#### Working with diff command
`git diff --param SHA1 SHA2`

show only diff file from two commits with file name only
`git diff --name-only SHA1 SHA2`

### count source with diff or log
```bash
git diff --shortstat //show diff stat code not commit yet
git diff --shortstat SHA1 SHA2
git diff --shortstat 7b96fcf f25cdf2
git log --shortstat --oneline //stat show when log
```