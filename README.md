# Acer Super ZX (Dimensity 6300) — Custom Hardened OS

**Goal:** Build a custom Android OS for the Acer Super ZX 5G (MediaTek Dimensity 6300) that replicates the *best achievable* security and privacy features of GrapheneOS, using LineageOS as the compatible base for non-Pixel MediaTek hardware. No compromise on data security within the device's hardware limits.

## Project Status
- **Phase:** Planning / Device bring-up prep
- **Device:** Acer Super ZX 5G (MTK Dimensity 6300, Android 15 stock) — bootloader unlock confirmed
- **Base:** LineageOS 22 (Android 15 QPR2) + selected GrapheneOS hardening/privacy components
- **Owner:** ShaikhShafikh (solo + AI-assisted)

## Key Documents
- [`docs/MASTER_PLAN.md`](docs/MASTER_PLAN.md) — end-to-end plan, phases, gates, and deliverables
- [`docs/FEATURE_MATRIX.md`](docs/FEATURE_MATRIX.md) — GrapheneOS/LineageOS feature mapping and what ships
- [`docs/SECURITY_BASELINE.md`](docs/SECURITY_BASELINE.md) — hardening controls, verification checklist, release gates
- [`docs/DECISIONS.md`](docs/DECISIONS.md) — open decisions / grey areas requiring confirmation

## Non-Negotiables
- No secrets/keys committed to git
- Bootloader locked after verified flash (AVB enforced)
- SELinux enforcing with zero denials at release
- Reproducible, signed builds from a clean source tree
- Every claimed security feature must be verified (commands + logs recorded)

## Hardware Reality (read first)
This device **does not** have Titan M2, StrongBox, MTE, or PAC/BTI. Hardware-rooted attestation and MTE-class memory safety are **not possible**. The plan maximizes software-enforced security and makes these limits explicit.
