
- defaults write -g KeyRepeat -int 2
- defaults write -g InitialKeyRepeat -int 15
- defaults write -g NSConvolutionOverride1 -float 1
- defaults write -g ApplePressAndHoldEnabled -bool false

# Config

The contents of `~/.config` on my Macs. The repo is named `dot`, so clone it into a folder named `.config`.

## Setup

### 1. Install Homebrew

Install [Homebrew](https://brew.sh) and add it to `PATH` as the installer says. This comes first because `zshrc` calls `brew` at startup.

### 2. Clone into `~/.config`

Register the Mac's SSH key on GitHub, then run:

```sh
git clone git@github.com:kantake1/dot.git ~/.config
```

For a Mac that only pulls, `https://github.com/kantake1/dot.git` works without a key.

If `~/.config` already has files, connect the repo inside it instead:

```sh
cd ~/.config
git init -b main
git remote add origin git@github.com:kantake1/dot.git
git fetch origin
git checkout main
```

If `git checkout main` stops and lists files, move them out of `~/.config` and run it again.

### 3. Link zsh and vim

If `~/.zshrc` or `~/.vimrc` already exists, rename it first.

```sh
ln -s ~/.config/zsh/zshrc ~/.zshrc
ln -s ~/.config/vim/vimrc ~/.vimrc
```

### 4. Install packages

Open a new terminal, then install everything in `homebrew/Brewfile`:

```sh
brew bundle
```

## Sync

Before editing:

```sh
cd ~/.config
git pull --rebase
```

After editing:

```sh
cd ~/.config
git add -A
git commit -m "Update: what changed"
git push
```

If a pull changes the Brewfile, run `brew bundle` before any `brew install`. The `brew()` function in `zshrc` rewrites the Brewfile from the packages on the current Mac, so packages added on the other Mac would be lost.

---

## Defaults

- defaults write -g KeyRepeat -int 2
- defaults write -g InitialKeyRepeat -int 15
- defaults write -g NSConvolutionOverride1 -float 1
- defaults write -g ApplePressAndHoldEnabled -bool false
