VERDICT: CONTINUE (triaged 2026-12-03 12:45 UTC).

The release integration remains useful: Netty transport .3 is merged and published, but libp2p PR https://github.com/CodexCoder21Organization/jvm-libp2p/pull/90 remains open at 49c64c68f055b1bc550f36e9823da3e9606437d4 with required bld-build FAILURE. I will identify the actual CI failure and deliver a verified small fix if feasible, otherwise a precise findings document settling the stale readiness claim and the next experiment. Publication, consumer adoption and all merge decisions remain with the orchestrator.

Triage in progress - started 2026-12-03 12:42 UTC.

## Plan
- [completed] Read the full handoff and re-verify every linked PR/ref, recent activity, default-branch equivalents, and publication claims. Record triage within 20 minutes.
- [completed] Deliver one useful independently reviewable piece, or a findings document that settles the remaining question.
- [completed] Record exact evidence, remaining dispatchable work, and replacement handoff if needed.

## Constraints
No handoff CLI, questions, delegation, merge, enqueue, publish, deploy, close, branch deletion, CI rerun/cancellation, or repository-settings changes. Fresh clones only. No full local suite. Follow current work-item build routing.

## Initial observations
OBSERVED: Full saved handoff read, including all December 1 updates. Latest claim is ready PR https://github.com/CodexCoder21Organization/jvm-libp2p/pull/90 at 49c64c68f055b1bc550f36e9823da3e9606437d4, with publication and consumer proofs still pending. Earlier entries are superseded claims, to verify.

## Live triage evidence
OBSERVED via GraphQL and git ls-remote, 2026-12-03 12:43-12:45 UTC:
- https://github.com/CodexCoder21Organization/jvm-libp2p/pull/90 OPEN, non-draft, no merge queue entry; head 49c64c68f055b1bc550f36e9823da3e9606437d4, base develop. Last force-push 2026-12-01T16:23:26Z, last PR update 16:24:13Z, no issue comments. Required branch rule is bld-build. That check FAILED at https://github.com/CodexCoder21Organization/jvm-libp2p/actions/runs/46690589717/job/142796582023. Three same-head gradle checks also FAILED; documentation and javadoc-alias-reversal passed. Remote build checks report success because there is no build.kts; those are not native verification.
- https://github.com/CodexCoder21Organization/netty/pull/7 MERGED 2026-12-01T03:40:30Z at https://github.com/CodexCoder21Organization/netty/commit/b281511e924c5c1370698569b90db8c65c7fe0db; original head a37d934e79100c6e54521dfb2f452e3dbc9cf23c still present, transport-tests SUCCESS. Maintenance branch equals merged commit. Default 4.2 is 3b8fb3edd36fed51545ce1a0ba6c1375a2c13847; the intended release base is maintenance, not default. No comments.
- https://github.com/CodexCoder21Organization/jvm-libp2p/pull/99 MERGED 2026-11-09T10:30:28Z at https://github.com/CodexCoder21Organization/jvm-libp2p/commit/c4e7924aa044ce13896db8530fb1fd7939a715c6, head 4d62af2df82f24dcaa0dbc9827f64c1c9e7cf281; native/documentation checks SUCCESS, no comments. Merge is ancestor of fetched develop.
- https://github.com/CodexCoder21Organization/jvm-libp2p/pull/95 CLOSED, head 8507cbb2b7b68bbb53ff7c77bb9fa7ea2b21a173, old checks FAILURE. Last comment/close 2026-12-01T02:54:35Z: https://github.com/CodexCoder21Organization/jvm-libp2p/pull/95#issuecomment-7299120133 explains supersession by the merged ownership fix.
- https://github.com/CodexCoder21Organization/jvm-libp2p/pull/101 CLOSED, head 33ffe70100c600325d2f258bd4ead63e7de6dd92, checks SUCCESS. Last comment 2026-11-09T10:30:47Z: https://github.com/CodexCoder21Organization/jvm-libp2p/pull/101#issuecomment-6737790913 explains supersession.
- https://github.com/CodexCoder21Organization/jvm-libp2p/pull/110 MERGED 2026-12-01T14:21:42Z at https://github.com/CodexCoder21Organization/jvm-libp2p/commit/b6e0609a0831c638c9791bbe47c265d9fd3cb5c5, head 62a0683a3c40e172e179b8a6bd52114ce74307dd; checks SUCCESS, no comments. Only release record, not equivalent framing/integration.
- Upstream references https://github.com/netty/netty-tcnative/pull/975, https://github.com/netty/netty-tcnative/pull/976 and https://github.com/netty/netty-tcnative/pull/977 remain MERGED April 22-23. Heads respectively 5257423c99d6a3e271e86044619d3a780ec19bd5, 7fb6b5c666f61fc8e149bf9495cf1706a3f94fd9, 7a3d38064b591779507220117b6f6dbac6fd1931. Build checks successful; 975 has a cancelled analysis check. No comments or recent activity.
- New default develop 14cba3b9223f3873b6cd135bf3ac7af9137da120 contains https://github.com/CodexCoder21Organization/jvm-libp2p/pull/111 merged 2026-12-02T00:57:22Z, fixing success-only HostTestJava cleanup. This contradicts the handoff remaining-work claim: that requirement has now landed. The framing and .3/.77 pins have NOT landed.
- No linked release PR has activity within the last three hours. All linked source/evidence heads match the latest snapshot except the old UrlResolver evidence ref: its current dc7dae2ae0682e9adaa5394312c0cf30e7236f8f is an October 28 follow-on evidence commit, not recent work. No collision. GitHub reports pushedDate=null for these commits; exact last branch push is available only for PR90 force-push, not invented from commit dates.

## Remote refs
| Repository / branch | Remote head |
| --- | --- |
| jvm-libp2p wip/NETTY-libp2p42 | 49c64c68f055b1bc550f36e9823da3e9606437d4 |
| jvm-libp2p wip/q047-ping-framing-20261201 | 49c64c68f055b1bc550f36e9823da3e9606437d4 |
| jvm-libp2p wip/q047-snapshot55-checkpoint-20261201 | 9e8215d249d14ccde75c3d186531a2af591eddd5 |
| netty wip/NETTY-combined-auto-read | a37d934e79100c6e54521dfb2f452e3dbc9cf23c |
| netty wip/q047-netty-libp2p-release-evidence-20261201 | f0acd20ea84ca7138347bd39e81b7c5d33607bfa |
| UrlResolver wip/NETTY-consumer-check | d1b3e91ff5e404f06b8608328857c9c756f9d663 |
| UrlResolver wip/NETTY-evidence | dc7dae2ae0682e9adaa5394312c0cf30e7236f8f |

OBSERVED: Downloaded transport .3 JAR/POM return HTTP 200 and match saved hashes exactly: JAR ba092eca352f5956bc3582f6fb8eec81139a33f73e0381157a7323e1c4d859b5 (558773 bytes), POM 4b8fc6fb4f39b2eeba1e27ea3a53fc1b6aa1f2f01dd05a421386e18c4101d83b (3517 bytes). Snapshot-55 JAR/POM each return HTTP 404. No artifact was published here.

## Obstacles
OBSERVED: Shared REST quota is exhausted until 12:48:16 UTC; repository reads use GraphQL and git. Required-job logs need REST, so source/evidence analysis proceeds meanwhile. rg is unavailable; standard find/grep are used. No auto-merging challenge-report command was run because this item forbids merges.

## 2026-12-03 12:49 UTC: required CI failure identified
OBSERVED: Required job log downloaded after REST reset. The runner records exactly QuicServerTestJava.tlsAndQuicInSameHostPing and QuicServerTestJava.pingJava failing with TimeoutException; 1,758 total cases, 2 failed, 2 existing skipped. Native log lines 1004-1016 identify them. No CI rerun was made.
OBSERVED: Existing pingJava registers new Ping() (32-byte configured responder) and opens new Ping(500) from the caller. Both use the same protocol ID. PR90 installs FixedLengthFrameDecoder(pingSize) on BOTH roles. The responder therefore delivers/echoes only 15*32=480 bytes and retains the final 20; the initiator waits for its full 500-byte reply. This path was absent from the claimed 155-case targeted suite.
Mechanism to fix: the responder applies its own configured request length to a peer byte stream even though that length is neither negotiated nor a prerequisite for echo. Evidence: the exact unchanged 500-byte existing QUIC tests are the required CI failures, and the named decoder installation explains the exact missing 20 bytes. Next proof: a public TCP/TLS/Yamux mismatch-size regression with an assertion failure before correction, then the same case green and reverted red.
OBSERVED: Local load 11.57 (<60). This is a Gradle repository with no scripts/test.bash or remote buildtest route; use its documented targeted native Gradle command, bounded to 20 minutes, one test JVM at a time. No full suite here. An initial rebase stopped on missing local git identity; after setting the prescribed identity it was aborted and cleanly rerun. Source remains semantically unchanged, now based on current develop in a private local branch.

## Invariant table before code changes
| Resource/contract | Creator/owner/closer | Terminal/caller/reentry behavior | Public proof |
| --- | --- | --- | --- |
| Initiator reply framing | Initiator configures one decoder per stream; Netty owns cumulation and closes it with the stream | Each request expects its captured size; split/coalesced replies preserve bytes; partial close fails pending request, sibling survives | Existing PingStreamFramingTest split/combined/size/partial-close cases |
| Responder byte stream | Peer sends arbitrary ordered bytes; adapter borrows/releases callback input; responder retains each write | Responder config affects locally initiated requests only; response must echo every byte regardless of its own size; closure releases pending writes | Add different-sized caller/responder TCP/TLS/Yamux cases; unchanged QUIC 500-byte cases |
| Pending-write fixture | Test owns explicit held promise and any aggregation needed for a whole-message ownership scenario | Next complete request callback returns before releasing old promise; close fails held promise; original retain-removal control must remain red | Existing ten-repetition pending-write test with unchanged payload, counts, waits and assertions; rerun retain control |
| Host cleanup | Hosts owned by individual test; finally closes both | Assertion failure and child close do not leave listener/worker resources | Existing finally cleanup and already-merged HostTestJava cleanup |

## 2026-12-03 12:53 UTC: durable evidence checkpoint
OBSERVED: Independently parsed archived run-3 XML rather than trusting summary.json: 43 classes, 155 cases, zero failures/errors/skips/retry records. Controls exactly match claimed counts: fragment baseline 10/10 red; framing-only gate 10/20 red; focused fix 32/32 green; retain removed 10/10 red; framing removed 24/26 red; scheduler cleanup removed 2/6 red. These are historical local results, not fresh passing verification.
OBSERVED: Downloaded required-run native XML confirms QuicServerTestJava has 8 cases, 2 failures, 1 existing skip; exact failure stacks are archived alongside the full job log. Native suite has 1,758 cases per job log. The report archive includes 27 additional tool/scheduler cases, bringing all modules together to 1,785, with the same two failures and skips.
OBSERVED: Read Code Review Red Flags and Engineering Philosophy in full from supplied docrepo, plus Testing Architecture before drafting the new test. The relevant review principles are Silent Contract Changes, Weakening an Existing Test, public API coverage, hermetic dependencies and variable-size input coverage.
INFERRED: Correction should frame replies only on initiating streams; an echo responder cannot infer a caller's custom request size from its own configuration. The pending-write test must explicitly supply its own whole-message aggregation if its held-promise scenario needs that shape; original assertions and retain-removal sensitivity must be preserved. No implementation edit has been made yet. A six-pair real TCP/TLS/Yamux test has been drafted outside the checkout while the untouched existing QUIC test builds.
Evidence checkpoint: https://github.com/CodexCoder21Organization/netty/tree/wip/J91-release-evidence (evidence only, no PR).

## 2026-12-03 12:56 UTC
OBSERVED: Current develop's required native check is SUCCESS: https://github.com/CodexCoder21Organization/jvm-libp2p/actions/runs/46783246477/job/143126574812 (the separate publish job failed; not a native-build failure). PR90 still has the unchanged recorded head, no review/comment activity and no merge-queue entry.
OBSERVED: Production trace is Host/newStream or Session.createStream -> multistream selection -> ProtocolHandler.initChannel -> PingProtocol.initProtocolStream -> PingResponder.onMessage. The proposed correction is in the owning protocol, not QUIC/TLS or a consumer. The adapter remains SimpleChannelInboundHandler and still releases its borrowed callback reference; responder write retain must remain.
OBSERVED: No source implementation or existing test has been edited. The single targeted local run has reached compileKotlin; its original 20-minute hard deadline remains. No full suite or hosted run has been started.

## 2026-12-03 13:04 UTC: outcome and limit of proof
OBSERVED: The one local targeted run exited 1 during :libp2p:compileKotlin, before any test record. Exact message: "Gradle build daemon disappeared unexpectedly (it may have been killed or may have crashed)". Wrapper PID 519038 and daemon PID 519106 have both exited. The captured thread dump shows compiler lowering work, not a test failure. No stack trace for the daemon exit was emitted; complete wrapper/daemon logs and a prior thread dump are saved remotely. A shared cgroup has oom_kill=1 but no before measurement, so that counter does NOT establish this daemon's exit cause. No heap, timeout, workload or JVM option was increased, and no unchanged build was retried.
OBSERVED: tlsAndQuicInSameHostPing fails on its TCP/TLS phase at line 329, before its QUIC phase. pingJava fails on its QUIC phase at line 100. Thus the regression crosses both public transport paths and is not isolated to the QUIC backend. The class's system-out shows both streams/controllers constructed successfully and no first ping completion.
INFERRED (source-supported, not fresh wire-byte instrumentation): A 500-byte request meets a 32-byte responder decoder, producing 480 echoed bytes and 20 held bytes, while the initiating decoder waits for 500. The changed unconditional decoder in Ping.kt lines 48-50 explains both failed paths. An isolated red/green/revert run is still required before adopting any fix.
DELIVERED: A findings document settles the open readiness question: the saved handoff's "PR_READY" claim is refuted by the runner's own per-test XML. Existing 155/155 evidence is genuine but misses different caller/responder sizes. Netty .3 publication is verified; HostTestJava cleanup is already merged; the original native buffer release remains fixed on develop. No speculative implementation was adopted.
The proposed six-pair public TCP/TLS/Yamux regression is preserved as proposed-responder-regression.patch on the evidence branch. It is a draft, has NOT compiled or run, and is not a verified regression test. It was removed from the source checkout after preservation. No existing test, assertion, production source, PR branch or PR description was changed. This session's delivered piece is the evidence-backed findings document, which the brief explicitly allows. No hosted checks were started and no CI run was cancelled, retried or waited on.

## Dedicated coverage/code review of the finding
Read in full: Code Review Red Flags, Engineering Philosophy, Testing Architecture (supplied docrepo). Read the full Ping.kt, ProtocolHandler.kt, ProtocolMessageHandler.kt and its adapter, pending-write and framing tests; read both failing existing test bodies and their complete failure stacks. This is a review of the diagnostic result, not approval of an unimplemented fix.
- Silent Contract Changes: README newly requires matching endpoint sizes, but unchanged public TCP and QUIC tests deliberately pair Ping() with Ping(500). That unmerged sentence cannot replace the established tested behavior. Requiring matching sizes would mean weakening/changing existing tests and is not recommended.
- Weakening an Existing Test: Do not change either 1,000-ping QUIC/TCP loop, its 1-second waits or assertions. A correction should preserve the pending-write fixture's retain-removal sensitivity; if test-owned whole-message aggregation is needed to hold one reply promise, preserve every assertion and prove the retain control again.
- A Dearth of Test Coverage / Variable-Size Data: All proposed caller/responder pairs differ, including 31/32/33 boundaries and a >200 KiB payload. Existing matching-size split/combined replies, partial-close/sibling, lifetime and scheduler cases remain required neighbors. No new map, queue, scheduler or persisted state is proposed.
- Public API / Hermetic Tests: Proposed tests create real loopback TCP/TLS/Yamux hosts, port 0, use Ping controllers, and stop both hosts in finally. No mocks, reflection, internal visibility change or shared network service is involved. They still need compilation and actual assertion-red proof.

## Request-item accounting
- Read saved handoff in full: DONE.
- Live PR/branch/check/activity and default-branch verification: DONE; tables and links above. No collision.
- Triage within 20 minutes: DONE; CONTINUE written at 12:45 UTC after 12:42 start.
- Small deliverable: DONE, findings/evidence document refuting release readiness and identifying the omitted size contract. No implementation fix is claimed.
- Existing HostTestJava cleanup requirement: REFUTED as remaining work by merged https://github.com/CodexCoder21Organization/jvm-libp2p/pull/111.
- Publication / consumer adoption / approvals: REMAINING under the brief's permitted one-piece scope; no action authorized here.
- Replacement handoff: being written to the specified local files for orchestrator application; no handoff CLI used.

## FINAL
Verdict: CONTINUE. Session deliverable complete: evidence-backed findings refute the saved PR_READY claim and identify the missing different-size Ping case. The handoff itself remains open; no fix, merge or release readiness is claimed.

Delivered:
- Evidence branch https://github.com/CodexCoder21Organization/netty/tree/wip/J91-release-evidence at 4a3547151ff26c975287c34e295ffd85fc026dfb, confirmed by git ls-remote. No PR and no CI run on this evidence-only branch. It contains the runner XML/full log/census, re-counted historical controls, compilation-exit logs/thread dump, complete diagnostic findings and the proposed regression patch (not compiled/run).
- Existing release https://github.com/CodexCoder21Organization/jvm-libp2p/pull/90 remains OPEN at 49c64c68f055b1bc550f36e9823da3e9606437d4, required bld-build FAILURE: https://github.com/CodexCoder21Organization/jvm-libp2p/actions/runs/46690589717/job/142796582023 . This PR was not updated.
- Complete ASCII replacement handoff: J91-handoff-new.md; title/summary: J91-handoff-title.txt, both in the requested output directory. Original Design decisions in force carried forward verbatim. The orchestrator applies them; no hf/handoff-cli command was run.

Verified and method:
- All handoff-linked PRs/refs and last available activity through GraphQL plus git ls-remote; fetched develop and checked merged ownership-fix ancestry. No recent collision.
- Required runner per-test XML, not summary alone: precisely the TCP/TLS-phase and QUIC 500-byte Ping failures; all other native cases passed. Historical 155-case and three-control claims independently parsed from XML.
- Fresh Netty .3 downloads match both recorded SHA-256 hashes and sizes; proposed libp2p snapshot-55 JAR/POM remain 404.
- HostTestJava cleanup is already merged through https://github.com/CodexCoder21Organization/jvm-libp2p/pull/111; current develop's required native check is green.
- One targeted local run stopped in Kotlin compilation with daemon disappearance before any test record. It is NOT a red reproduction or a green validation. No new test was executed, no fix was made, and no CI was started/waited on.

Every existing-test edit: NONE. No assertion, timeout, iteration, workload or resource allocation was changed. The new test draft was removed from the source checkout and retained only as an explicitly unverified evidence patch.

Obstacles: initial shared REST exhaustion (used GraphQL/git until reset); rg absent (used find/grep); local git identity missing (set it and restarted the rebase cleanly); Gradle daemon disappeared while compiling (recorded complete logs/dump without claiming an unproved exit cause). No retries, timeout/heap increases or auto-merging challenge report. Source checkout and evidence checkout are clean; private build outputs removed; recorded processes 519038/519106 and all tool sessions have exited. No timers or delegates were started.

Remaining dispatchable work:
1. Run the proposed public mismatch-size regression to an actual assertion-red per-test record on the release source, including the unchanged two existing 1,000-ping paths. Use the current work item's routing; the first local build produced no test record.
2. Correct responder size dependence while preserving initiator framing and write retention; prove green and reverted red. Preserve the split/held-write scenarios and rerun the original retain-removal control if either fixture changes. Finish adjacent regressions and independent reviews, then update the release PR and start its required check.
3. Orchestrator: review the resulting PR/CI and make the merge decision. Do not approve the current failed head based on the old 155-case census, and do not require matching endpoint sizes by changing existing tests.
4. After approved merge, orchestrator-authorized publication under a still-unused coordinate, then fresh consumer mediation/bootstrap proof and consumer pin PRs. Refresh the obsolete snapshot-42 publishing script first. No deployment is required.

Orchestrator decisions: accept this diagnostic finding as the delivered small piece and dispatch the listed test/fix experiment. There is no product-contract question that needs owner clarification; preserve the existing tested ability for a default responder to echo custom-size caller requests. Do not close the handoff as complete.
