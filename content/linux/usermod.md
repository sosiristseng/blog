---
title: usermod
date: 2025-01-10
tags:
  - cli
created: 2026-12-26, 16:19:51
modified: 2026-12-26, 16:45:09
---

# usermod

Use the [`usermod` command](https://linux.die.net/man/8/usermod) to move the home directory for a user.

Login as another user with `sudo` rights.

```bash
sudo pkill -u $USER                # kill user processes
sudo usermod -m -d /new/home $USER # Change user home dir (-d) and move (-m) the content into the new folder
```
