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
