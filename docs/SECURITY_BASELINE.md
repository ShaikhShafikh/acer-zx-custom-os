# Security Baseline & Verification (No-Compromise)

## 1. Build/Signing Controls
- [ ] All signing keys generated offline, stored encrypted, never committed (`keys/` gitignored).
- [ ] AVB keys are project-owned (not test keys) for release.
- [ ] Bootloader **locked** after flashing signed images.
- [ ] Reproducible build: two clean builds from same tag produce identical `target_files` hash.
- [ ] OTA payloads signed; updater pinned to our HTTPS endpoint; no HTTP.

**Verify**
```bash
avbtool info_image --image vbmeta.img
fastboot getvar avb-boot-state        # locked + verified
sha256sum out/target/product/zx/obj/PACKAGING/target_files_intermediates/*.zip
```

## 2. Kernel Hardening (target config)
Enable (or justify): `HARDENED_USERCOPY, FORTIFY_SOURCE, STRICT_KERNEL_RWX/DEBUG_RODATA, STRICT_DEVMEM, SECURITY_DMESG_RESTRICT, SLAB_FREELIST_RANDOM, SLAB_FREELIST_HARDENED, PAGE_POISONING, INIT_STACK_ALL_PATTERN/ZERO, STACKPROTECTOR_STRONG, VMAP_STACK, MODULE_SIG_FORCE (or modules off), BPF_JIT_HARDEN=2, RANDOMIZE_BASE`.
Preferred if MTK supports: `CC_HAS_CFI_CLANG/CFI_CLANG`, `SHADOW_CALL_STACK`.

**Verify**
```bash
adb shell 'zcat /proc/config.gz | grep -E "HARDENED_USERCOPY|FORTIFY_SOURCE|STRICT_DEVMEM|SECURITY_DMESG_RESTRICT|SLAB_FREELIST_HARDENED|PAGE_POISONING|VMAP_STACK|CFI_CLANG|SHADOW_CALL_STACK"'
```

## 3. Userspace / Platform Hardening
- [ ] `hardened_malloc` system-wide.
- [ ] Full compiler hardening (stack protector strong, FORTIFY=3, var-init, RELRO/NOW, integer overflow traps where safe).
- [ ] SELinux enforcing; no permissive domains; no `allow * *` debug rules.
- [ ] Minimal privileged apps; no Google system blobs; GmsCompat sandboxed/unprivileged.
- [ ] Vanadium is default browser + WebView provider.
- [ ] NetworkLocation (offline) instead of Google NLP.

**Verify**
```bash
adb shell getenforce
adb shell 'dmesg | grep -i "avc: .*denied" | wc -l'   # 0 (or only documented harmless)
adb shell 'for p in $(pidof app_process64); do grep -l hardened /proc/$p/maps; done | wc -l'
adb shell dumpsys webviewupdate | grep -i "Current WebView package"
```

## 4. Privacy Controls (GrapheneOS-derived) — must work
- [ ] Per-app Network toggle blocks traffic when off.
- [ ] Per-app Sensors toggle blocks sensors when off.
- [ ] Storage Scopes returns only granted files.
- [ ] Contact Scopes hides real contacts.
- [ ] Auto-reboot to BFU after idle timeout (default 30 min, configurable).
- [ ] USB port: charging-only when locked / data disabled by default.
- [ ] WiFi per-connection MAC randomization + DHCP hostname anonymization.

**Verify (manual + adb)**
```bash
adb shell cmd netpolicy ...              # confirm network deny per-UID
adb shell settings list global | grep -i reboot
adb shell settings list global | grep -i usb
adb shell dumpsys wifi | grep -i random   # per-connection
```

## 5. Data-at-Rest & Secrets
- [ ] FBE enabled (default); lock screen = strong PIN/password (recommend 6+ random digits or passphrase).
- [ ] No plaintext secrets in logs; no debug keystore in release.
- [ ] adb disabled by default in user build; developer options off by default.

## 6. Release Gates (ALL must be green)
1. Boot + smoke (calls/SMS/data/WiFi/BT/camera/GPS/fingerprint) on locked bootloader.
2. `getenforce == Enforcing` and zero unexplained AVC denials.
3. AVB green (`avb-boot-state=green`), dm-verity active.
4. hardened_malloc present in zygote/app processes.
5. Vanadium is active WebView.
6. All §4 privacy controls verified.
7. OTA install/update succeeds and preserves data; signature verified.
8. Reproducible build hash match.
9. No secrets in repo (`git log --all --full-history -- keys *.pem *.pk8` clean).
10. Residual risks documented in `DECISIONS.md`.

## 7. Threats we explicitly accept (hardware-limited)
- No MTE/PAC/BTI (ARMv8.2) — compensate with hardened_malloc + compiler/kernel hardening.
- No StrongBox/Titan attestation — cannot prove hardware integrity remotely.
- Physical/AFU forensic risk — mitigate with auto-reboot (BFU) + strong passphrase; cannot equal Pixel.
- MediaTek baseband/firmware blobs — minimize attack surface, keep updated; not auditable.
