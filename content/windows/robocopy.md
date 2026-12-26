---
title: robocopy
tags:
  - cli
  - windows
created: 2026-12-26, 16:19:51
modified: 2026-12-26, 16:53:24
---

# robocopy

How to copy files with [robocopy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy).

List its commands

```powershell
robocopy /?
```

For instance, to mirror (`/MIR`) two folders with multithreading (`/MT`)

```powershell
robocopy SOURCE DESTINATION /MIR /MT
```
