# KINETIK release notes

## 0.1.0 — Closed-beta candidate (28 December 2026)
**No public installer; not a public release.**
- Native Windows production build and regression suite: 141/141 passing.
- Store package workflow: 12/12 Electron E2E checks, package identity, branded assets, SHA-256 and release metadata verified.
- Separate development APPX signed with an ephemeral development certificate; signature, hash rejection and cleanup checks passed.
- AI remains optional and disabled by default.
- Public site and beta registration available at https://kinetik-browser-official.famoushippo1024.chatgpt.site.

### Remaining release gates
- Microsoft account verification, package certification and new-package WACK / installed runtime QA.
- Final privacy disclosures, proprietary license/EULA and third-party licensing review.
- Production signing before general direct distribution.
- Extended real-world compatibility and stability testing, native platform validation.
- Widevine content is unsupported in the verified stock Electron build.

Earlier milestones include tab-state coalescing, Shields cleanup, tab suspension, session recovery, optional AI architecture and Cosmic workspace design.
