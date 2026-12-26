---
title: xargs
tags:
  - cli
Created: 2026-12-26, 16:19:51
Modified: 2026-12-26, 16:36:12
---

# xargs

[Arch General Commands Manual: xargs](https://man.archlinux.org/man/xargs.1.en)

Using `sed` and `xargs` to pass a list of arguments to a command from a text file.

For example, to install two lists of packages in Ubuntu:

```sh
cat list1.txt list2.txt | sed 's/#.*$//' | xargs sudo apt install
```

- `xargs` takes the output from `sed` as arguments to `apt`
- `sed 's/#.*$//'` filters out text after `#`. So the `list2.txt` can have comments like this

```txt
# Comment
item1
item2  # A comment after an item
    item3  # indent OK
```
