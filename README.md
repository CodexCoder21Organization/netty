# Combined Netty/libp2p release evidence

Handoff: url://handoff/handoffs/hf-2026-10-28-resolve-the-largeping-buffer-failure-before-approving-the-combined-netty-libp2p-release

Netty was built from the merged maintenance commit b281511e924c5c1370698569b90db8c65c7fe0db. The three named suites passed 25/25 first attempts without errors, failures, skips or retries. XML preserves suite/test results; ambient JVM properties and successful test console output were removed. Local SHA-256 values are in netty-local-build.json.

Command: `jvm-run.sh ./mvnw -B -ntp -pl transport -am -Dtest=DefaultChannelPipelineAutoReadTest,NioShutdownReentryTest,NioEventLoopTest -Dsurefire.failIfNoSpecifiedTests=false package`

Netty publication completed and both downloaded files match the local build byte for byte; exact URLs, SHA-256 values and source commit are in netty-publication.json. Publisher 0.0.6 used the HTTP API after both version URLs returned 404. Libp2p validation is still in progress, so the overall handoff remains open.
