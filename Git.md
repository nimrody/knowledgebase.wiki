* Using git diff for non-repositories `git diff --no-index dira dirb`

* Git diff show only modified files - not new files `git diff --diff-filter=M`



* Setup remote branch

    $ git remote add nimrody nimrody.com:prj/tensera/mysql-monitor
    $ git push --set-upstream nimrody master

* [worktree](https://git-scm.com/docs/git-worktree)

* Add worktree to track remote branch

    git worktree add -b rep ../rep origin/rep

* Search all history for a regular expression

   git rev-list --all <dir> | xargs git grep expression
   git grep <regexp> $(git rev-list --all)

  Use `-e <expr> --or -e <expr2>` to search for two regular expressions

### Ignoring committed files

    git update-index --assume-unchanged <filename>

  And to show the ignored files:

    git ls-files -v | grep '^[[:lower:]]'

### Rebase

* git-svn rebase `git checkout --our` gets the svn version, `git checkout --theirs` gets our local changes
