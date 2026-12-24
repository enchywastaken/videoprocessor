# VideoProcessor 2.0 RC2.2 release evidence

[RC2.2](https://github.com/billslack2/videoprocessor/releases/tag/2.0-beta-rc2.2) was published on December 24, 2026 as standard GitHub Latest, release 495835334. [PR #315](https://github.com/billslack2/videoprocessor/pull/315) merged into v2.0.20-beta. The public tag resolved to [18eb7f5be3d17e719b83900985fd7f67c19e8c9a](https://github.com/billslack2/videoprocessor/commit/18eb7f5be3d17e719b83900985fd7f67c19e8c9a). Its tree 868b16b6ad2c12048e200642bbb6df634447820c matches the tested feature head d497f4fa9d56eb9526ee228c3e367325952daa5c. [Compare with RC2.1](https://github.com/billslack2/videoprocessor/compare/f99f03b3de6cbf641e41fd53d18bee00e63496e2...18eb7f5be3d17e719b83900985fd7f67c19e8c9a).

## Distribution

Version 2.0.0-rc2.2 is available to the Beta updater audience at sequence 20261224053831. The signed descriptor expires March 24, 2027 at 08:34 UTC. Both RC2.1 updaters discovered the correct RC2.2 package from GitHub in memory, matched the signed bytes, and rejected it for Stable. The release run did not install or restart the local player. Setup and application binaries are unsigned. The [Vertex2 EDID](https://github.com/billslack2/videoprocessor/blob/18eb7f5be3d17e719b83900985fd7f67c19e8c9a/docs/edid/README.md) is optional and applied manually.

| Download | Bytes | SHA-256 |
| --- | ---: | --- |
| [Full installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.2/VideoProcessorSetup-2.0.0-rc2.2-18eb7f5be3d1.exe) | 28383269 | 0bef84bfce84c19901ab3f18e60d3509ff558494338b03c792a447efb76825fc |
| [Config-only installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.2/VideoProcessorConfigSetup-2.0.0-rc2.2-18eb7f5be3d1.exe) | 18172250 | e4e022c7b34af1284bdb4938b846894e5d7296f066c4b98cef37efc272db3ec1 |
| [Portable ZIP](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.2/VideoProcessor-2.0.0-rc2.2-18eb7f5be3d1-x64-Portable.zip) | 41797105 | 3946187a0cf59b0ccbd890501150540a16bd839b79035b9597505065d8b569b5 |
| [Vertex2 EDID](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.2/vertex2-lg-dv30-hdr10bit.bin) | 256 | 9a271cf7e071bf247a1804efda3a62fdc182e161951c1097c40484c210956b01 |
| [Signed updater descriptor](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.2/vp-update.json) | 5153 | 4f97f980759dd85eadde70514169b28278fa50ebd14e1c254154106e367e429a |

The local export, draft downloads and public downloads all passed verification. Eight native outputs, nine renderer dependencies, 73 full and 27 Config-only manifest entries, the two embedded updater keys and 74 portable entries were verified. The ZIP has the matching sample configuration and no active configuration. Fresh portable users copy VideoProcessor.cfg.example to VideoProcessor.cfg once. Existing settings are preserved on upgrades.

## Qualification

- Built x64 Release with MSVC 14.44.35207, Qt 6.8.3 and Inno Setup 6.7.3. Defender passed the staged payloads, both installers and ZIP. Passed 64 installer helper checks, 20 identity checks, 23 runtime checks, and 8 portable sample contract checks.
- The first native run passed 4,299 of 4,300 tests. SameSizeEditWithRestoredWriteTimeInvalidatesCache saw an old value once. The cache revision code is unchanged. Twelve focused runs passed on each of RC2.1 and RC2.2. The full verified-build rerun passed 4,300 of 4,300 tests without source or test edits. The first failure remains unexplained. Config passed 142 offscreen checks and the shutdown check on the Windows backend.
- Dedicated QA installer identities covered 231 full lifecycle checks, restoration after a corrupt payload, and 17 previous portable ZIP adoption assertions. Real upgrade, rollback, re-upgrade and uninstall preserved eight full and four Config-only operator files. The initial fresh fixture stopped on access denied while an elevated player was present. Rechecks after player exit passed. Existing production Config was outside the QA targets. Clean Windows without Visual Studio, production-identity installation, manual Config Apply and OK, and playback of the exact packaged binaries remain unverified.
- Paired replay kept the whole picture on 873 captured basketball frames with and without menus. Twelve cold-start false crops became zero in the final detector refinement. Mandalorian and Eternals switched at the same frames in the comparison, and 1,213 synthetic control decisions matched. The previously installed feature build recorded 7,174 settled presentations without reported holds, drops, repeats or gaps in fullscreen Independent Flip. Captures have gaps. A last viewer-verified good sports baseline and the exact November 24 captioned return were unavailable.

The private release receipts, first run, cache checks, manifests and hashes are under G:\codex-vp-builds\rc22-18eb7f5b. The sports comparison report and local playback receipt are under G:\codex-vp-capture-archive\20261224\court-25388.
