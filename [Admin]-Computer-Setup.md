*[Home](https://github.com/launchsquadpr/lsippublic/wiki/) > [Admin](https://github.com/launchsquadpr/lsippublic/wiki/Admin) > [Computer Setup](https://github.com/launchsquadpr/lsippublic/wiki/%5BAdmin%5D-Computer-Setup)*

### Table of Contents:
- [Command Line Tools](#command-line-tools)
- [Node.js](#nodejs)
- [Git](#git)
- [Visual Studio Code](#visual-studio-code)
- [ESLint](#eslint)
- [Nodemon](#nodemon)
- [Bower](#bower)
- [SourceTree](#sourcetree)
- [Bookmarks](#bookmarks)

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

# Git
Git is a version control system and is what stuff like Github is built on

1. Install from [https://git-scm.com/download/mac](https://git-scm.com/download/mac)
2. After download, run the installer and follow any instructions there to get setup

# Visual Studio Code
1. Install from [https://code.visualstudio.com/Download](https://code.visualstudio.com/Download)
2. Once it's downloaded and setup open the application
3. Click on the **Extensions** icon in the left sidebar and search for and install `Shan.code-settings-sync`
4. Once it's installed press `Command+Shift+P` and in the bar that shows up top type `>Sync`
5. It will ask you for a Gist ID, use `f1fca5f8436319b010cbb07ee2c80a41`
6. This should download all the extensions + settings I use. You may need to restart VSCode for everything to take effect

# ESLint
"Linting" is the process of running a program that will analyse code for potential errors. [ESLint](https://eslint.org/) has become one of the go-to linters, it will help you catch errors in your code as you type and auto-fix some smaller stuff.

1. Open Terminal
2. Type `sudo npm install -g eslint` and press Enter
3. Type in your password in terminal when it prompts
4. Once EsLint is installed, we're next going to install AirBnb's default ESLint settings
5. Still in terminal paste the following and press Enter

```bash
(
  export PKG=eslint-config-airbnb;
  npm info "$PKG@latest" peerDependencies --json | command sed 's/[\{\},]//g ; s/: /@/g' | xargs npm install --save-dev "$PKG@latest"
)
```
# Nodemon
This is an application that helps with local development. It automatically restarts your local server anytime you make changes to your backend code.

1. Open Terminal
2. Type `sudo npm install -g nodemon` and press Enter
3. Enter your password when it asks

# Bower

1. Open Terminal and type `npm install -g bower` and press Enter
2. It might ask for your password, I'm not sure

# SourceTree
This is the application we'll use for our version control keeping everything in sync with Github.

1. Follow the instructions for installation on Atlassian's site: [Install SourceTree](https://confluence.atlassian.com/get-started-with-sourcetree/install-sourcetree-847359094.html)
2. You'll need to create an Atlassian account during this process but it's free
3. We'll do the connecting to Github bit when you're here in SF

# Bookmarks
These are all the sites I have bookmarked for development. They might not all be available to you yet until we get you signed in and stuff.

- [Local Server](http://localhost:3000/#/)
- [Firebase](https://console.firebase.google.com/u/0/project/impact-3dbf6/overview)
- [Heroku App Pipeline](https://dashboard.heroku.com/pipelines/01aa2073-1c6c-47d2-9993-0ca921712391)
- [Angular Material](https://material.angularjs.org/latest/)
- [Papertrail Logging for Production Site](https://papertrailapp.com/systems/launchsquadimpact/events)
- [Angular Documentation (we use Angular 1.5.8)](https://code.angularjs.org/1.5.8/docs/guide)
- [Lodash Documentation](https://lodash.com/docs/4.17.4)
- [ESLint Documentation](https://eslint.org/)