# github.com/anthonygrimes/dotfiles

Home to my dotfiles, designed to be idempotent and applied periodically or on a fresh machine.

## Installation Steps

### 1. Install Homebrew

```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### 2. Install chezmoi and 1Password

```shell
brew install chezmoi
brew install --cask 1password
```

### 3. Setup 1Password SSH Agent

Sign in to 1Password and turn on its SSH agent under Settings > Developer.
Make a note of the ssh vault name and public key you wish to use.

### 4. Pull down and apply dotfiles

Apply the dotfiles, which also installs everything in the [Brewfile](src/Brewfile) and
the [mise config](src/dot_config/mise/config.toml):

```shell
chezmoi init --apply anthonygrimes
```

### 5. Sign into `gh` cli

Open a new terminal and run `gh auth login`, choosing SSH as the protocol.

### 6. Check SSH configuration

Run `ssh -T git@github.com`, and verify the right user is returned.

### 7. Do application specific settings and logins

See anything noted in the [Brewfile](src/Brewfile) not configured above.

## Everyday use

| Command                 | What it does                                                                        |
|-------------------------|-------------------------------------------------------------------------------------|
| `chezmoi update`        | Pull the latest changes and apply them                                              |
| `chezmoi diff`          | Preview what would change                                                           |
| `chezmoi apply`         | Apply changes, installing packages and tools if the Brewfile or mise config changed |
| `chezmoi edit ~/{file}` | Edit a managed file                                                                 |
| `chezmoi add ~/{file}`  | Start managing a file                                                               |
| `mise run su`           | Upgrade Homebrew packages and mise tools, then remove unused dependencies and files |

Machine-specific shell settings go in `~/.zshrc.local`, which is not managed.

See the [chezmoi docs](https://www.chezmoi.io/user-guide/command-overview/) for everything else.
