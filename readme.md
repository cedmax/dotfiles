# .dotfiles

## note to self
To configure the machine run:

```sh
curl -L https://github.com/cedmax/dotfiles/raw/master/setup.sh | sh
```

## default applications

File associations are managed in `home/.duti`, linked to `~/.duti` by Homeshick. The setup script applies them after Homebrew Bundle installs the applications, and interactive Zsh sessions reapply them in the background. Changes made in Finder to managed file types will be overwritten when you open a new terminal.

On an existing machine, update the dotfiles and install/apply the associations:

```sh
homeshick pull dotfiles
homeshick link dotfiles
brew bundle --file="$HOME/Brewfile"
duti ~/.duti
```

Edit `~/.duti` to change the managed associations; run `duti ~/.duti` to apply them immediately and see any errors. Use `duti -x json` to inspect the current default for an extension. macOS can share type identifiers between extensions, so changing one may also affect related file types.

## note to anyone else
I have to give credits to my buddy [Luca](https://sirlisko.com/blog/dotfiles-one-to-rule-them-all/) (yes, I have to, he actually asked for it): even tho he didn't invent dotfiles or the idea of storing them on github, he's the very first one who put the idea in my head of actually doing it.
