# Feature Matrix — What Ships on Acer Super ZX

**Legend:** ✅ Full (software) · ⚠️ Partial/conditional · ❌ Not possible on this hardware · 🔒 Must be verified

## A. Final Feature Set (Target)

| Feature | Source | Status | Notes / Verification |
|---|---|---:|---|
| LineageOS 22 (Android 15) base | LineageOS/AOSP | ✅ 🔒 | Boots, passes basic smoke tests |
| All normal APKs work | AOSP + GmsCompat | ✅ 🔒 | Play-dependent apps via sandboxed GmsCompat (no privileged GApps) |
| hardened_malloc (system allocator) | GrapheneOS | ✅ 🔒 | `/proc/<pid>/maps` shows hardened_malloc |
| Compiler hardening (CFI where supported, stack protector strong, FORTIFY_SOURCE=3, var-init, relro/now) | GrapheneOS/AOSP | ✅ 🔒 | `readelf`/build flags record |
| Kernel hardening (HARDENED_USERCOPY, FORTIFY, DEBUG_RODATA, STRICT_DEVMEM, DMESG_RESTRICT, slab/page hardening, no debug info) | GrapheneOS config | ⚠️ 🔒 | Depends on MTK kernel base; CFI/SCS may be unavailable |
| SELinux enforcing, tightened policies | AOSP + GrapheneOS hardening | ✅ 🔒 | `getenforce=Enforcing`, zero avc denials |
| AVB 2.0 verified boot (own keys) + dm-verity/fs-verity | AOSP | ✅ 🔒 | `avbctl` green; bootloader locked |
| Per-app Network permission toggle | GrapheneOS | ✅ 🔒 | Settings -> per-app; traffic blocked when denied |
| Per-app Sensors permission toggle | GrapheneOS | ✅ 🔒 | Sensor access blocked when denied |
| Storage Scopes | GrapheneOS | ✅ 🔒 | App sees only granted files |
| Contact Scopes | GrapheneOS | ✅ 🔒 | App sees empty/fake contacts |
| Auto-reboot (BFU timer) | GrapheneOS | ✅ 🔒 | Reboots to BFU after idle timeout |
| USB data guard (charge-only default) | GrapheneOS | ✅ 🔒 | Data blocked while locked |
| WiFi per-connection MAC randomization + DHCP anon | GrapheneOS/AOSP | ✅ 🔒 | MAC changes per network |
| Bluetooth privacy hardening | GrapheneOS/AOSP | ⚠️ 🔒 | MAC randomization where supported |
| Vanadium browser + system WebView | GrapheneOS | ✅ 🔒 | Default WebView = Vanadium |
| Auditor (software-mode integrity checks) | GrapheneOS | ⚠️ 🔒 | No hardware attestation; local checks only |
| SeedVault encrypted backups | GrapheneOS/AOSP | ✅ 🔒 | Backup/restore test |
| NetworkLocation (offline, no Google) | GrapheneOS + self-host | ✅ 🔒 | Location works with self-hosted backend |
| GmsCompat (sandboxed Play services) | GrapheneOS | ✅ 🔒 | Play-dependent apps run unprivileged |
| Signed OTA updates (self-hosted HTTPS) | AOSP/LineageOS practice | ✅ 🔒 | Update installs, signature enforced |
| Reproducible builds | GrapheneOS/AOSP practice | ✅ 🔒 | Two clean builds -> matching hashes |
| Full-disk/file-based encryption (FBE) | AOSP | ✅ 🔒 | Default on Android 15 |

## B. NOT Possible on Dimensity 6300 (hardware limits)

| Feature | Why not | Impact |
|---|---|---|
| Titan M2 / StrongBox / hardware key attestation | No secure element | Keys are software-protected, not hardware-bound |
| Hardware-backed Auditor attestation | No Titan/StrongBox | Cannot remotely prove device integrity |
| Memory Tagging Extension (MTE) | ARMv8.2 SoC (needs v8.5) | No hardware memory-safety tagging |
| PAC / BTI | ARMv8.2 SoC (needs v8.3+) | No hardware CFI/PAC; rely on compiler+allocator hardening |
| Hardware-rooted rollback protection | No Titan root of trust | AVB enforced, but anti-rollback is weaker |
| Hardware USB-C port control | Pixel-specific controller | Software USB guard only |
| Identity Credential / StrongBox-bound biometrics | No StrongBox | Fingerprint works; keys not StrongBox-bound |

## C. Security posture (honest)

- **Strong vs remote/app attacks:** hardened_malloc + Vanadium + scopes/perms + SELinux + hardened kernel.
- **Moderate vs kernel/local exploits:** improved, but no MTE/PAC/BTI.
- **Limited vs physical/evil-maid/forensic:** FBE + auto-reboot (BFU) help; no hardware-rooted trust/throttling.
- **Supply chain (our builds):** strong if keys are offline/encrypted and builds reproducible/signed.

> This is the maximum software-hardening profile for this hardware — not equivalent to GrapheneOS on a Pixel.
