# Bobzzite OS - Granular Task List (TODO)

## Active Sprint: v9.3.0 Release - Hardware Profile Multi-Format Comparison & Compliance Reporting
- [x] Refine `bobzzite-deploy profile-compare` with multi-format support (`terminal`, `markdown`, `json`).
- [x] Implement `bobzzite-deploy profile-compliance` subcommand coordinating coverage audit and profile summary.
- [x] Update documentation across `docs/HARDWARE_DEPLOY_COMPLIANCE.md` and `DEPLOY.md`.
- [x] Update Bobzzite Control Center GUI button and descriptive tooltip.
- [x] Bump release version to v9.3.0 across `VERSION.md`, `Containerfile`, `bobzzite-release`, and `hardware_profiles/`.

## Upcoming Enhancements
- [ ] Decide `bobzzite-warmup` vs `bobzzite-shader-cache prewarm` ([verified] no warmup spec or script exists in `scripts/`/`config/`/`docs/`; [verified] shader `prewarm` + Control Center "Pre-warm Shader Cache" button already cover the workflow — [proposed] close as duplicate unless Robert rules otherwise).
- [ ] Verify battery log/history on a Linux boot ([verified] `bobzzite-battery log/history` + CSV writer + daily systemd user service/timer are wired in-tree; [unverified] timer elapse + CSV write needs a Linux host).
- [x] Fix Control Center version label to use canonical `VERSION.md` ([verified] 2026-12-22 loop: `get_bobzzite_version()` live-probed `9.3.0`, `py_compile` green on all 3 scripts, `validate_build.py` ALL CHECKS PASSED, diagnostics honest (`thermal None`, no `42.0` placeholder) — committed after green).
