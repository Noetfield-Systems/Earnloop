# Security Policy

## Post-quantum transport note

PQC readiness is tracked in the portfolio-level `STRATEGIC_ROADMAP_2028.md`; this is a strategic watch item, not an active implementation project. On Cloudflare-served endpoints, TLS 1.3 hybrid post-quantum key agreement (`X25519MLKEM768`) is negotiated where the endpoint path and peer support it. Coverage is connection-specific and does not imply application-level ML-DSA signatures, post-quantum data-at-rest migration, or PQC blockchain-wallet signatures. This note creates no implementation requirement or launch gate.
