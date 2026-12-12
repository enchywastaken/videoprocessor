# VP-0243 Investigate madVR CBuffered startup continuity and repeatable video delay

## Status

Backlog

Requested December 12, 2026. Investigation deferred by the viewer. No implementation or change to the madVR path is authorized by this story. The next step, when scheduled, is to collect matched startup and recovery traces on the existing DirectShow path.

## User story

I set audio delay separately. With the same input mode, display and queue profile I want madVR playback to start smoothly and return to the same video delay after a restart, stall or HDMI resync. I should be able to set the audio offset once for that mode.

## Question and scope

The viewer reports interruptions and stutter during startup. Determine whether the initial prime, a second reset, downstream consumption during fill, or a later queue correction in CBufferedLiveSourceVideoOutputPin explains the interruptions or persistent delay changes. Treat each as a hypothesis. Identify any independent graph, display or renderer stalls.

Trace raw capture, conversion, converted FIFO, in-flight DirectShow delivery, segment and prime epochs, time stamps, first visible output, delayed reset triggers and subsequent recovery. Separate VP-owned depth from madVR render/present occupancy. Record what is measurable when downstream timings are unavailable. Compare the same asymmetric profiles with their actual madVR presentation settings, including present in advance. Keep the existing capture clock and rational timestamp policy as controls.

## Evidence and decision

- Pin the build, driver, display mode, queue and madVR settings. Repeat at least five cold and warm starts per tested mode, then repeat renderer restart, recovery from a real stall and HDMI loss/reacquisition. Include matched 23.976 and 59.94 Hz live HDMI and return to the original mode.
- Keep the first five seconds as a separate transition trace. Mark initial acquisition, first delivery, first advancing picture, each flush, reset and refill, and time to stable delay. Identify visible holds, missing or duplicated source IDs, failed or blocked deliveries and stale epochs. Distinguish the unavoidable signal outage from interruptions after playback resumes.
- Compare equal settled windows beginning at least five seconds after live video resumes. Report depth before and after delivery, age and spread in frames and milliseconds, maximum critical-path time, actual displayed intervals where available and drift over a sustained run. Measure audio offset externally if possible. Label proxies and missing evidence.
- Quantify repeatability and explain any persistent whole-frame shift with unchanged settings. Recommend a bounded approach or document why the existing behavior is preferable. Specify a repeatable pass criterion for the separate implementation decision. Do not mask stalls with larger queues, extra waits, artificial pacing, silent drops, replay or audio adjustment.
- Deliver reproducible traces, a causal timeline and a proposed comparison plan. No production edits, deployment, new defaults or automatic resets in this investigation.

## Related records

Consult VP-0061 for in-place reset stalls, VP-0084 for total queue bounds and VP-0148 for queue construction and handoff telemetry. This investigation covers the interruption after initial output and the repeatability of delay across otherwise identical starts. Those existing stories retain their own acceptance criteria.
