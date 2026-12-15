# Latest-stable Snell v6 custom build

This branch rebuilds the kitdine custom binary on the newest upstream stable. It supersedes `build/snellv6-latest-20261031` (`1.14.4-snellv6fix.3`); that branch is kept unchanged for audit.

## Audited baselines (2026-12-15)

- Latest stable sing-box: **v1.14.9**, `45705f2fd5aaece9b64ee55802b5ec04e658c6a0`; its go.mod selects sing-snell `408285b2f496`.
- Custom sing-snell source: `9be20febe93c368ee1bc7ddcb8294082d28e35b0` (branch `fix/snellv6-headroom-1.14.9`) = upstream `408285b2f496` + one commit.
- Output version: **1.14.9-snellv6fix.1**, Linux amd64 and arm64. Go 1.26.11, matching upstream v1.14.9 release workflows (go.mod requires 1.26.0).

## Fixes re-verified against the new baselines

1. **v6 shaped buffer headroom fallback (still required, reapplied).** Upstream `snellv6/shaped.go` still calls `ExtendHeader(frontLen)` without a headroom check. The fallback to `makeSliceRecord` is reapplied and adapted to upstream's new split-chunk vectorised path (cf11245): every caller releases the input buffer/chunk when a separate record is returned. The carried-over regression `TestShapedWriterWritePacketBufferFallsBackForInsufficientHeadroom` fails on unmodified `408285b` and passes with the fix.
2. **Resolver UDP domain unmapping (no longer needed, patch dropped).** sing-box `ddf3d10b1` ("Fix disabled UDP domain unmapping ignored by direct outbound") moved the resolver/parallel-network packet paths to return the resolved address so the connection manager applies a unidirectional NAT when `UDPDisableDomainUnmapping` is set; `c029b3596` additionally drops non-IP Snell UDP response sources. The old patch no longer applies and its test targets a removed API. sing-box is therefore built **unmodified**. Before dropping it, the real-binary UDP harness was run locally against unpatched v1.14.9 (plus the sing-snell fix): all 30 domain/literal-IP round trips returned IP sources. The CI E2E below remains the gate.

## Build safety and verification

The workflow pins both source commits, Go, and action revisions; uses read-only repository permission; does not persist checkout credentials; requires no secrets. It replaces the sing-snell module with the exact checked-out custom commit, asserts the replacement directory, runs race-enabled Snell regressions (`-count=3`) and sing-box `common/dialer`, `protocol/direct`, `protocol/snell`, `route` race tests, then builds with upstream stable's default feature tags and LDFLAGS. Artifacts include provenance, module metadata, and SHA256 checksums. No release, deployment, config change, or merge is performed.

An amd64 Actions-only real-binary test starts an isolated server with synthetic credentials and a hosts-only DNS server on loopback, then checks 30 domain/literal-IP UDP echo round trips across the three v6 modes and payload sizes 1/136/512/1400/4096 bytes, requiring an IP reply source. No production servers or public DNS are contacted. arm64 is cross-compiled, not executed.

Local/CI tests do not replace a controlled Surge + carrier IKE/call validation. Keep the working always-real-ip exceptions until a separately authorized rollout and client validation.

Future updates must move both immutable pins deliberately, rerun all checks, and bump the custom version. Do not build from a moving latest/main ref.
