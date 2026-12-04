# SRT 0.3.7 protocol review

Reviewed 4 December 2026 against the [submitted SRT draft](https://datatracker.ietf.org/doc/html/draft-sharabayko-srt-01). The [source ledger](../audit/release-0.3.7.json) spans the previous editorial baseline, v0.3.5, through v0.3.7. The intervening v0.3.6 tag peels to `5bb3e24cd13473438eee4ebd5d03d2dbcc66ee25`. ABI 0.3 and the reported SRT API version 1.5.7 continue. [Tagged release notes](https://github.com/Robotweax/srt/blob/9b5d629dd3da6e08508aa8f2cbe460c5e1fc1e69/docs/release-notes-0.3.7.md).

## Changes relevant to base SRT

| Topic | Observed behavior and draft disposition |
|---|---|
| HSv5 Caller/Listener setup | A caller awaiting CONCLUSION accepts the learned cookie or zero on a reply or rejection. For rejection packets, the decoder allows zero MSS and flow window. Ordinary setup still validates both fields. Record this as deployed receiver tolerance. |
| Key management | By default the reverse sender announces a separate directional key using the opposite selector and handshake salt, and waits for confirmation before sending DATA with it. Preparing a rotation does not bypass the confirmation gate. |
| Compatibility with single-key peers | A local pre-connect option permits ordinary encrypted Caller/Listener sockets to use the handshake key in both directions. No capability is negotiated. Equal sequence numbers can reuse a CTR key and IV across directions, compromising confidentiality. GCM, groups, Rendezvous, session authentication and ACP1 exclude this option. Upstream gosrt 0.11.0 qualification covers AES-128-CTR without rotation. Keep this compatibility behavior outside the recommended directional-key profile. |
| Live pacing (0.3.6) | Automatic relative pacing counts the DATA header and applicable GCM tag for accepted unfiltered standalone Live packets and for Backup/Broadcast member traffic, including replay. Sequence alignment contributes zero bytes. This changes local rate estimation for sparse small messages. |
| Group ACK and recovery (0.3.6–0.3.7) | Broadcast bounds each path's cumulative ACK by DATA or validated drop evidence on that path. Group retirement of a preceding gap can release an ACK for held DATA. Backup probes when DATA is outstanding and rechecks responsiveness at its deadline between writes. Idle gaps between acknowledged sends do not require duplicate DATA. |
| Group receive keys | A member reports the sequence of a copy that arrived behind its receive window after another member supplied it. This helps select the correct CTR generation after a full generation of second arrivals. GCM already has a tag to distinguish eligible keys. |

## Optional extensions and draft coverage

- **Implementation identity (EXT-03).** Supported for Robotweax HSv5 Caller/Listener and Rendezvous. Advertising is off by default. CONCLUSION can carry one provisional CONFIG 0x7f13 record with a name and optional release. Missing, invalid or duplicate metadata leaves identity unknown. Disclosure is visible even with encrypted DATA. These strings are diagnostic claims and confer no authority or capabilities.
- **Standby RTT (EXT-02).** Supported opt-in for Robotweax Backup Live Message Caller/Listener groups with bidirectional TSBPD. CONFIG 0x7f12 exchanges per-member nonces. User-defined control subtype 0x7f12 carries the correlated request/echo. Required callers reject missing support. Echoes are unauthenticated and provide a diagnostic RTT. DATA and ACK progress govern failover. Both diagnostics use existing provisional encodings.
- **Authentication.** The pinned-key Listener bounds its M3 wait while retaining the overall setup deadline. Group Authentication is deferred to v0.4.0. ACP1 remains experimental. Upstream observed an AES-192-CTR Broadcast Rendezvous replacement failure with mixed Mbed TLS/OpenSSL peers. Subsequent passing runs leave its cause unresolved.
- **NPD and FEC.** NPD remains experimental. Sensor FEC skips unnecessary receive-gap scans while retaining its 20 ms window. The separate default Live terminal-loss observation in the NPD draft applies with NPD on or off.
- **Local changes.** Windows x64 BCrypt gains opt-in support, with OpenSSL still the default. Listener dispatch, admission accounting and process-exit resource handling are implementation matters.

The four unsubmitted drafts retain revision 00. Independent interoperability and allocation decisions for the two diagnostics remain open. See the [editorial validation record](validation-0.3.7.md).
