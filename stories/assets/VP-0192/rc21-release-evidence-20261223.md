# VideoProcessor 2.0 RC2.1 release evidence

Published [RC2.1](https://github.com/billslack2/videoprocessor/releases/tag/2.0-beta-rc2.1) as GitHub Latest on December 23, 2026 Eastern time (December 24 at 02:25:31 UTC). GitHub release 495520087 is public and marked as a standard release. [PR #314](https://github.com/billslack2/videoprocessor/pull/314) merged into `v2.0.20-beta` at [f99f03b3de6cbf641e41fd53d18bee00e63496e2](https://github.com/billslack2/videoprocessor/commit/f99f03b3de6cbf641e41fd53d18bee00e63496e2). The public tag resolves to that exact commit. [Compare with RC2](https://github.com/billslack2/videoprocessor/compare/45cb4dc42560c1bb3ff741799a17be11df5418ce...f99f03b3de6cbf641e41fd53d18bee00e63496e2).

The signed descriptor offers version `2.0.0-rc2.1` on Beta with sequence `20261224003806` for both full and Config-only installs. RC2 used `20261223221034`. Both packaged updaters verified the descriptor and their payloads. The RC2 full updater also selected the correct public full installer through its live GitHub discovery path, matched the signed envelope byte for byte and rejected the update for Stable. Discovery ran in memory. No production installation or configuration was changed. All five existing RC2 assets were rechecked and remain unchanged.

## Public assets

Every file was downloaded and verified before publication and again through its public URL. Sidecars, build receipts and installation manifests remain with the build. The [Vertex2 EDID](https://github.com/billslack2/videoprocessor/blob/f99f03b3de6cbf641e41fd53d18bee00e63496e2/docs/edid/README.md) is optional and applied manually.

| Download | Bytes | SHA-256 |
| --- | ---: | --- |
| [Full installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.1/VideoProcessorSetup-2.0.0-rc2.1-f99f03b3de6c.exe) | 28375323 | `c3b22b1edda8313dea6cd6ed3a42e8a0f9de0770e65eab84b5f5ade4b4ca0804` |
| [Config-only installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.1/VideoProcessorConfigSetup-2.0.0-rc2.1-f99f03b3de6c.exe) | 18171456 | `37932cc2bf7b882b656b24989947b0bca233e16ade0bd52988e7fb04b43b6358` |
| [Portable ZIP](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.1/VideoProcessor-2.0.0-rc2.1-f99f03b3de6c-x64-Portable.zip) | 41787798 | `17eda54fc5652cdd51c2339d8f4c3729885c67039b7dd88f3fbee6fcaf7d375e` |
| [Vertex2 EDID](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.1/vertex2-lg-dv30-hdr10bit.bin) | 256 | `9a271cf7e071bf247a1804efda3a62fdc182e161951c1097c40484c210956b01` |
| [Signed updater metadata](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.1/vp-update.json) | 5829 | `e628e375e961cba1f8466885fbe89c9f44ee6c0acf44e35c149bacdff094b750` |

## Display and subtitle verification

- New Display profiles start in Automatic with Prefer Independent Flip. The native resolution policy reopens in Automatic. Legacy desktop resolution, per-profile fullscreen settings, the shared every-refresh preference and custom modes survived Config save and reopen checks.
- In the December 16 letterbox incident with controls hidden, RC2 reconstructed 0 of 97 saved inputs. The corrected code reconstructed all 97 twice at every-frame analysis and all 90 ready inputs twice at alternate cadence. Seven inputs lacked captured predecessors at alternate cadence. Both builds excluded the controls-visible overlay. Its wider pixels belong to the playback controls. The viewer accepted this distinction.
- The timed worker replays found no worker drops, worker failures or mismatched source identities. They checked composition geometry at fixed movie bounds. The captures have gaps and cannot prove live HDMI timing, full renderer output or absence of visible flicker.
- The two implementation headers used in the replay matched commit `de2073d53e7a93e3223f5e3b455db50725cac322`. A separate run passed 254 motion, subtitle and GPU checks on clean `ac2f7a1d0d21a666a08c430cbf286340afae68aa`. The tree hash and libplacebo dependency matched the release. The merged x64 Release build passed all 4,299 native tests. Config passed 139 checks offscreen. The shutdown and two dropdown tests required the Windows backend, as on RC2. All three passed there.

## Packaging and installation

- Clean x64 Release build with MSVC 14.44.35207, Qt 6.8.3 and Inno Setup 6.7.3. The packages include app-local CRT 14.44.35211.0 and MFC 14.44.35207 minimums. The installers and VP binaries are unsigned. Defender found no threats in the staged payloads, installers or ZIP.
- Verified eight native outputs, nine renderer dependencies, 73 full and 27 Config-only manifest entries, and 74 ZIP entries. The portable sample matched the source configuration. The ZIP carries no active configuration. Packaging passed 64 helper, 20 identity, 23 prerequisite and eight sample contract checks.
- The isolated full installer passed 231 lifecycle assertions, damaged-payload rollback and 17 RC2 portable adoption assertions. A separate full RC2 to RC2.1 upgrade, rollback, re-upgrade and uninstall retained eight operator files. Config-only passed the same cycle plus repair and retained four files.
- Installers for these tests used dedicated QA identities. The full lifecycle harness ran the fixture Config offline with tray restoration to avoid taking over an existing tray. The Config-only harness allowed the previously identified running Config outside the test root. Production binaries and installer logic were unchanged.
- Clean Windows without Visual Studio, production-identity setup, fresh live playback and a manual Config Apply, OK and reopen cycle remain unverified.

Local build receipts, lifecycle results and downloaded-file checks are in `G:\codex-vp-builds\rc21-f99f03b3` under `export\validation`, `checks` and `verification`. Original replay data and the follow-up review are under `G:\codex-vp-capture-archive\20261223\display-hyphen-1223`.
