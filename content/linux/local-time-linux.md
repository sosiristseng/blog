---
title: Local time in Linux
date: 2024-03-23
tags:
  - linux
created: 2026-12-26, 16:19:50
modified: 2026-12-26, 17:03:15
---

# Local time in Linux

When dual-booting Linux and Windows, it might be better to set the clock to the local time zone in Linux[^localtime] to in sync with Windows settings.

```bash
timedatectl set-local-rtc 1
```

[^localtime]: https://itsfoss.com/wrong-time-dual-boot/
