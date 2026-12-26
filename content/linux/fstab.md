---
title: fstab
date: 2024-04-23
tags:
  - cli
  - disk
Created: 2026-12-26, 16:19:50
Modified: 2026-12-26, 17:04:18
---

# fstab

## Mount NAS drive in Linux at boot

Add the following entry to `/etc/fstab` to automatically mount NAS drives at boot

<!--more-->

```txt {filename="/etc/fstab"}
//NAS_IP/directory /mnt/point cifs credentials=/home/user/.nascred,uid=1000,gid=1000,x-systemd.automount,x-systemd.mount-timeout=10  0  0
```

```txt {filename="/home/user/.nascred"}
username=your_username
password=your_password
```
