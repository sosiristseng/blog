---
title: Environment variables
Created: 2026-12-26, 17:05:04
Modified: 2026-12-26, 17:05:29
---

# Environment variables

[Environment variables in Powershell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_environment_variables?view=powershell-7.3)

## Session (temporary) variables

Variables created by `set` are bound to the current session and not persistent.

```powershell
$Env:FOO = "example"
$Env:FOO
```

## Persistent variables

- GUI: Windows Settings -> Advanced system settings -> Set **Environment Variables**.
- Powershell: `[Environment]::SetEnvironmentVariable('KEY', 'VAL', 'Machine')`
- Cmd: `SETX KEY VAL`
