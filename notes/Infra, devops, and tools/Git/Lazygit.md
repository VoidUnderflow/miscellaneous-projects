### Commit
Files panel -> `Space` to stage/unstage.
`c` -> commit message -> `Enter`
Can select + `Enter` a specific file, then select exactly what diffs you want to commit

### Push
Commits panel -> `P`

### Branching
`n` = create new branch

### Merging

`f` = fetch from remote
Go to branch panel
Highlight master
`M` = merge master into your current branch
`e` = on a merge conflict to open it in your editor

### Switch branch

Branch panel -> select branch -> `Space`

### Seeing file history / commits by a person
Go to commit window -> Ctrl+S -> Search pattern -> Voila!

### Searching for patterns in different views
`/` , that's it, similar to vim

### Bisect
Press `b` in the commit window + you must already know a bad commit and a good commit. Search for them and mark them as such.

### Re-order commits
In the commit window:
- `Ctrl+K` = move commit up;
- `Ctrl+L` = move commit down;

### Editing an old commit
https://github.com/jesseduffield/lazygit/wiki/Interactive-Rebasing