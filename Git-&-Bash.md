# Bash script for checking if 'debugger;' line forgot in code, before commit
Make file 'check_debugger.sh' (bash script) file

```bash
#!/bin/sh

if grep -HiRE "debugger" ./app; then
  echo 'debug lines found in commit.  Aborting' >&2
  exit 1
else echo 'No debugger found in code - continue'
fi
```
and use for example Husky to run before any commit in package.json
```json
"husky": {
    "hooks": {
      "pre-commit": "sh check_debugger.sh",
      "pre-push": "npm run test && npm run \"pretty?\""
    }
  }
```

# Bash script for using together with Git to clean already merged branches

Use CLI/terminal and go into user dir using
`cd`
go into bin
`cd bin`
create file
`touch clean_branches`
open file
`cat > clean_branches`
insert

```bash
#!/bin/bash
REMOVE_BRANCHES=$(git fetch --prune && git branch -vv | grep ": gone]" | awk '{print $1}')
COUNT=$(echo $REMOVE_BRANCHES | wc -w)
if [[ $COUNT -gt 0 ]]; then
    echo "Will be removing branches: " "${REMOVE_BRANCHES}"
    read -rsn1 -p"Press any key to continue with removal of ${COUNT} branches.";
    echo ""
    echo $REMOVE_BRANCHES | xargs git branch -D
else
    echo "no branches to remove"
fi
```
save pressing `ctrl + D`

# Setup VS Code as GIT editor
* [Setup VS Code as GIT editor](https://stackoverflow.com/questions/30024353/how-to-use-visual-studio-code-as-default-editor-for-git)

# Windows: Setup SSH with Github
* [Windows: Setup SSH with Github](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)

# GitHub Markdown Cheatsheet
* [GitHub Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
