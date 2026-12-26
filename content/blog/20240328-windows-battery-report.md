---
title: Check battery status in Windows
date: 2024-03-28
tags:
  - windows
Created: 2026-12-26, 15:16:31
Modified: 2026-12-26, 15:18:11
---

# Check battery status in Windows

Open Windows Powershell with Administrator rights and [run](https://www.pcmag.com/how-to/how-to-check-your-laptops-battery-health-in-windows-10):

```powershell
powercfg /batteryreport /output "C:\battery-report.html"
```

Check the report at `C:\battery-report.html`.
