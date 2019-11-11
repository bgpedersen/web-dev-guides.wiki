# BASH script for checking if 'debugger;' line forgot in code, before commit
Make file 'check_debugger.sh' (bash script) file

```bash
#!/bin/sh

if git diff-index -p -M --cached HEAD | grep 'debugger' > /dev/null; then
  echo 'debug lines found in commit.  Aborting' >&2
  exit 1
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

* [Clean Branches bash script](https://github.com/bgpedersen/web-dev-guides/wiki/Clean-Branches-(Git))

# Setup VS Code as GIT editor
* [Setup VS Code as GIT editor](https://stackoverflow.com/questions/30024353/how-to-use-visual-studio-code-as-default-editor-for-git)

# Windows: Setup SSH with Github
* [Windows: Setup SSH with Github](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)

# GitHub Markdown Cheatsheet
* [GitHub Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
