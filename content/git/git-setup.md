---
title: Git setup
tags:
  - development
Created: 2026-12-26, 16:01:55
Modified: 2026-12-26, 17:35:17
---

# Git setup

[Git](https://git-scm.com/) version control.

**Windows**

```powershell
choco feature enable -n=useRememberedArgumentsForUpgrades
choco install -y git.install --params "'/NoShellIntegration'"
```

**Ubuntu**

Usually `git` is included in Ubuntu installation. To install the latest version of git:

```sh
sudo add-apt-repository -y ppa:git-core/ppa
sudo apt update && sudo apt install -y git git-lfs
```

After `git` is installed, add user settings.

```sh
# Default is true on Windows machines
git config --global user.name yourname
git config --global user.email yourname@company.com
```

## Settings

See [git config docs](https://git-scm.com/docs/git-config).

### Force Git to use `LF` line endings in Windows

```sh
# Default is true on Windows machines
git config --global core.autocrlf false
git config --global core.eol lf
```

To apply the setting to all files in the repository, run:

```sh
git add --update --renormalize
```

### Rebase settings

```sh
git config --global pull.rebase true
git config --global rebase.autoSquash true
git config --global rebase.autoStash true
```

## Login to GitHub and GitLab via SSH keys

See [[ssh#Accessing GitHub repositories via SSH]]
