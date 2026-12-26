---
title: Kill zombie processes
date: 2024-04-21
tags:
  - cli
created: 2026-12-26, 16:19:50
modified: 2026-12-26, 17:03:41
---

# Kill zombie processes

Find and kill zombie process(es). [^1]

```sh
ps axo stat,ppid,pid,comm | grep -w defunct
```

Kill parent process(es)

```sh
sudo kill -9 $ppid
```

## Kill all processes of a user

```sh
sudo pkill -U $UID
```

[^1]: https://wordpress.cine.idv.tw/index.php/2021/02/25/what-to-do-when-ubuntu-displays-there-is-1-zombie-process-upon-login/
