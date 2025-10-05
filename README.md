# My Ubuntu Config
This repository created to save my ubuntu theme config

## Require
- tweaks
- extensions
- zsh
- oh-my-zsh
- kitty

## Ubuntu themes config
Using tweaks and ubuntu extension manager to configure ubuntu window and icons

- Place .icons and .themes file on /home/user/ directory
- On extension manager install and activate :
    - User Themes
    - Dash to Dock
    - Coverflow Alt-Tab
    - Blur my Shell
- On tweaks set themes that you want to use
- Reboot if it's necessary

## Zsh themes config
- Install kitty terminal using ```sudo apt install kitty```
- Install zsh ```sudo apt install zsh```
- Set zsh to default shell ```chsh -s $(which zsh)``` and reopen terminal.
- Install oh-my-zsh 
    ```bash
    sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
    ```
- Download pluggin you need. in this case I installing this pluggin:
    -   ```bash
        git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
        ```
    -   ```bash
        git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
        ```
- After plugin downloaded then edit .zshrc file and search for
    ```bash
    plugins=(
        git 
        zsh-autosuggestions 
        zsh-syntax-highlighting
        history
    )
    ```
    then save and reload
- Install nerd font so you can load icon on your terminal. In my case I use Fira Mono font https://www.nerdfonts.com/font-downloads
- Install powerlevel10k themes
    ```bash
    git clone --depth=1 https://github.com/romkatv/powerlevel10k.git "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
    ```
- After the themes is downloaded, edit your .zshrc and find or add this
    ```bashZSH_THEME="powerlevel10k/powerlevel10k"
    ZSH_THEME="powerlevel10k/powerlevel10k"
    ```
- restart or source your terminal

## Kitty terminal config
Place the kitty folder on /home/user/.config/, you can edit the kitty.conf file inside if you want to change the configuration.