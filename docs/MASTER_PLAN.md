# Master Plan — Custom Hardened OS (Acer Super ZX / Dimensity 6300)

## 1. End Goal
Ship a flashable, signed, OTA-updatable custom ROM for Acer Super ZX that:
- Keeps all normal APK functionality (banking, messaging, camera, calls, Play-dependent apps via GmsCompat sandbox where needed)
- Maximizes data security and privacy using GrapheneOS-grade software controls
- Uses LineageOS as the device-compatible AOSP base for MediaTek
- Has **no silent security regressions** (every control verified)

**End feature target (software-achievable):** hardened_malloc, compiler+kernel+SELinux hardening, AVB (self keys) + dm-verity/fs-verity, per-app Network/Sensors toggles, Storage Scopes, Contact Scopes, Vanadium (browser+WebView), Auditor (software mode), SeedVault, NetworkLocation (offline), auto-reboot, USB data guard, MAC randomization, self-hosted signed OTA.  
**Explicitly not achievable on this SoC:** Titan/StrongBox attestation, MTE, PAC/BTI, hardware-rooted rollback protection, hardware USB-C control. (See `FEATURE_MATRIX.md`.)

---

## 2. What We Take From Which OS (and why)

| Layer | Source of truth | Why this source | What we take / replicate |
|---|---|---|---|
| Device enablement (MediaTek HALs, kernel base, bring-up) | **LineageOS / AOSP / MediaTek vendor** | GrapheneOS supports Pixels only; MTK needs LineageOS device patterns | Device tree structure, MTK HAL integration, kernel bring-up flow, OTA tooling patterns, GSI/bring-up debugging |
| Userspace memory hardening | **GrapheneOS** (`hardened_malloc`) | Best-in-class allocator, portable to arm64 | hardened_malloc as system allocator (software mode) |
| Privacy controls (framework) | **GrapheneOS** | Upstreamed-style, audited patches | Per-app Network/Sensors, Storage Scopes, Contact Scopes, auto-reboot, USB guard, WiFi/BT privacy toggles |
| Browser/WebView | **GrapheneOS** (Vanadium) | Hardened Chromium build | Vanadium as default browser + system WebView (signed with our keys) |
| Trusted apps | **GrapheneOS** | Privacy-preserving, minimal | Auditor (software mode), Seedvault, PdfViewer, Camera (ported), Messaging, App Store (optional), GmsCompat |
| Network/location privacy | **GrapheneOS** + self-hosted | No Google dependency | NetworkLocation + self-hosted Nominatim/proxy; no Google location |
| Build/sign/update integrity | **GrapheneOS/AOSP practices** | Reproducible, signed, verifiable | AVB 2.0, signed target_files/OTAs, pinned update channel, reproducible build checks |
| Base OS & maintenance flow | **LineageOS 22.0 (Android 15 QPR2)** | Device-compatible, active MTK community | Repo/manifest, vendor interfaces, SELinux policies, monthly ASB merge flow |

**Rule:** Prefer **LineageOS** for "make it boot/work on MTK" and **GrapheneOS** for "make it hardened/private". When they conflict, keep MTK hardware compatibility but **never weaken** a security control without recording it in `DECISIONS.md`.

---

## 3. Phases, Gates, Deliverables

### Phase 0 — Device intel & workspace (BLOCKING)
**Actions**
- Dump stock partitions (`boot, dtbo, vendor_boot, super, vbmeta*`) and props (`getprop`, `uname -r`, `cmdline`, partitions, block-by-name)
- Confirm bootloader unlock + relock works on a test image
- Identify stock Android version, kernel version, partition layout, AVB state
- Create private repo (this repo) and record findings under `device-intel/` (no blobs/keys committed)

**Gate (must pass):** bootloader unlock/relock confirmed; full partition dump + props captured; kernel base identified.  
**Deliverables:** `device-intel/README.md` (sanitized), props template filled, risk log.

### Phase 1 — Bring-up skeleton (LineageOS base)
**Actions**
- Provision build host (Ubuntu 24.04, 32GB+ RAM, 500GB+ NVMe, ccache)
- Sync LineageOS 22 manifest; create local manifests for device/kernel/vendor
- Scaffold `device/acer/zx` (BoardConfig, fstab, init, ueventd, sepolicy skeleton) using closest MTK Dimensity reference
- Extract vendor blobs; generate `proprietary-files.txt`

**Gate:** `lunch lineage_zx-userdebug` config resolves; vendor tree builds; SELinux policy compiles (permissive OK only for early bring-up).

### Phase 2 — Bootable hardened base
**Actions**
- Build kernel from MTK base with hardening config fragments (see SECURITY_BASELINE)
- Build boot/vendor_boot/dtbo; flash; reach ADB
- Enable dm-verity/AVB (test keys first), then switch to project keys
- Enforce SELinux (no permissive domains left except justified temp exceptions)

**Gate:** boots to UI, ADB stable, `getenforce=Enforcing`, AVB green on locked bootloader, no critical SELinux denials.

### Phase 3 — Hardware/hal bring-up (functionality, no security regression)
**Actions (in order):** graphics → audio → wifi/bt → sensors → modem/RIL/IMS → camera → GPS → DRM/Widevine → biometrics.
- For each HAL: minimal SELinux domain, no world-writable nodes, validate with logs + basic CTS/VTS subset.

**Gate:** calls/SMS/data (both SIMs), WiFi/BT, camera/video, GPS, audio, fingerprint, Widevine L1 (if stock supported) all pass; SELinux still enforcing.

### Phase 4 — GrapheneOS feature port (security/privacy layer)
**Actions**
- Integrate hardened_malloc (system-wide)
- Port per-app Network/Sensors, Storage Scopes, Contact Scopes
- Port auto-reboot, USB data guard, MAC randomization/DHCP anon
- Integrate Vanadium as WebView+browser; Seedvault; Auditor (software mode); NetworkLocation; GmsCompat
- Disable/strip telemetry, unnecessary privileged surfaces

**Gate:** feature verification checklist passes (see SECURITY_BASELINE §4); no SELinux regressions.

### Phase 5 — Hardening closure & release
**Actions**
- Generate/sign release keys (offline, encrypted); lock bootloader
- Build signed `target-files`/OTA; stand up self-hosted HTTPS update server
- Run security verification + reproducible-build check
- Threat-model review against hardware limits; document residual risks

**Gate (release):** all SECURITY_BASELINE release gates green; reproducible build hash match; rollback/AVB verified; OTA update/rollback-safe.

---

## 4. Security Principles (non-negotiable)
1. **Deny by default.** No new permission/domain unless required; justify in commit message.
2. **No security by obscurity.** Keys secret, code/build reproducible.
3. **No silent fallback.** If a hardening feature can't enable on MTK, record it (DECISIONS) and compensate.
4. **No secrets in git.** Keys, tokens, dumps with identifiers stay out of repo.
5. **Verify, don't assume.** Every control has a command and expected output.
6. **APK compatibility != weakening security.** Use GmsCompat sandbox; never ship privileged GApps blobs.

---

## 5. Grey Areas / Questions (must answer before build)

| # | Question | Why it matters | Default if unanswered |
|---|---|---|---|
| G1 | Exact device variant & codename? (`ro.product.device`, `ro.build.fingerprint`) | Correct device tree/partition map | BLOCKED until confirmed |
| G2 | Stock Android/firmware version & kernel version (`uname -r`)? | Kernel base selection | BLOCKED |
| G3 | Is bootloader relock supported on Acer and does AVB stay green when relocked with custom keys? | Core trust anchor | BLOCK if relock breaks boot |
| G4 | Widevine level on stock (L1/L3)? | DRM/blob/keymaster expectations | Aim to preserve stock level |
| G5 | StrongBox/TEE present? (expect: none/software) | Key protection limits | Assume software Keymaster only |
| G6 | Do we need Play Store/Banking apps? | Determines GmsCompat scope | Enable GmsCompat (sandboxed) |
| G7 | Where will OTA server be hosted (domain/TLS cert you control)? | Secure update channel | Self-hosted HTTPS, pinned |
| G8 | Build machine: Ubuntu 24.04 native/WSL2/cloud? 32GB+ RAM, 500GB+ disk? | Build feasibility | Ubuntu 24.04 native recommended |
| G9 | Is device data backup acceptable during bring-up? | Unlock/flash wipes data | Assume yes (unlock wipes) |
| G10 | Do you accept software-only limits (no MTE/PAC/Titan attestation)? | Threat-model honesty | Must be explicitly accepted |

**Action needed from you now:** provide `buildprop.txt`, `uname -r`, `cat /proc/partitions`, `ls -la /dev/block/by-name/` (Phase 0). I will then lock G1-G5.

---

## 6. Immediate Next Actions (this week)
1. [ ] You: run Phase 0 dump commands and share sanitized `device-intel` (props/partitions/kernel ver) — **no images with PII**.
2. [ ] Me: generate device tree skeleton + hardening config once intel arrives.
3. [ ] You: provision Ubuntu 24.04 build host (32GB RAM / 500GB NVMe).
4. [ ] Me: create local manifests + build scripts + verification scripts in this repo.
5. [ ] Both: confirm G3 (relock+AVB) on a harmless test before any real keying.
