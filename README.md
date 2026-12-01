# Combined Netty/libp2p release evidence

Handoff: url://handoff/handoffs/hf-2026-10-28-resolve-the-largeping-buffer-failure-before-approving-the-combined-netty-libp2p-release

Netty transport .3 is published from merged maintenance commit b281511e924c5c1370698569b90db8c65c7fe0db. The downloaded main JAR and POM match local bytes exactly; hashes and URLs are in netty-publication.json. Its named suites passed 25/25 first attempts with no failure/error/skip/retry.

Libp2p preparation is incomplete. Release source 41f3064dc06b706013d366c1d557d40caaf590b1 uses unused snapshot-55, transport .3, and upstream tcnative .77. Source checkpoint: https://github.com/CodexCoder21Organization/jvm-libp2p/tree/wip/q047-snapshot55-checkpoint-20261201 . No libp2p publication or deploy occurred.

The .76 ARM64 native artifact has an APR read/write-lock stub returning 70023 (APR_ENOTIMPL). Unchanged develop edfd674c3809ad36afdfcdac33ea7c97b2bfab10 and the release both fail HostTestJava.largePing at SSL_CTX creation with stale OS error No such file. Existing upstream 2.0.77 fixes cross-compiled lock detection: https://github.com/netty/netty-tcnative/commit/29ca2945144dfae99b5fb913c9b44a3c933d5cc6 . Native disassembly is included. With .77, HostTestJava.largePing passes 1/1 first attempt on release head 41f3064d. The wider named run passes 125/126, with LargeTlsPingPendingWriteTest repetition 7 timing out. All testcase records are preserved; no retries are hidden.

The split-request experiment at 9e8215d249d14ccde75c3d186531a2af591eddd5 is reliably red: 10/10 repetitions fail on a ping timeout. It splits the first 200 KiB request into two real 100 KiB Yamux wire DATA frames, preserving all original assertions, pings, repetitions and waits. That experimental test edit is only on the checkpoint branch. It has not been adopted as a fixed regression and is not ready to merge.

Next: isolate a public fragmented Ping scenario without the held-reply fixture, then fix the owning library behavior test-first. PingInitiator matches each delivered buffer against a full-request hash and installs no framing decoder; the fixture also counts whole-sized Yamux frames rather than complete application requests. Discriminate these mechanisms before changing either. Any fixture correction must retain the original ownership guard and fail with the Ping retain repair removed. No guessed protocol or gate fix has been made.

The release guide corrects unused-version HTTP status 404 and publisher 0.0.6. No interface, fixture shared with other tests, persisted shape, test timeout or stress count was changed. No full native suite or Android SDK run is claimed locally. Spotless/Detekt and 93 non-TLS cases passed before the native pin, and the .77 named run retained those passing cases.

XML retains complete failure stacks and suite/test attributes; ambient JVM properties and successful console output were removed. Binary build artifacts are intentionally omitted.
