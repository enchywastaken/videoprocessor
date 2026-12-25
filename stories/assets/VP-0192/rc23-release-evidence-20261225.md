# VideoProcessor 2.0 RC2.3 release evidence

[RC2.3](https://github.com/billslack2/videoprocessor/releases/tag/2.0-beta-rc2.3) became standard GitHub Latest on December 25, 2026 at 05:26 UTC. Release 496968445 and its public tag resolve to [782edaa0c6517600b898daa68ddeb3368186b515](https://github.com/billslack2/videoprocessor/commit/782edaa0c6517600b898daa68ddeb3368186b515), the merge of [PR #316](https://github.com/billslack2/videoprocessor/pull/316) into v2.0.21-beta. Tree 282d61f678b5ad12359bd5155061a7646903473f matches the tested feature commit 0f72061f226556d9b887244f3b2cf03fe3f9cedd. [Compare with RC2.2](https://github.com/billslack2/videoprocessor/compare/18eb7f5be3d17e719b83900985fd7f67c19e8c9a...782edaa0c6517600b898daa68ddeb3368186b515).

## Distribution

The full and Config-only installers use 2.0.0-rc2.3 on Beta at sequence 20261225035158. The signed descriptor expires March 25, 2027 at 05:23 UTC. Both RC2.2 updaters discovered their correct packages through public GitHub on Beta and declined this release on Stable. Setup and application binaries lack Authenticode signatures. The [Vertex2 EDID](https://github.com/billslack2/videoprocessor/blob/782edaa0c6517600b898daa68ddeb3368186b515/docs/edid/README.md) is optional and applied manually.

| Public download | Bytes | SHA-256 |
| --- | ---: | --- |
| [Full installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.3/VideoProcessorSetup-2.0.0-rc2.3-782edaa0c651.exe) | 28392202 | df6af08a737bf07b865db62a42915ca2c36fd84fa29e45a7f0d5427bf085c204 |
| [Config-only installer](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.3/VideoProcessorConfigSetup-2.0.0-rc2.3-782edaa0c651.exe) | 18172725 | a5dcf0d69e12645686ca6ea6c2baca7df1d31c49e215f1342fa2d8609b8e2763 |
| [Portable ZIP](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.3/VideoProcessor-2.0.0-rc2.3-782edaa0c651-x64-Portable.zip) | 41824888 | cb3a115c91a42eabcdc15ddf988b5a89809528648c59d08408a5f7f32dd011b9 |
| [Vertex2 EDID](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.3/vertex2-lg-dv30-hdr10bit.bin) | 256 | 9a271cf7e071bf247a1804efda3a62fdc182e161951c1097c40484c210956b01 |
| [Signed updater descriptor](https://github.com/billslack2/videoprocessor/releases/download/2.0-beta-rc2.3/vp-update.json) | 5561 | 340b594b8849e5a43d4a00da458cfcf4d634b48113a08032d64bbdab3a48aecc |

## Qualification

- The clean x64 Release rebuild used MSVC 14.44.35207, Qt 6.8.3 and Inno Setup 6.7.3. All 4,314 native tests passed on the first run. Config passed 142 checks offscreen. The updater shutdown check failed offscreen and passed using native Windows messages.
- Passed 64 installer support, 20 identity, 23 runtime and 8 portable configuration checks. Defender reported no threats for the staged payloads, both installers or ZIP. Draft and public downloads matched the local build. Both packaged updaters verified the signed metadata and payload inventories. The portable ZIP included the source-matched example and no active configuration.
- Disposable QA identities passed 231 lifecycle checks, corrupt-package restoration and 17 ZIP adoption assertions. Full and Config-only upgrades from RC2.2, rollback, re-upgrade and uninstall preserved eight and four operator files respectively. Two fixture prechecks initially stopped before setup. The full test needed the public RC2.2 ZIP manifest hash and the Config test needed the current separate tray identity. Both passed with those fixture inputs corrected. The release run left the main installation alone.
- Controlled 4K Apple TV testing in a separate instrumented build at 23.976 fps and 59.951 Hz fullscreen Independent Flip recovered both consecutive induced holds at their first eligible cuts. A separate late submission remained outstanding. Matched film cadence was tested in simulation. Physical matched-rate playback, playback of the packaged binaries, clean Windows without Visual Studio, production-identity installation and interactive Config Apply and OK remain unverified.

Local build receipts, hashes, first attempts and verification logs are under G:\codex-vp-builds\rc23-782edaa0. Playback evidence is under G:\codex-vp-capture-archive\20261224\cut-trace-1224\shader\workers\recovery-reset\feedback\refined.
