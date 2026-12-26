---
title: heredoc
date: 2024-09-16
tags:
  - cli
Created: 2026-12-26, 16:19:50
Modified: 2026-12-26, 17:04:06
---

# heredoc

Use [heredoc](https://en.wikipedia.org/wiki/Here_document) to pass the string as-is between two delimiters (e.g. `EOF`)

<!--more-->

For example, to add a block of text into `~/.xprofile`,

```sh
cat << "EOF" >> ~/.xprofile
# ~/.xprofile
export GTK_IM_MODULE=ibus
export QT_IM_MODULE=ibus
export XMODIFIERS=@im=ibus
ibus-daemon -drx
EOF
```
