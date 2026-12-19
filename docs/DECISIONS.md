# Decisions & Grey Areas

Track every security-relevant decision and unresolved question. No silent compromises.

## Open (needs your input)

| ID | Question | Impact | Status | Decision |
|---|---|---|---|---|
| G1 | Exact device codename / fingerprint (`ro.product.device`, `ro.build.fingerprint`) | Correct device/partition tree | OPEN | — |
| G2 | Stock Android version + kernel (`uname -r`, `ro.build.version.release`) | Kernel base & patches | OPEN | — |
| G3 | Bootloader relock works with custom AVB keys and boots green? | Core trust anchor | OPEN (must test) | — |
| G4 | Stock Widevine level (L1/L3)? | DRM compatibility | OPEN | — |
| G5 | TEE/StrongBox present? | Key protection expectation | OPEN (expect none) | — |
| G6 | Need Play Store/banking apps? | GmsCompat scope | PROPOSED | Use sandboxed GmsCompat (no privileged GApps) |
| G7 | OTA hosting domain/TLS you control? | Secure update delivery | OPEN | — |
| G8 | Build host: Ubuntu 24.04 native/WSL2/cloud? (32GB+ RAM, 500GB+ NVMe) | Feasibility | OPEN | Recommend native Ubuntu 24.04 |
| G9 | Data wipe acceptable during bring-up? | Unlock/flash wipes | PROPOSED | Accept (backup first) |
| G10 | Accept hardware limits (no MTE/PAC/BTI/Titan/StrongBox)? | Honest threat model | OPEN | Must be explicit |

## Confirmed

| ID | Decision | Rationale | Date |
|---|---|---|---|
| D1 | Base = LineageOS 22; hardening/privacy from GrapheneOS | MTK needs LOS device compat; GOS gives best software hardening | 2026-04-10 |
| D2 | No privileged Google Apps; use GmsCompat if needed | Preserves sandbox; avoids privileged blobs | 2026-04-10 |
| D3 | No secrets/keys in git; keys offline+encrypted | Prevent key compromise | 2026-04-10 |
| D4 | Bootloader must be relocked for release | AVB enforcement | 2026-04-10 |

## Risk Register

| Risk | Severity | Mitigation | Owner |
|---|---|---|---|
| MTK kernel too old for CFI/SCS | Med | Use max supported hardening; document gap | build |
| Vendor blobs closed/insecure | High | Minimize surface, SELinux isolate HALs, keep updated | build |
| Bootloader relock incompatible with custom keys | High | Test relock on test build before key ceremony (G3) | owner |
| Camera/modem HAL bring-up breaks SELinux | Med | Never ship permissive; fix policies per HAL | build |
| Reproducibility breaks due to timestamps/toolchain | Med | Pin toolchain, SOURCE_DATE_EPOCH, verify per release | build |
