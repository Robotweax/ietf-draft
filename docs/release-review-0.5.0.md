# Robotweax Transport 0.5.0 protocol review

Reviewed 16 December 2026 against the merged 0.4.0 editorial baseline and the [submitted SRT protocol draft](https://datatracker.ietf.org/doc/html/draft-sharabayko-srt-01). The principal wire changes extend the existing pinned-key handshake. Ordinary sockets continue to use the previous default wire behavior. [Tagged release notes](https://github.com/Robotweax/transport/blob/7a28a3907029e8032f53400458412099c30da7e8/docs/release-notes-0.5.0.md).

## Authentication and group admission

| Mode | Flags in CONFIG 0x7f16 | Interoperability consequence |
|---|---|---|
| Unicast hybrid PSK | 0x01 | Pinned keys plus a passphrase, with directional ACP1 protection for runtime controls. |
| Unicast passwordless | 0x03 | Pinned keys plus ephemeral ECDH. Both endpoints select passwordless and ACP1. |
| Unicast 0.4.0 compatibility | 0x00 | Explicit hybrid PSK configuration permits ordinary unprotected runtime controls. A flags mismatch fails setup. |
| Broadcast or Backup | 0x05 or 0x07 | Both modes require ACP1 and bind the Group extension into the proof. Only 0x07 selects passwordless. |

The authentication draft now covers same-principal JOIN, deferred commit, the authenticated Full ACK/ACKACK exchange and refresh bounds. The private 0x7f17 AG1 experiment retains its separate membership and fixed-lifetime rules. The 0.5.0 Stage B security review was performed by the project owner. Independent cryptographic audit and independent protected-peer interoperability remain open. [Tagged protocol contract](https://github.com/Robotweax/transport/blob/7a28a3907029e8032f53400458412099c30da7e8/docs/peer-authentication.md).

## Implications for base SRT

- Backup retains unconfirmed replay data across an unconfirmed floor advance. A local drop alone cannot establish delivery. Bounded NAK retries can request confirmation when a DROPREQ was lost. Standby sequence and key state follow the group.
- The Live drift estimator ignores compressed arrival windows after a receiver stall. Rendezvous mode symmetry, linger and SHUTDOWN parsing are implementation corrections using existing transport fields.
- PR 654, including SRT_OPT_SECDIST, falls outside the tagged release. The other three working drafts retain their existing formats. Hybrid control still needs its separate build option.
- ABI 0.5 adds eleven group admission functions for a total of 97 C exports. The reported SRT API version remains 1.5.7. GCM and ACP1 are compiled by default, as is P-256 peer authentication on OpenSSL and Windows BCrypt. Socket policy still controls their use. Mbed TLS lacks the P-256 peer authentication backend.

The [source ledger](../audit/release-0.5.0.json) pins both releases and their complete delta. See the [editorial validation record](validation-0.5.0.md).
