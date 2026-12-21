# Requirement traceability

**Version boundary:** the original proposals and execution references below are
pinned to 0.3.2. The [0.3.3 release review](release-review-0.3.3.md) and its delta
ledger supersede them where source negotiation, repair budgets, coordinated
sending, hybrid controls or receive-generation routing changed. Historical
passed tests are not new 0.3.3 evidence.


All Robotweax paths below are relative to the immutable
[0.3.2 source](https://github.com/Robotweax/srt/tree/235cbdb6c0b0d1950b3e74d623ffc21108bf3ef1).
“Reported” means recorded by that release, not rerun for this repository.

| ID | Feature / base-draft location | Implementation authority | Draft action | Evidence / gap |
|---|---|---|---|---|
| BASE-01 | HSv5 flags, section 3.2.1.1 | docs/control-profile.md | Resolve base MUST-set REXMITFLG versus Control omission | Explicit profile exception or implementation change undecided |
| BASE-02 | TSBPD, drift and RTT, sections 4.5, 4.7, 4.10 | docs/release-notes-0.3.2.md; docs/live-timing.md | Distinguish initialized RTT from valid measurement | Reported timing regressions; extract exact cases |
| BASE-03 | Drop/recovery, sections 4.6, 4.8 | docs/sender-drop-semantics.md; docs/protocol-edge-cases.md | Reconcile first-transmission deadline, ACK validation and rollover | Clause-by-clause audit pending |
| AEAD-01 | Encryption, sections 3.2.2 and 6; newer working copy | docs/aes-gcm-contract.md; compat/robotweax-0.2-aead-fixtures.json | Freeze negotiation, IV/AAD, tag, retransmission and lifetime | Six initial DATA/KM calculations independently matched; post-rotation DATA and full GCM base text remain open |
| GROUP-01 | Group membership, section 3.2.1.4 | docs/connection-groups.md | Specify Broadcast/Backup sequence, clocks, join/failover and deduplication | Per-topology evidence must be extracted |
| MC-01 | Reserved group type 4 | include/robotweax/srt/connection_group.hpp; src/connection_group.cpp | Document 60-byte dispatch record and validation | Pinned codec vectors and native admission evidence available; independent peer absent |
| MC-02 | New dispatch transport | docs/connection-groups.md | Admission, group destination ID, feedback and repair | Reported lifecycle, epoll and media tests; independent peer absent |
| MC-03 | Group encryption | docs/encryption.md | Positional shared keys, late joins, wrap and receiver-free progression | Reported CTR/GCM tests; no sender identity or leave revocation |
| MC-04 | Congestion and deployment | docs/multicast-media.md | Aggregate repair budget, heterogeneous receivers, network qualification | Per-member cap exists; aggregate policy and physical fan-out unresolved |
| AUTH-01 | Session authentication v2 | docs/session-authentication.md; include/robotweax/srt/session_authentication.hpp | Specify 0x7f10 negotiation, proofs, counters and parity | Existing primitive/provider tests; independent crypto review absent |
| AUTH-02 | ACP1 versions 3–6 | docs/experimental-acp1.md | Separate experimental envelope and topology binding specification | Reported Python vector/tamper/replay tests; review outstanding |
| PROFILE-01 | Control delivery | docs/control-profile.md | Specify control-v1, FileCC, ordered delivery and no TTL | No application execution/exactly-once guarantee |
| PROFILE-02 | Sensor delivery | docs/packet-filter.md | Specify fec-sensor-v1, FEC-only samples and bounded gap retirement | Lossy delivery; not a reliable command channel |
| EXT-01 | Path identity 0x7f11 | docs/group-path-identifiers.md | Encoding, bilateral admission and member lifecycle | Labels are not authorization |
| EXT-02 | Standby RTT 0x7f12 | docs/standby-rtt-foundation.md | Distinct handshake/runtime namespaces, request/echo and budgets | Correlation is not authentication or DATA health |
| EXT-03 | Identity 0x7f13 | docs/implementation-identity.md | Optional disclosure, unknown records, collision handling | Provisional number; independent implementer feedback pending |
| REC-01 | ARQ-first/tail probes, sections 4.8 and 5 | docs/arq-first-fec.md; docs/socket-options.md | Optional sender algorithm, pacing and cold-start limits | Reported measured-RTT UDP tests; no general deadline/bandwidth claim |
| EXP-01 | Compiled controllers and filters | docs/experimental-controllers.md; docs/experimental-filters.md | Specify selected named wire algorithms only if promoted | Private provider API is out of scope |

Multicast/authentication rows now have selected pinned execution evidence.
Map the remaining base/profile/ancillary rows to exact test names and immutable
artifacts before extending conformance claims.
Missing evidence remains missing; a passing same-code peer pair is not a second
independent implementation.

## Detailed local follow-up

The original [source audit](source-audit-2026-11-06.md) is historical; the current [claim ledger](../audit/source-map.json) verifies 36 source claims and associated test evidence. The [validation record](local-audit-validation.md) distinguishes evidence checks from protocol test execution. Broader base-protocol and ancillary-extension rows above remain planned work.

The [baseline comparison](baseline-comparison.md) covers all numbered sections
of the submitted text and maps the supplemental source by heading and line.
Its editorial dispositions complement, rather than replace, this feature map.

## 0.3.4 release delta

The [release review](release-review-0.3.4.md) and [source ledger](../audit/release-0.3.4.json)
extend the identifier, profile-combination and conformance work. Review CONFIG
0x7f19 (NPD) and CONFIG 0x7f16 (peer authentication) in the handshake namespace.
Independent vectors should cover exact NPD echo and restored payloads, plus the
pinned-key transcript and the transition from identity proof to completed KM.
Independent cryptographic review remains open.

## 0.3.5 release delta

The [release review](release-review-0.3.5.md) maps the receive-loop recheck to
base sections 3.2.5 and 4.8.2 and the pacing changes to sections 5.1 and 5.2.1.
The multicast and NPD drafts describe the observable effects within their own
profiles. All four drafts cite the tagged 0.3.5 source.

## 0.3.6 and 0.3.7 release delta

EXT-02 and EXT-03 now have supported opt-in Robotweax profiles. MC-03 adds member-local evidence for CTR key selection. The authentication draft records the M3 wait and the NPD draft records the terminal-loss qualification boundary. The [release review](release-review-0.3.7.md) maps HSv5 setup, directional KM, per-path acknowledgement and Live pacing to the base specification.

## Robotweax Transport 0.4.0

The authentication draft adds AG1 group admission and records the ACP1 transcript change. The NPD draft reflects ACP1 coverage. The multicast and hybrid drafts record egress loss and overlap recovery behavior. See the [release review](release-review-0.4.0.md).

## Robotweax Transport 0.5.0

The authentication draft maps the five PEERAUTH flag values, passwordless key derivation, GROUP_BOUND admission and group rotation limits to tagged source. The private AG1 section retains its distinct identifier and lifetime rules. See the [release review](release-review-0.5.0.md).

## Robotweax Transport 1.0.1

The authentication draft adds PEERAUTH v2-KEM suite selection, bounded handshake slices, publication conditions and the ACP1 v2 runtime identifiers. The NPD draft distinguishes service selection from negotiated null deletion. See the [release review](release-review-1.0.1.md).
