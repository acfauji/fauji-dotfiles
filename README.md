# Fauji Dotfiles

Personal development environment configuration for security research and development.

## Contents

- `.bashrc` / `.zshrc` — Shell configuration
- `.vimrc` / `.nvim` — Editor configuration
- `scripts/` — Utility scripts
- `tools/` — Tool installation scripts
- `aliases/` — Shell aliases and functions

## Setup

There is no `install.sh`; the scripts are deliberately run one at a time so you
can read what each one does before it touches your machine.

```bash
git clone https://github.com/acfauji/fauji-dotfiles.git ~/.dotfiles

# 1. shell extras + aliases (appends a single sourced block, keeps a backup)
cp ~/.dotfiles/.bashrc_extra ~/.bashrc_extra
printf '\n[ -f ~/.bashrc_extra ] && . ~/.bashrc_extra\n' >> ~/.bashrc

# 2. tooling (apt/pip installs — read the script first)
bash ~/.dotfiles/scripts/install_tools.sh

# 3. SSH keys and config
bash ~/.dotfiles/scripts/setup_ssh.sh

# 4. periodic update check
bash ~/.dotfiles/scripts/check_updates.sh
```

Every script is `bash -n` clean and prints what it changes. `.gitconfig` is a
template: copy it, then set your own `user.email` to the GitHub noreply address
so commits stop publishing a real mailbox.


## License

MIT
