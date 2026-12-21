# Robotweax Transport 1.0.1 protocol review

The previously reviewed tag was 0.5.0. The principal wire change since then is the optional PEERAUTH v2-KEM profile introduced in 1.0.0. Version 1.0.1 is a maintenance release. The product reports SRT API 1.5.7 and uses HSv5. [Tagged release notes](https://github.com/Robotweax/transport/blob/87144bd010f2f678ea4d9b5254e816c0e9e7f133/docs/release-notes-1.0.1.md).

| Release | Tagged commit | Change relevant to the drafts |
|---|---|---|
| 0.5.1 | 19bfd8894727 | Incorporates the deferred SECDIST and flow-control work. Backup replay abandonment on a sole surviving member ahead of the replay position now requires caller commit and an authenticated peer ACK. MPEG-TS service selection is sender-local. |
| 0.5.2 | 0b8b60e12790 | An external P-256 signer can perform the existing proof operation. Listener statistics, stale-setup controls and peer metadata are application interfaces. GCM pacing and retransmission accounting include the 16-byte DATA tag. File flow control observes the lesser of the local and peer windows. |
| 1.0.0 | 6cc3dd43f30c | Adds hybrid KEM peer authentication, authenticated control envelope version 2, directional key rotation and a session exporter. ABI line 1 supersedes ABI 0.5. GCM, ACP1 and P-256 peer authentication are built into OpenSSL and Windows BCrypt builds. Socket activation remains opt-in. Mbed TLS was retired. |
| 1.0.1 | 87144bd010f2 | Handles allocation failure in MSVC Debug v2-KEM paths, fixes Windows OpenSSL DLL discovery during the PQC probe, accepts major-only ABI identifiers in the FFmpeg linkage check and disables automatic reconnect during OBS test teardown. The patch introduces no new documented wire format. |

## Interoperability and upgrade implications

PEERAUTH v2-KEM extends the [submitted SRT draft](https://datatracker.ietf.org/doc/html/draft-sharabayko-srt-01) with handshake CONFIG 0x7f1a. Its runtime key response and the NPD handshake extension both use the number 0x7f19 in distinct namespaces. PQC defaults to automatic build detection and requires a capable OpenSSL 3.5 or later provider. Builds without PQC retain the same public symbols and return SRT_EINVOP for its eight socket options. The project's 1.x compatibility commitment applies between correspondingly configured Robotweax releases. [Tagged stability policy](https://github.com/Robotweax/transport/blob/87144bd010f2f678ea4d9b5254e816c0e9e7f133/docs/stability-policy.md).

Applications built against ABI 0.5 need rebuilding. The published 1.0.0 and 1.0.1 C export manifests are byte-identical and contain 97 names. The four unsubmitted working documents retain revision 00. The [source ledger](../audit/release-1.0.1.json) covers the cumulative delta. See the [validation record](validation-1.0.1.md).
