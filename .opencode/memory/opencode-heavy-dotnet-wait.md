---
name: Heavy-run .NET build waiting
description: Avoiding a stuck PowerShell wait after dotnet build has completed in the heavy-run wrapper.
---

# Heavy-run .NET build waiting

- In the 2026-12-14 Bot build session, `Start-Process -Wait` around the heavy-run `dotnet build` stayed open after MSBuild had already reported success; reusable MSBuild background processes caused the wait to outlive the completed build. Prefer the direct heavy helper invocation (`& $exe $helper claim $ticket -- dotnet build ...`) and inspect its exit code/output instead of wrapping it in `Start-Process -Wait`.
- The heavy-run claim wrapper split `-nodeReuse:false` into `-nodeReuse: false`, which failed there. This flag worked with direct `dotnet build`, but was not verified through the wrapper.
