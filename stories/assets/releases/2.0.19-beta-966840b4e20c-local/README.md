# Immediate startup advance on 2026-12-20

PR 309 merged at 966840b4e20cb111a1bcf746715b90f1cb04b5d7. Both x64 Release builds passed 408 focused tests. Verified all 23 changed files and unchanged player configuration. Full suite remains paused.

At 59.941 Hz, the first launch kept 149.090 ms. On the second launch source 615 requested and executed the advance at 161.771 ms. Only source 616 was retired. The reserve briefly went from six to five and returned to six. Source 700 verified 144.945 ms on the first attempt. Source 2040 reported stable delay of 144.974 ms. Scene correction learned 144.948 ms at source 2116. No additional step was needed through source 2700.

The queue held six at the actual advance. The seven-entry case was tested in the focused suite. Sources 902 through 1201 had no skipped or repeated submissions, a maximum submission gap of 20.6524 ms and a maximum RenderLocked time of 3.4952 ms.
