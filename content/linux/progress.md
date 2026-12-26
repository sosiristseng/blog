---
title: progress
tags:
  - cli
created: 2026-12-26, 16:19:51
modified: 2026-12-26, 16:58:25
---

# progress

[progress](https://github.com/Xfennec/progress) measures the speed and progress of ongoing commands (For instance, file copy command `cp`).

## Install

```sh
sudo apt install progress
```

## Usage

[Run `progress`](https://github.com/Xfennec/progress#what-can-i-do-with-it) in the terminal.

Watch all processes:

```sh
watch progress -q
```

Launch and monitor any heavy command

```sh
cp bigfile newfile & progress -mp $!
```
