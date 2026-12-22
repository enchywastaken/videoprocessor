# VP-0241: Automatically recover a stalled renderer restart after HDMI resync

## Status

Backlog

## Incident

Starting Ben-Hur on November 30, 2026 produced a 52.32-second gap between successful frame submissions in trial ae273487. Times are local Eastern time. Evidence is in the subtitle-mismatch-trace-ae273487 trial's logs/vp.log, process 16928.

- 10:21:19: the last submission preceded teardown. Generation 7 detached and queued retirement token 7.
- 10:21:21: Blackmagic reported an HDMI format change and requested a complete restart.
- 10:22:03: a further restart request, consistent with the viewer's manual click, was coalesced while retirement remained pending.
- 10:22:11: the old renderer logged swapchain/resource release and retirement completion. The replacement started and submitted frames that second.

The trace locates the delay within the handoff. The blocking operation and whether the manual click affected recovery remain unknown. Compare VP-0134 for handoff ownership and display restoration.

## Required behavior

Identify the stalled phase and fix its cause. Add an automatic guard that tracks progress of an outstanding restart independently of the retiring renderer. Give each phase a documented deadline based on measured healthy handoffs and an explicit end-to-end recovery bound. When progress stalls, reconcile actual completion or take a bounded safe recovery action that can make progress even if the original completion notification never arrives. Reposting a restart behind the same pending token cannot recover that state.

Keep exactly one display owner. Coalesce repeated restart requests, reject stale completions, preserve the latest intended settings and restore display state safely. Distinguish missing input from a stuck handoff. Bound retries and surface a specific failure if the device cannot recover. Keep the guard off the per-frame critical path.

## Acceptance and verification

- Instrument teardown milestones with monotonic elapsed times, generation/token, signal availability, guard action and outcome. Link the last pre-transition submission to the first fresh frame presented after recovery.
- Reproduce a delayed teardown and a lost completion notification separately. With valid input restored, both must resume advancing current-source frames automatically inside the documented recovery bound, with no manual Restart. Record deadline, observed recovery time and first fresh presentation.
- Exercise a completion arriving after the guard fires, a simultaneous manual Restart, repeated HDMI changes, prolonged signal loss and device failure. Verify single ownership, bounded retries and successful return when input becomes usable.
- Compare healthy format transitions and steady playback with the guard enabled. Verify ordinary handoffs avoid spurious recovery and preserve presentation cadence. Repeat the Ben-Hur source transition on Blackmagic hardware and report the longest interruption.
