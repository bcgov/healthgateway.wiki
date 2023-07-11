# Mac Workstation Setup

## Requirements

* MacOS Catalina
* i7 or higher processor and 16GB of RAM.
* On an Apple Silicon Mac you will need to install Rosetta 2.

## Software Install

* Xcode, Homebrew, and Bash
* Chrome
* .Net and EF tooling
* Node
* Docker
* VS Code
* PGAdmin
* Optional software

During the installation process you will be asked for your password multiple times.

### Xcode, Homebrew, and Bash

Open your default terminal window and perform the following:

```console
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

You will have to accept the install of XCode to continue - this will take sometime to complete.  Follow the instructions to add Brew to your path.

Once complete, execute the following commands in the same terminal window:

```console
brew install bash
```

On an Intel Mac, run the following

```console
echo '/usr/local/bin/bash' | sudo tee -a /etc/shells;
chsh -s /usr/local/bin/bash
```

On an Apple Silicon Mac, run the following

```console
echo '/opt/homebrew/bin/bash' | sudo tee -a /etc/shells;
chsh -s /opt/homebrew/bin/bash
```

### Chrome

```bash
brew install --cask google-chrome
```

### .Net and EF Tooling

```bash
brew install --cask dotnet-sdk
dotnet tool install --global dotnet-ef
```

### Node

```bash
brew install nvm
```

Add the following to your shell profile e.g. ~/.profile or ~/.zshrc:
```bash
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"  # This loads nvm
[ -s "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm" ] && \. "/opt/homebrew/opt/nvm/etc/bash_completion.d/nvm"  # This loads nvm bash_completion
```

Install node
```bash
nvm install --lts
```

### Docker

```bash
brew install --cask docker
```

Start Docker from the launchpad and click Open on the prompt which states

* Docker is an app downloaded from the Internet...

Docker will then prompt you with

* Docker Desktop needs privileged access...

Click ok and enter your password and then click "Install Helper" to complete the installation.  

A docker tutorial "Get Started With Docker" will open automatically and you can skip or or not.

### VS Code

```bash
brew install --cask visual-studio-code
```

### PGAdmin

```bash
brew install --cask pgadmin4
```

### Optional Software

#### MS Cascadia Fonts (optional)

```bash
brew tap homebrew/cask-fonts
brew install --cask font-cascadia-code
brew install --cask font-cascadia-code-pl
```

Configure VS Code to use the Cascadia Code font and ligatures by

* Launching code
* Going to: Code/Preferences/Settings
* Clicking on: Text Editor/Font
* Edit Font Family and Prepend: 'Cascadia Code' to the existing list of fonts
* Enable Ligatures by editing settings.json and setting "editor.fontLagatures": true

You should have a settings.json similar to

```console
{
    "editor.fontFamily": "'Cascadia Code', Menlo, Monaco, 'Courier New', monospace",
    "editor.fontLigatures": true,
    "terminal.integrated.cursorStyle": "underline",
    "terminal.integrated.fontFamily": "'Cascadia Code PL', Menlo, Monaco, 'Courier New', monospace",
    "terminal.integrated.fontSize": 12
}
```

Save your settings.json file.

#### iTerm2

```bash
brew install --cask iterm2
```

Configure iTerm to use Cascadia Code font and ligatures by

* Launching iTerm
* Going to Profiles/Open Profiles...
* Click Edit Profiles
* Select Default (left pane)
* Select Text Tab (right pane)
* Change the font to Cascadia Code PL
* Check Use Ligatures
* Close settings and restart iTerm

#### Visual Studio

```bash
brew tap homebrew/cask-versions
brew install --cask visual-studio
```

Enter your password as required.

As of Nov 3, 2021 node and npm are not in the path for Visual Studio.  The simplest approach is to symlink node and npm under /usr/local/bin

```bash
cd /usr/local/bin
sudo ln -sf /opt/homebrew/bin/node
sudo ln -sf /opt/homebrew/bin/npm
```

#### Go and Powerline Go (optional)

```bash
brew install go
go install github.com/justjanne/powerline-go@latest
```

Add the following to your .bash_profile

```bash
GOPATH=$HOME/go
function _update_ps1() {
    PS1="$($GOPATH/bin/powerline-go -error $?)"
}
if [ "$TERM" != "linux" ] && [ -f "$GOPATH/bin/powerline-go" ]; then
    PROMPT_COMMAND="_update_ps1; $PROMPT_COMMAND"
fi
```

Close your iTerm window and restart.

Ensure that you run the application in Chrome as Safari had a known authentication error.  

Please proceed to the [General Setup](Configuration) section to complete your Health Gateway development environment.
