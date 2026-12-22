# madVR NLS revision 2 release evidence

- Repository: `billslack2/videoprocessor`.
- Dedicated remote branch: `madvr`, created from beta `v2.0.13-beta` at `e1a3ec290425aef0c0a9f4ea9bbaa430d048a20c`.
- PR #286 was retargeted to `madvr` and merged at `d8f5deb7e6dd7c0bc3acfeb40040167c6acbeff2`. It retains the last valid madVR source rectangle/aspect across unavailable feedback, clears on renderer graph/raster resets, and adopts new valid bounds immediately.
- Version: `2.0.0-rc1-madvr-nls-2`. Packages identify source `d8f5deb7e6dd` in their filenames.
- Existing release updated: https://github.com/billslack2/videoprocessor/releases/tag/2.0-beta-rc1-madvr-nls . Its original source target `589989931eac3fc9b7171736808f6a41119e2710`, original downloads, and EDID were retained. New revision-2 files were added alongside them.
- The existing `vp-update.json` asset was removed at the user's explicit request. No auto-update descriptor or other JSON/checksum evidence was uploaded. The final GitHub release has seven assets and zero JSON assets. All three new server SHA-256 digests and sizes match the local files.

## Build and validation

- Clean x64 Release build, pinned v143/MSVC `14.44.35207`, matching player, API-388 renderer, Config, discovery DLL and output probe. Source worktree: `E:\codex\videoprocessor\madvr-release-20261205`.
- Config-only packaging used a separate clean worktree at the identical commit, `E:\codex\videoprocessor\madvr-config-package-20261205`, with copied build outputs verified against the genuine same-source build receipt. Its Config/discovery hashes match the full build.
- Final qualification: all 87 focused madVR/runtime-reset tests passed; 64 installer-support checks, 15 identity checks, 23 runtime prerequisite checks, and portable configuration checks passed.
- Final exact-payload isolated installer QA passed 231 checks, including Config startup/private VC runtime loading, repair, uninstall, configuration/state preservation and cleanup of its QA registration. Evidence: `artifacts\e2e-307c6fc2`; log: `artifacts\madvr-nls2-final-installer-e2e.log`.
- Full native suite was intentionally not completed, applying the earlier instruction to skip broad testing for this small madVR test release. The default-environment attempt was stopped after 1,646 completed passes with zero reported failures. This is not a claim that the full suite passed.
- An earlier attempt was cancelled after discovering inherited subtitle experiment flags. All four flags were cleared in the subsequent validation child processes, without changing the user's environment: `VP_SM_CUE_BOUNDARY_TRIAL`, `VP_SUBTITLE_DISPLAYED_RECOVERY`, `VP_SUBTITLE_STROKE_TRIAL`, `VP_SUBTITLE_TOPOLOGY_REUSE`.
- Export and final receipts: `E:\codex\releases\VideoProcessor-madvr-nls-2-d8f5deb7-20261205`; final focused verification: `artifacts\release-verification-a71aea4dba1446af80ea90ce8e269f1c`.
- Windows installers are unsigned. Clean-Windows/interactive Config and live HDMI validation of the reported flashing and shader installation remain unverified. No active deployment was performed.

## Published revision-2 artifacts

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `VideoProcessorSetup-2.0.0-rc1-madvr-nls-2-d8f5deb7e6dd.exe` | 27521234 | `A455CC39E5326B9054F8986C44260A31FBCBBD61CEFA7E113C3C581AA74F6DCF` |
| `VideoProcessor-2.0.0-rc1-madvr-nls-2-d8f5deb7e6dd-x64-Portable.zip` | 38798302 | `55C39C2ADD498BBCE350F138E97AA19D8817292A4B35193FA397A74DBADCED74` |
| `VideoProcessorConfigSetup-2.0.0-rc1-madvr-nls-2-d8f5deb7e6dd.exe` | 18125954 | `430E70F6778B79F3008A1B39BFEDA9448F925B9C2A7853A545030A00753C6385` |

The private export retains package manifests, receipts, original/published GitHub metadata, and hashes. Those evidence files were not added as public release assets. Existing story status was not changed.
