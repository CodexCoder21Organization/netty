# Combined Netty/libp2p release evidence

Handoff: url://handoff/handoffs/hf-2026-10-28-resolve-the-largeping-buffer-failure-before-approving-the-combined-netty-libp2p-release

Netty was built from the merged maintenance commit b281511e924c5c1370698569b90db8c65c7fe0db. The three named suites passed 25/25 first attempts without errors, failures, skips or retries. XML preserves suite/test results; ambient JVM properties and successful test console output were removed. Local SHA-256 values are in netty-local-build.json.

Command: `jvm-run.sh ./mvnw -B -ntp -pl transport -am -Dtest=DefaultChannelPipelineAutoReadTest,NioShutdownReentryTest,NioEventLoopTest -Dsurefire.failIfNoSpecifiedTests=false package`

Netty publication completed and both downloaded files match the local build byte for byte; exact URLs, SHA-256 values and source commit are in netty-publication.json. Publisher 0.0.6 used the HTTP API after both version URLs returned 404. Libp2p validation is still in progress, so the overall handoff remains open.

## Libp2p partial validation

Prepared source: a4c1bcff220be846de4bbce129f8f692d842138e, rebased on develop edfd674c3809ad36afdfcdac33ea7c97b2bfab10. Source checkpoint: https://github.com/CodexCoder21Organization/jvm-libp2p/tree/wip/q047-snapshot55-checkpoint-20261201 . No libp2p artifact has been published.

HostTestJava.largePing failed its first attempt during native OpenSSL context creation: SSLException `failed to create an SSL_CTX`, caused by Exception `No such file or directory` in tcnative SSLContext.make. This occurs before ping data. The testcase XML preserves the full failure stack. No provider, test, timeout or iteration was changed. A baseline comparison is in progress; no attribution to the transport update is claimed yet.

Independent named protocol-retention, mux-pause and transport-shutdown cases passed 93/93 first attempts across 30 classes, with zero errors/failures/skips/retries. Spotless and Detekt passed. These passing cases do not clear the TLS failure.

The main jar and generated publication POM built successfully; libp2p-build.json records the POM contract and hash. Binary build outputs are intentionally omitted. Current POM is snapshot-55 with transport .3. Other direct Netty pins match develop. No full suite or Android build is claimed locally.
