---
title: Check battery status in Windows
date: 2024-03-28
tags:
  - windows
created: 2026-12-26, 20:01:16
modified: 2026-12-26, 21:01:30
---

# Check battery status in Windows

Open Windows Powershell with Administrator rights and [run](https://www.pcmag.com/how-to/how-to-check-your-laptops-battery-health-in-windows-10):

```powershell
powercfg /batteryreport /output "C:\battery-report.html"
```

Check the report at `C:\battery-report.html`.
