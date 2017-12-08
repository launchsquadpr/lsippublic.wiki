### Table of Contents:
- [Command Line Tools](#command-line-tools)
- [Node.js](#nodejs)
- [Visual Studio Code](#visual-studio-code)

---

# Command Line Tools
You'll need to install this part of the Xcode application to be able to run and install things from the command line. I haven't done this in like 2 years so not 100% if it still works, but I'm *pretty* sure this is the process, am pulling from [here](http://railsapps.github.io/xcode-command-line-tools.html).

1. `Command+Spacebar` and search for "Terminal" and open it up
2. Type `xcode-select --install` and press Enter
3. Click "Install" to download and install Xcode Command Line tools
4. After it has installed, you can verify it has been installed successfully

```bash
$ xcode-select -p
/Libary/Developer/CommandLineTools
```

# Node.js
1. Go to [https://nodejs.org/en/download/](https://nodejs.org/en/download/) and click on "Macintosh Installer" and it should start downloading
2. Double click the downloaded file to run the package installer and follow any instructions in the setup wizard
3. Confirm it has been installed successfully by going to the terminal and checking the version

```bash
$ node -v
v8.9.3 (or at least this was the version on 12/8/17)
```

# Visual Studio Code

- VSCode
  - Sync
- ESLint
- Github
- SourceTree
- Node
- Nodemon