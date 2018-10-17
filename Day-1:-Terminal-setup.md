**SWITCH: From _Bash_ to _Zsh_ shell**

`zsh --version` ZSH comes prebuilt in Mac. Check the version, in case we want to update. Mine is 5.3 which is good.

`which zsh` Find out where is our zsh making sure it is in `usr/bin`.

`/bin/zsh` Result looks good.

`chsh -s /bin/zsh` Making ZSH our default shell. This will be followed by 'changing shell' message and a prompt to enter password. At this point, we can restart the terminal and terminal's title bar should say 'zsh' instead of 'bash'.

**INSTALL: _Oh My Zsh_**

`sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"` This will make us 10x faster and productive while working on our terminal, and also jazz it up!. More to read at [https://github.com/robbyrussell/oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh). At this point, we can restart the terminal.

**INSTALL: _Syntax Highlighting_ and _Auto Suggestions_ plugins**

`git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting`

`git clone https://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions`

`nano ~/.zshrc` or `open ~/.zshrc` Once open, add `zsh-syntax-highlighting` and `zsh-autosuggestions` in the plugins section and `CMD+X` or `CMD+S` to save.

`source ~/.zshrc` Re-read Zsh configuration.

source ~/.zshrc (re-read)

**INSTALL: _Powerline Fonts_**

`$ git clone https://github.com/powerline/fonts.git` Get Powerline fonts.

`$ cd fonts $ ./install.sh` Install them.

**SWITCH: From _robbyrussell_ to _agnoster_**

`$ open ~/.zshrc`

`ZSH_THEME="agnoster"` Once open, change the theme to 'agnoster' and `CMD+S` to save.

`source ~/.zshrc` Re-read Zsh configuration.

**SWITCH: From _Homebrew_ to _Argonaut_ profile**

Download color presets zip from [https://github.com/pwaleczek/Argonaut-theme#os-x-terminal](https://github.com/pwaleczek/Argonaut-theme#os-x-terminal).

Open `Preferences > Profile > Import`

Navigate to the extrated folder `Argonaut-theme-master > os-x-terminal > Argonaut.terminal` and choose to make it default.

Change the font to `Inconsolata-dz for Powerline`.

And after we restart our terminal it should be set up the way we want!

![Zsh Terminal](https://github.com/proviveknayan/my-mac-life/blob/master/images/zsh-terminal.png)

In Visual Studio Code `Settings > Features > Terminal Integrated: Font Family` put `Inconsolata-dz for Powerline` to have similar experience in VSC's integrated terminal.