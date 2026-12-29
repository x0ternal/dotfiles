# dotfiles
Kitty + Starship, Catppuccin style, on Arch + GNOME.

## Install
    sudo pacman -Syu kitty starship ttf-jetbrains-mono-nerd
    mkdir -p ~/.config/kitty
    cp kitty/kitty.conf ~/.config/kitty/
    cp starship/starship.toml ~/.config/
    echo 'eval "$(starship init bash)"' >> ~/.bashrc

## Preview
![preview](preview.png)
