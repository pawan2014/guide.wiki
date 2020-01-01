# Git Commands

if there are file that are not removed even after the hard reset then execute the below command.A better way is to use git clean: (Warning: using the -x flag as below will cause git to delete ignored files.)


`git clean -d -x -f`

To reset the entire repository to the last committed state:
`git reset --hard`

To reset a specific file to the last-committed state (to discard uncommitted changes in a specific file):
`git checkout thefiletoreset.txt`

To remove directories, run `git clean -f -d or git clean -fd`
To remove ignored files, run `git clean -f -X or git clean -fX`
To remove ignored and non-ignored files, run `git clean -f -x or git clean -fx`

### Save password
git config credential.helper cache