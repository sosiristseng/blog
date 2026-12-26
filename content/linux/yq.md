---
title: yq
tags:
  - cli
created: 2026-12-26, 16:19:51
modified: 2026-12-26, 16:36:17
---

# yq

Editing YAML files on-the-fly with [yq](https://github.com/mikefarah/yq).

## Using yq in GitHub actions

For example, to disable jupyter book cell execution in GitHub actions, one can edit `docs/_config.yml` and set `execute_notebooks` to `off`.

```yaml
- name: Disable code cell execution
  uses: mikefarah/yq@master
  with:
    cmd: yq -i '.execute.execute_notebooks = "off"' 'docs/_config.yml'
```
