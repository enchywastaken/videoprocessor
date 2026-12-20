# 2.0.19 beta local recovery deployment

On December 20 the x64 Release host and renderer both reported clean source 98a5bec3883bb0b449866dfe97884f5ae9b5e88f. The installed file hashes matched the deployment record. The active configuration hash was unchanged. The automatic profile selection set NLS to off on startup.

The merged build passed 405 focused tests covering observer retries, correction recovery, queue handling, startup, OSD and logs. Full release testing was stopped at the operator's request. Distribution and installer lifecycle checks remain incomplete. No tester package was published.

The first settled reference was 159.844 ms. Startup detected an opportunity to advance but recorded zero attempts before its limit. The observer supplied fresh samples after startup. Live interrupted correction and repeated timeout recovery still need confirmation.
