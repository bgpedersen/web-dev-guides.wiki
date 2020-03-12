## Contents
* [Mirror GitHub repository](mirror-github-repository)

**Web guides**
* [Windows: Setup SSH with Github](https://docs.joyent.com/public-cloud/getting-started/ssh-keys/generating-an-ssh-key-manually/manually-generating-your-ssh-key-in-windows)
* [GitHub Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Basic formatting syntax markdown](https://help.github.com/en/github/writing-on-github/basic-writing-and-formatting-syntax)

### Mirror GitHub repository
**References**
* [Mirror GitHub Repo](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/duplicating-a-repository#mirroring-a-repository-in-another-location)

1. Open Git Bash Terminal
2. Create a bare mirrored clone of the original repository you want to mirror
```
$ git clone --mirror https://github.com/exampleuser/repository-to-mirror.git
```
3. Create new empty repository on GitHub, and set the push location to your mirror location
```
$ cd repository-to-mirror.git
$ git remote set-url --push origin https://github.com/exampleuser/mirrored
```
4. When you need to update the mirror, run following commands
```
$ git fetch -p origin
$ git push --mirror
```