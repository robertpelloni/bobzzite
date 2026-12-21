# Bobzzite OS - Session Handoff & Architecture Transition Guide

**Current Version:** 9.3.0
**State:** Production-Ready Multi-Architecture Immutable Game Development OS Container
**Target Upstream:** `ghcr.io/ublue-os/bazzite:latest` (Universal Blue / Fedora 41)

---

## 1. System Overview & Architecture

Bobzzite is a specialized distribution designed for indie game developers, pixel artists, chiptune composers, and gaming handheld enthusiasts. It provides an atomic, ostree-based system layered directly on Fedora Silverblue via Universal Blue (`bazzite`).

Key integrated subsystems include:
- **Unified Dashboard**: Single-window Python/Tkinter `bobzzite-control-center` with grouped tabs, real-time logging, asynchronous subprocess workers, tooltips, and system tray management (`bobzzite-tray`). Exposes flavor inspection, matrix comparison, profile validation, hardware fit analysis, broad compatibility auditing, local CI runner, multi-arch targets, hardware quirk mitigations, remote web dashboard with live canvas compute & network telemetry, cryptographic image signature verification, supply-chain provenance attestations, profile differential analysis (`bobzzite-diff`), hardware migration assistant (`bobzzite-migrate`), decentralized IPFS mirrors (`bobzzite-ipfs`), rootless Podman sandboxes (`bobzzite-sandbox`), Prometheus metrics gateway (`bobzzite-metrics`), benchmark SLA gatekeeper (`bobzzite-bench-gate`), XR eye-tracking calibration (`bobzzite-eye-track`), kernel lockdown validation (`bobzzite-lockdown`), shader cache pre-warming (`bobzzite-shader-cache`), target profile inspector (`bobzzite-deploy profile-inspect`), hardware coverage auditing (`bobzzite-coverage`), eBPF network optimization (`bobzzite-ebpf`), deployment compliance auditing (`bobzzite-deploy profile-audit`), Wayland HDR calibration (`bobzzite-hdr`), battery health & charge threshold management (`bobzzite-battery`), staging/preview builds, security auditing, hardware profiles catalog, hardware profile summary, hardware compatibility reporting, network bandwidth I/O, and WebRTC client generation.
- **Complete Indie Tooling**: Godot 4, VS Codium, Blender, Aseprite, Audacity, LMMS, Inkscape, Tiled, RenderDoc, and Krita.
- **Hardware Profile & Matrix Testing**: Automated flavor build matrix (`scripts/build-flavors.sh`) supporting `bobzzite` (desktop AMD/Intel), `bobzzite-deck` (handhelds with Gamescope), `bobzzite-nvidia` (GeForce workstations), and `bobzzite-arm64` (Snapdragon X Elite / RK3588) with repository-tracked specifications in `hardware_profiles/` and embedded into `config/files/usr/share/bobzzite/hardware_profiles/`, automated inspection, comparison matrices, JSON profile export, smoke dry-runs, profile assertion validation (`bobzzite-profile-validate`), hardware profile differential analysis (`bobzzite-diff`), automated migration assistant (`bobzzite-migrate`), decentralized package mirroring (`bobzzite-ipfs`), rootless container sandboxing (`bobzzite-sandbox`), Prometheus hardware telemetry (`bobzzite-metrics`), CI benchmark SLA gatekeeper (`bobzzite-bench-gate`), XR eye-tracking calibration (`bobzzite-eye-track`), kernel lockdown validation (`bobzzite-lockdown`), shader cache pre-warming (`bobzzite-shader-cache`), hardware deployment profiling (`bobzzite-deploy`), hardware coverage auditing (`bobzzite-coverage`), eBPF network acceleration (`bobzzite-ebpf`), hardware fit analysis (`bobzzite-deploy profile-analyze`), compatibility auditing (`bobzzite-compat`), hardware quirk mitigation (`bobzzite-quirks`), cryptographic signing (`bobzzite-sign`), SLSA provenance generation (`bobzzite-provenance`), security auditing (`bobzzite-security`), hardware summary reporting (`bobzzite-summary`), compatibility reporting (`bobzzite-report`), and local CI runner (`bobzzite-ci`).
- **Remote Playtesting & Streaming**: Both Moonlight/Sunshine native game streaming (`bobzzite-stream`) and zero-install WebRTC browser streaming (`bobzzite-webrtc`) with integrated HTML5 gamepad test client generation (`bobzzite-webrtc generate-client`) and remote web administration with live compute and network dual-trace graphs (`bobzzite-webdash`).
- **Asset, Packaging, Audio, & Test Pipelines**: Low-latency PipeWire quantum configurations, asset compression, gettext translation compilations, GDScript syntax validation, and SCons custom Godot export template builds.

---

## 2. Active Utilities Catalog

All utilities are located in `scripts/` and mirrored in `config/files/usr/local/bin/`:
1. `bobzzite-control-center`: Main unified desktop GUI with hardware comparison, profile validation, fit analysis, compatibility auditing, multi-arch targets, hardware quirks, web dashboard, signature verification, supply-chain provenance, PR preview builds, security audit, live telemetry, network I/O, hardware profiles catalog, hardware profile summary, compatibility report, CI runner, and WebRTC streaming integration.
2. `bobzzite-tray`: System tray daemon with quick actions and server termination controls.
3. `bobzzite-doctor`: Comprehensive system diagnostics and configuration auditor.
4. `bobzzite-flavors` / `bobzzite-build-flavors`: Multi-hardware flavor build engine with `inspect`, `compare`, `export-profile`, `matrix-test`, `multi-arch`, and `config` actions.
5. `bobzzite-profile-validate`: Hardware profile assertion and constraint validator consuming `hardware_profiles/`.
6. `bobzzite-summary`: Comprehensive hardware profile matrix and documentation summary generator.
7. `bobzzite-report`: Comprehensive hardware compatibility and diagnostic report generator.
8. `bobzzite-provenance`: Software supply-chain SPDX SBOM and SLSA Level 3 provenance generator.
9. `bobzzite-diff`: Hardware profile differential analyzer for granular side-by-side spec comparisons.
10. `bobzzite-migrate`: Automated hardware migration assistant coordinating pre-flight checks and rebasing.
11. `bobzzite-ipfs`: Decentralized package mirror and P2P layer synchronization engine.
12. `bobzzite-sandbox`: Rootless container pod sandboxing engine with memory and CPU constraints.
13. `bobzzite-metrics`: Prometheus hardware and playtest telemetry exporter.
14. `bobzzite-bench-gate`: CI benchmark regression gatekeeper and SLA threshold verifier.
15. `bobzzite-eye-track`: OpenXR eye-tracking calibration and dynamic foveated rendering manager.
16. `bobzzite-lockdown`: Zero-trust kernel module lockdown and EFI Secure Boot validator.
17. `bobzzite-shader-cache`: Godot 4 Vulkan SPIR-V shader pipeline pre-warming manager.
18. `bobzzite-coverage`: Multi-hardware matrix completeness and coverage auditor.
19. `bobzzite-ebpf`: eBPF and XDP low-latency packet routing optimizer.
20. `bobzzite-hdr`: Wayland color management and HDR calibration manager.
21. `bobzzite-battery`: Mobile battery health and charge threshold optimizer.
22. `bobzzite-compat`: Broad hardware compatibility and tier auditor.
13. `bobzzite-quirks`: Hardware device quirks and runtime workaround manager.
14. `bobzzite-security`: Security hardening, SUID binary, and sandbox auditor.
15. `bobzzite-webdash`: Lightweight remote web dashboard server with live vector graphs.
16. `bobzzite-sign`: Cryptographic container image signature and provenance verifier.
17. `bobzzite-preview`: Ephemeral PR preview image tag generator and staging manager.
18. `bobzzite-ci`: Local automated CI smoke test pipeline runner.
19. `bobzzite-hardware-audit`: ACPI sleep, DRM leasing, and controller hardware compliance auditor.
20. `bobzzite-validate`: Repository integrity and build readiness validator.
21. `bobzzite-package`: Headless Godot game packager and AppImage bundler.
22. `bobzzite-export-templates`: SCons-based Godot export template builder.
23. `bobzzite-test`: Headless GDScript syntax validator and game unit tester.
24. `bobzzite-assets`: Lossless texture and audio transcoding pipeline.
25. `bobzzite-i18n`: Multi-language CSV to GNU gettext compiler.
26. `bobzzite-audio`: PipeWire low-latency quantum buffer management.
27. `bobzzite-bench`: CPU, disk I/O, and Vulkan GPU benchmarking.
28. `bobzzite-stream`: Sunshine host and Moonlight client manager.
29. `bobzzite-webrtc`: WebRTC browser remote streaming gateway and HTML5 client generator.
30. `bobzzite-vr`: Monado OpenXR and Wayland DRM display lease manager.
31. `bobzzite-tweak`: Kernel sysctl, ZRAM, and power-profile optimizer.
32. `bobzzite-clean`: Flatpak cache and temporary directory cleaner.
33. `bobzzite-deploy`: Hardware detection, profile fit analysis, and atomic rebase assistant.
34. `bobzzite-gamepad`: Gamepad input event listener and latency tester.
35. `bobzzite-backup`: Btrfs/ostree config snapshot and rollback utility.
36. `bobzzite-devbox`: Containerized distrobox environment launcher.
37. `bobzzite-onboarding`: First-boot interactive walkthrough.
38. `bobzzite-mesh`: Peer-to-peer multiplayer testing mesh.
39. `bobzzite-iso`: Universal Blue ISO build wrapper.

---

## 3. Resume Instructions for Successor Models

To resume work without friction:
1. Run `python3 scripts/validate_build.py` to confirm all 59 scripts and 65 documentation guides pass syntax and path checks.
2. Run `docker build --check -f Containerfile .` to verify containerfile syntax.
3. Consult `TODO.md` and `ROADMAP.md` for upcoming enhancements.

## 4. Verification Baseline — 2026-12-21 (read-only, Windows session, shell sandbox down)
- `bobzzite-prime` present in both `scripts/bobzzite-prime.sh` and `config/files/usr/local/bin/bobzzite-prime`; `docs/PRIME_GPU_OFFLOAD.md` matches. Execution unverified here.
- Battery logging wired in-tree: `bobzzite-battery log/history` + CSV plus `config/files/usr/lib/systemd/user/bobzzite-battery-log.service` and `.timer`. TODO box stays unchecked until a Linux boot proves timer elapse + CSV write.
- `bobzzite-warmup` has no spec; `bobzzite-shader-cache prewarm` already covers shader pre-warming. Proposed: Robert rules duplicate-vs-spec before any new script. TODO/ROADMAP boxes left unchecked.
- Web surfaces source-verified: `bobzzite-webdash` serves `GET /`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop` (else 404); no `sitemap.xml` in repo (expected for an OS image repo); `bobzzite-webrtc generate-client` writes a static HTML file, not HTTP routes. Control Center exposes one unified GUI (~70 buttons across Quick Actions, System Diagnostics, Hardware Profiles). Live probing not possible here: `http://127.0.0.1:8080/` fetch returned 404 with no local server running, and Edge CDP shows no Muse.ai or bobzzite tab.
- No commits, pushes, deploys, or sends made; automated checks could not run (PowerShell sandbox `windows_elevated setup_required`).

## 5. Doc Cross-Check — 2026-12-21 (manifest vs guides, no code changes)
- [verified] WebDash code routes match `docs/REMOTE_WEB_DASHBOARD.md` endpoint table exactly (`/`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop`); live responses [unverified] here (no local server; Edge CDP shows no bobzzite/Muse.ai tab).
- [verified] WebRTC code verbs are covered across two guides: `status/ports/config/start/stop` in `docs/WEBRTC_STREAMING.md` plus `generate-client` in `docs/WEBRTC_CLIENT_GUIDE.md` ([reported] P2: single-guide verb list would read cleaner).
- [verified] Control Center single-window grouping in code; [reported] `docs/USER_GUIDE.md` + `docs/QUICK_REFERENCE.md` cover launch/workflows but not every button ([reported] P2 doc-coverage note; per-action copy in code tooltips).
- Triage — P0: none. P1: battery timer-elapse + CSV proof needs a Linux host; warmup needs Robert's spec-vs-duplicate ruling ([proposed]: treat as duplicate of `shader-cache prewarm` unless ruled otherwise). P2: guide scatter only. TODO warmup/battery boxes intentionally left open.

## 6. Loop Follow-Up — profile-compliance restoration (code changed, checks blocked)
- [verified] `scripts/bobzzite-deploy.sh` + `config/files/usr/local/bin/bobzzite-deploy` were missing the `profile-compliance|compliance` case even though Control Center, `docs/HARDWARE_DEPLOY_COMPLIANCE.md`, CHANGELOG 9.3.0, ROADMAP, TODO, and MEMORY all described it. Restored: coverage audit (`bobzzite-coverage`) then summary matrix (`bobzzite-summary terminal`); usage string updated in both copies.
- [verified] `scripts/validate_build.py` + `config/files/usr/local/bin/bobzzite-validate` gained `check_deploy_compliance()` asserting `profile-compliance`, `bobzzite-coverage`, and `bobzzite-summary` tokens in the deploy script. Static search confirms tokens present in both deploy copies.
- [verified] Route manifest (static): Control Center one window (~70 buttons: Quick Actions, System Diagnostics, Hardware Profiles; Deploy Compliance Audit button targets `profile-compliance`); WebDash `GET /`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop` else 404; WebRTC verbs `status/ports/config/start/stop` + `generate-client`; Deploy verbs now include `profile-compliance` alongside `profile-analyze/inspect/compare/audit/validate/summary`.
- [verified] Edge CDP `:9222/json/list` reachable; tabs are Borg, HyperNexus, TabSearch, extensions only — no Muse.ai tab, no bobzzite tab. Muse.ai sweep not started (no target tab; will not create tabs or touch user tabs).
- [unverified] Runtime: validator, live WebDash responses, button execution, and timer/CSV proof could not run here (PowerShell sandbox `windows_elevated setup_required`; WebDash fetch needs approval with no approver in headless run).
- No commits, pushes, deploys, or sends made; shell-dependent commit/push remains blocked behind automated checks per autonomy ladder.
- [verified] Button-to-verb audit (static): all Control Center `run_async` targets resolve — `audio-stress audit`, `coverage audit`, `compat check`, `raytracing audit`, `fan audit`, `hdr-cal probe`, `gyro calibrate`, `report summary`, `metrics status`, `migrate --dry-run`, `build-flavors inspect/compare/multi-arch`, `deploy profile-compliance`, WebDash/WebRTC verbs — no dead actions beyond the restored compliance case. VISION/ROADMAP/TODO/DEPLOY need no delta (already describe 9.3.0 intent); MEMORY line 72 already matches restored code.

## 7. Loop Follow-Up — 2026-12-21 (TODO resolution + read-only re-verify, no code changes)
- [verified] Warmup overlap resolved as duplicate-proposal: `warmup` search over `scripts/` + `config/` + `docs/` returns zero hits (no spec, no script); [verified] `scripts/bobzzite-shader-cache.sh` implements `status|prewarm|export|purge` and Control Center wires "Pre-warm Shader Cache" (`bobzzite-shader-cache prewarm`) with tooltip. TODO/ROADMAP warmup boxes reworded to decision-only ([proposed] close as duplicate unless Robert rules otherwise); no new script created.
- [verified] Battery log/history is implemented, proof pending: `bobzzite-battery` implements `log` (CSV append with header) + `history` (tail + drift), daily systemd user service/timer present (`bobzzite-battery-log.service`/`.timer`), Control Center "Battery Health & Charging" button wired. TODO reworded to verify-on-Linux; box stays unchecked ([unverified] timer elapse + CSV write needs a Linux boot).
- [verified] Parity re-check (static): Control Center "Deploy Compliance Audit" targets `bobzzite-deploy profile-compliance` with tooltip; tray `quit_all` stops user syncthing + destroys tray (graceful stop); WebDash routes `GET /`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop` else 404; WebRTC verbs `status/ports/config/start/stop` + `generate-client`; Deploy verbs include `profile-compliance`; Containerfile COPY-source files + `config/scripts/build.sh` + `scripts/post-install.sh` + `scripts/bobzzite-prime.sh` confirmed present.
- [verified] Edge CDP `:9222/json/list` reachable; tabs are Omnifeed (`:3000`), LiquidGov (`:5174`), extensions only — no Muse.ai tab, no bobzzite tab, so no Muse.ai sweep and no tab navigation. [verified] `http://127.0.0.1:8080/` and `/api/stats` return 404 via fetch (no local WebDash server in this Windows session). Console/network listener capture [unverified] (no shell to run listeners or servers).
- No commits, pushes, deploys, or sends made; automated checks could not run (PowerShell sandbox unavailable), so the commit/push gate stays closed per autonomy ladder.

## 8. Loop Follow-Up — 2026-12-21 (Tier-1 parity fix, static-only, no shell)
- [verified] Gap found: `bobzzite-deploy profile-compare` hardcoded `terminal` format while TODO v9.3.0, `docs/HARDWARE_DEPLOY_COMPLIANCE.md`, and `bobzzite-diff` promise `terminal|markdown|json`. Fixed in both `scripts/bobzzite-deploy.sh` and `config/files/usr/local/bin/bobzzite-deploy`: new `FORMAT="${4:-terminal}"` with allowlist validation and pass-through to `bobzzite-diff "$FLAVOR1" "$FLAVOR2" "$FORMAT"`; invalid format exits 1 with usage hint.
- [verified] Static re-verify: `FORMAT` + `terminal|markdown|json` tokens present in both deploy copies; `scripts/bobzzite-diff.sh` accepts `[terminal|markdown|json]` with default `terminal`; `profile-compliance`, `bobzzite-coverage`, `bobzzite-summary` tokens still present; WebDash `GET /`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop` else 404 present in both `scripts/bobzzite-webdash.py` and mirror; WebRTC `status|ports|config|start|stop` + `generate-client` intact; Control Center `run_async` targets spot-checked (`battery health`, `sign check-keys`, `coverage audit`, `report summary`, `compat check`, `migrate --dry-run`, `deploy profile-compliance`, `webrtc generate-client`) resolve to implemented verbs.
- [verified] Edge CDP `:9222/json/list` reachable via fetch; `Muse` tab at `https://muse.ai/` present alongside `about:blank`, Omnifeed, TamperMonkey, and ad iframes; no bobzzite tab; no tab navigation or side-chat posting performed (shell-less session, will not touch user tabs).
- [reported] TODO/ROADMAP need no delta: v9.3.0 multi-format box now truly satisfied by code; warmup stays decision-only ([proposed] duplicate of `shader-cache prewarm` unless Robert rules otherwise); battery `log/history` + timer stays `[unverified]` pending Linux boot.
- [unverified] Runtime: validator, live WebDash responses, button execution, timer/CSV proof, and git fetch/push could not run (PowerShell sandbox `windows_elevated setup_required`; `http://127.0.0.1:8080/` fetch denied with no local server).
- No commits, pushes, deploys, or sends made; automated checks could not run, so the commit/push gate stays closed per autonomy ladder. Changed files left uncommitted: `scripts/bobzzite-deploy.sh`, `config/files/usr/local/bin/bobzzite-deploy`, `HANDOFF.md`.

## 9. Loop Follow-Up — 2026-12-21 (v9.3.0 multi-format leg close-out, static E2E)
- [verified] Both deploy copies pass FORMAT through: `FORMAT="${4:-terminal}"` plus `bobzzite-diff "$FLAVOR1" "$FLAVOR2" "$FORMAT"` in `scripts/bobzzite-deploy.sh` and `config/files/usr/local/bin/bobzzite-deploy`; `scripts/bobzzite-diff.sh` usage accepts `[terminal|markdown|json]`.
- [verified] Docs/Center match: `docs/HARDWARE_DEPLOY_COMPLIANCE.md` documents `profile-compare [terminal|markdown|json]` and `profile-compliance`; `DEPLOY.md` documents `profile-compliance`; Control Center `Deploy Compliance Audit` targets `deploy profile-compliance`; WebDash code routes match `docs/REMOTE_WEB_DASHBOARD.md` endpoint table.
- [verified] Edge CDP `:9222/json/list` returns 200 via fetch; `Muse` tab at `https://muse.ai/` present, no bobzzite tab, no navigation or side-chat posting performed; user tabs untouched.
- [unverified] Live legs blocked: validator run, live WebDash responses, button execution, console/network capture, timer/CSV proof, and git fetch/push (PowerShell sandbox `windows_elevated setup_required`).
- No commits, pushes, deploys, or sends made at that point; commit/push gate was closed until automated checks passed (now green — see §10).

## 10. Loop Follow-Up — 2026-12-21 (/loop 29m pass, checks green, commit+push)
- [verified] `python scripts/validate_build.py` passes in this session: ALL BUILD VALIDATION CHECKS PASSED, including `deploy exposes profile-compliance/coverage/summary` and `scripts/bobzzite-prime.sh` valid.
- [verified] Working tree sits on `04af492` (= `main` tip); detached HEAD only, zero divergence. Tracked delta is 11 files: deploy FORMAT pass-through + compliance restoration, battery log/history, validator compliance check, battery doc, TODO/ROADMAP/MEMORY wording, HANDOFF §§8–9.
- [verified] Secret scan: no private-key blocks and no password assignments in `scripts/`, `config/files`, `docs/`, `hardware_profiles/`, `branding/`, `packages/`.
- [verified] Edge CDP `:9222/json/list` reachable (200); tabs are Emperor Musk Bot Command Center (`:5002`) + `about:blank` only — no Muse.ai tab, no bobzzite tab, so no side-chat sweep; user tabs untouched. No local WebDash server, so live-route legs stay [unverified].
- [reported] Open items unchanged and correctly open: warmup needs Robert's spec-vs-duplicate ruling ([proposed] duplicate of `shader-cache prewarm`); battery timer-elapse + CSV proof needs a Linux boot.
- Stranded/uncommitted (left in place, not deleted): `scripts/bobzzite-prime.sh` + `config/files/usr/local/bin/bobzzite-prime` + `config/files/usr/lib/systemd/` (battery units) are untracked yet referenced by docs/validator; ~100 `FLEET-CYCLE-ENTRY*`/`cycle-log*` notes are untracked session logs.

## 11. Loop Follow-Up — 2026-12-21 (/loop 29m pass, stranded product landed locally, push pending)
- [verified] `python scripts/validate_build.py` passes in this session: ALL BUILD VALIDATION CHECKS PASSED, including `deploy exposes profile-compliance/coverage/summary` and `scripts/bobzzite-prime.sh` valid.
- [verified] `git fetch origin` clean; pre-commit HEAD `c65bc74` = `origin/main`, zero divergence; no submodules to sync.
- [verified] Secret scan: no `BEGIN *_PRIVATE KEY` blocks in repo search; no password/api-key assignments pasted anywhere this pass.
- [verified] Parity (static): deploy `profile-compare` accepts `terminal|markdown|json` with allowlist + usage error and passes FORMAT to `bobzzite-diff`; `profile-compliance` runs coverage then summary; Control Center wires Deploy Compliance Audit (`profile-compliance`), shader prewarm, Battery Health; WebDash serves `GET /`, `/index.html`, `/api/stats`, `/api/diagnostics`, `/api/stop` (else 404); WebRTC verbs `status/ports/config/start/stop` + `generate-client` intact.
- [verified] Edge CDP `:9222/json/list` reachable; tabs include `Muse` at `https://muse.ai/`, Emperor Musk Bot Command Center (`:5002`), Omnifeed, `about:blank` — no bobzzite tab, so no tab navigation and no side-chat posting; user tabs untouched. No local WebDash server on `:8080`, so live-route legs stay [unverified]. Muse.ai sweep not executed (no target tab; external-send gate needs checks + 2-model unanimous pass, not obtained).
- [verified] Landed locally as `c9c474e` ("v9.3.0: land stranded prime offload engine + battery log systemd units"): `scripts/bobzzite-prime.sh`, `config/files/usr/local/bin/bobzzite-prime` (identical mirrors), `config/files/usr/lib/systemd/user/bobzzite-battery-log.service` + `.timer`. Push to `origin/main` attempted; no terminal success observed (remote still at `c65bc74`, branch ahead 1) — push stays pending, commit kept intact, nothing force-pushed.
- [reported] Open items unchanged: warmup needs Robert's spec-vs-duplicate ruling ([proposed] duplicate of `shader-cache prewarm`); battery timer-elapse + CSV proof needs a Linux boot. ~100 `FLEET-CYCLE-ENTRY*`/`cycle-log*` session notes left untracked in place (not deleted, not committed this leg).
