# Local startup recovery check on 2026-12-20

Merged PR 308 at 0f7242602865b4a6ddc3a2c6583308fb229958b5. The x64 Release passed 407 focused tests. Verified 23 replaced files and unchanged configuration. Full suite paused. No tester ZIP.

At 59.941 Hz with a six-frame reserve, the startup advance expired with zero attempts at source 2116. Fresh direct display data at source 2123 confirmed 166.937 ms and seeded 150.254 ms. A planned drop at scene 6, source 2369, verified at source 2393 at 150.357 ms. Source 3609 measured 150.266 ms with 10.042 ms worst render headroom over five seconds. The submit interval covering the correction skipped one source. Sources 3599 through 3898 had no skips or repeats and a maximum submission gap of 18.2404 ms.

This run covers deferred startup recovery. The initial advance still did not execute. Repeat and observer-interruption recovery were not demonstrated live in this check.
