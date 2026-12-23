# VideoProcessor 2.0 RC2 standard release • December 23, 2026

[PR #313](https://github.com/billslack2/videoprocessor/pull/313) merged into the GitHub default branch, `v2.0.20-beta`. The [standard GitHub release](https://github.com/billslack2/videoprocessor/releases/tag/2.0-beta-rc2) targets [45cb4dc42560c1bb3ff741799a17be11df5418ce](https://github.com/billslack2/videoprocessor/commit/45cb4dc42560c1bb3ff741799a17be11df5418ce). Its verified tag is `2.0-beta-rc2`. Published December 23, 2026 at 23:54 UTC. Promoted to GitHub Latest on December 23, 2026. All five public downloads were verified again after promotion. The tag and package hashes are unchanged. The active installation and story states are unchanged.

## Package verification

Both x64 Release installers use version 2.0.0-rc2 and beta update sequence 20261223221034. The release used v143 / MSVC 14.44.35207, Qt 6.8.3 and Inno Setup 6.7.3. Both updater assemblies validated the signed metadata, package URLs and installed manifests. The signature expires on March 23, 2027 at 23:45 UTC. The Windows installers and applications lack publisher signatures.

All five public downloads and GitHub asset digests matched the local SHA-256 values. Both packaged updaters verified the metadata downloaded from the public release. Eligible Beta installations can discover RC2. The signed metadata still specifies Beta, so VP does not offer this build to Stable subscribers.

| Public asset | Bytes | SHA-256 |
| --- | ---: | --- |
| [Full installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2/VideoProcessorSetup-2.0.0-rc2-45cb4dc42560.exe) | 28375213 | `a7251d9ea68852bc0e30aa95603e61d140ef4ecd948e12d38ad0ea69189296ab` |
| [Config-only installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2/VideoProcessorConfigSetup-2.0.0-rc2-45cb4dc42560.exe) | 18169079 | `0139f534ae327970407860d49fb8bb38c4778beb8b10776ba0584a1b0b345561` |
| [Portable ZIP](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2/VideoProcessor-2.0.0-rc2-45cb4dc42560-x64-Portable.zip) | 41785708 | `e499cd6621332f958960a77af82ba743ff14b0ddf68bad2c1b7fe6ba6dddde06` |
| [Vertex2 EDID](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2/vertex2-lg-dv30-hdr10bit.bin) | 256 | `9a271cf7e071bf247a1804efda3a62fdc182e161951c1097c40484c210956b01` |
| [Signed updater metadata](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2/vp-update.json) | 6689 | `b932a4cb3e0044f2e6b10d0dd38a13263398110f2a585fe73450d028b77a91a5` |

The [EDID guide](https://github.com/billslack2/videoprocessor/blob/45cb4dc42560c1bb3ff741799a17be11df5418ce/docs/edid/README.md) describes optional manual installation.

## Verification on the development machine

- All 4,297 native cases passed with none skipped. Config reported 138 passes offscreen. Windows message handling and two popup layout tests failed offscreen and passed on the Windows backend.
- Verified 73 full and 27 Config-only manifest files, 8 built outputs, 9 renderer dependencies and all 74 ZIP entries. The portable sample matches the source and the ZIP contains no active configuration. Defender found no threats in the staged payloads, installers or ZIP.
- The release wrapper passed 64 installer helper, 20 identity, 23 runtime prerequisite and 8 portable sample contract checks. The isolated full installer passed 231 lifecycle checks, damaged-payload rollback and 17 checks for adopting the RC1 portable install.
- Tested full and Config-only upgrades, rollback and re-upgrade from the [December 3 RC1 package source](https://github.com/billslack2/videoprocessor/commit/b3de03dd1caf10ed04a1dcedc294344edbd8ecb0). Both versions used isolated QA identities and the RC2 installer template. The full RC1 files matched the prior installer manifest after restoring the configuration seed from the original ZIP. A back-to-back upgrade correctly stopped on a busy executable. With time between installs, the full cycle preserved eight operator files through uninstall. Config also passed repair and retained all four test files. Its shared write check creates empty renderer directories. No renderer payload was installed.
- In the earlier playback qualification, two full synthetic graphics sequences had zero false crops in 4,320 frames. Eight of twelve shortened variants still failed. The actual dynamic ad was unavailable. The November 24 captioned return used a surrogate. The timing replay passed, but recovery from a new live Independent Flip hold remains unconfirmed.

Clean Windows without Visual Studio, production-identity setup and manual Config Apply, OK and reopen remain unverified. Local evidence is under G:\codex-vp-builds\rc2-45cb4dc4. The export contains validation\release-receipt.json and validation\release.trx. The checks and verification directories contain the upgrade, signing and downloaded-asset evidence.
