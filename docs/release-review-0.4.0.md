# Robotweax Transport 0.4.0 protocol review

Reviewed 9 December 2026 against Robotweax SRT 0.3.7 and the [submitted SRT protocol draft](https://datatracker.ietf.org/doc/html/draft-sharabayko-srt-01). Robotweax Transport is the new product name. SRT is a trademark of Haivision. Compatibility with Haivision SRT is the project's continuing objective. Optional profiles require peers that implement their exchanges. The product still advertises the literal name `Robotweax SRT` when implementation identity is enabled. Historical names, draft identifiers, wire labels and API symbols retain their original spelling. [Tagged release notes](https://github.com/Robotweax/transport/blob/31c0293bb99a0a25e6ff5ee3a71ed259913b56ab/docs/release-notes-0.4.0.md).

## Changes relevant to the base protocol

| Area | Behavior observed in the release |
|---|---|
| HSv5 setup | The listener selects the lesser MSS and preserves the negotiated values through authenticated AGREEMENT. Zero-ID CONCLUSION requests are dropped. Response replay on an admitted route requires the original initial sequence number. Rendezvous cookies use a secret while retaining the existing encoding. Authenticated Caller setup requires the learned cookie. |
| Timing and loss | Disabling local TSBPD receive still permits timestamped sending. The drift estimator filters transient dispatch delay. Receivers split long NAK lists to fit the negotiated MSS and repeat an outstanding Full ACK when the usable flow window may be spent. File stream mode ends the connection if DROPREQ would leave missing bytes. |
| Crypto and close | An encrypted receive-only endpoint can defer its directional KMREQ until sender intent or the first queued send. New directional keys still require confirmation. On close, a pending final ACK precedes SHUTDOWN. Live linger can allow time for peer playout within its deadline. |
| Recovery | Backup replacement starts at the oldest retained unacknowledged message. Following a rejected FEC reconstruction, other reconstructions can proceed while the connection remains open. On-request ARQ permits loss feedback for failed recovery. |
| Path MTU | Don't-Fragment settings and MTU statistics are local. An oversize UDP send refusal counts as loss. The RTP bridge option validates application framing. These changes introduce no SRT handshake extension. |
| Application compatibility | The shared-library ABI advances to 0.4 and applications must rebuild. The reported SRT API version remains 1.5.7. Callback, epoll, short-read and close behavior changed to more closely match Haivision. |

## Authentication and the four working drafts

The authentication draft adds the private, default-off AG1 profile for authenticated Backup members and records the distinction between peer proof and group admission. A receiver can deliver media only after application commit. The profile uses a fixed per-member key lifetime and leaves ordinary transport controls unauthenticated. Upstream describes synthetic macOS and Linux qualification and symbolic verification. External cryptographic review remains open.

The authentication and null-packet deletion drafts now agree on the 0.4.0 ACP1 contract. Versions 3–6 require explicit AES-GCM and bind negotiated NPD and other transport settings from both peers. Session authentication v2 retains narrower proof coverage. The pinned-key listener now bounds concurrent admissions per source. The multicast and hybrid drafts document size-related loss, skipped unsent originals, and retention of evidence for the overlap boundary when returning from unicast to multicast.

All four documents remain unsubmitted revision 00. The [source ledger](../audit/release-0.4.0.json) pins the tag objects, implementation commits and full delta. The [validation record](validation-0.4.0.md) describes the checks performed for this review.
