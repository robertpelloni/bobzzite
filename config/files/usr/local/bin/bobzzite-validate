#!/usr/bin/env python3
"""Build validation tool for bobzzite repository."""

import os
import shutil
import subprocess
import sys

def check_containerfile_copies():
    containerfile = "Containerfile"
    if not os.path.exists(containerfile):
        print(f"FAIL: {containerfile} not found")
        return False

    with open(containerfile, "r", encoding="utf-8", errors="replace") as f:
        content = f.readlines()

    errors = 0
    for idx, line in enumerate(content, 1):
        line = line.strip()
        if line.startswith("COPY"):
            parts = line.split()
            if len(parts) >= 3:
                src = parts[1]
                # Strip any quotes or trailing slashes
                clean_src = src.strip('"\'').rstrip("/")
                if not os.path.exists(clean_src):
                    print(f"FAIL: {containerfile}:{idx} COPY source does not exist: {src}")
                    errors += 1
                else:
                    print(f"PASS: COPY source exists: {src}")

    return errors == 0

def check_scripts():
    scripts_to_check = [
        "config/scripts/build.sh",
        "scripts/post-install.sh",
        "scripts/install-indie-tools.sh",
        "scripts/configure-godot-codium.sh",
        "scripts/bobzzite-control-center.py",
        "scripts/bobzzite-devbox.sh",
        "scripts/bobzzite-onboarding.sh",
        "scripts/bobzzite-mesh.sh",
        "scripts/bobzzite-doctor.sh",
        "scripts/build-flavors.sh",
        "scripts/bobzzite-backup.sh",
        "scripts/build-flatpaks.sh",
        "scripts/bobzzite-tweak.sh",
        "scripts/bobzzite-gamepad.sh",
        "scripts/bobzzite-tray.py",
        "scripts/bobzzite-clean.sh",
        "scripts/bobzzite-bench.sh",
        "scripts/bobzzite-audio.sh",
        "scripts/bobzzite-deploy.sh",
        "scripts/bobzzite-stream.sh",
        "scripts/bobzzite-package.sh",
        "scripts/bobzzite-vr.sh",
        "scripts/bobzzite-assets.sh",
        "scripts/bobzzite-i18n.sh",
        "scripts/bobzzite-test.sh",
        "scripts/bobzzite-export-templates.sh",
        "scripts/bobzzite-hardware-audit.sh",
        "scripts/bobzzite-gdextension.sh",
        "scripts/bobzzite-iso.sh",
        "scripts/bobzzite-webrtc.sh",
        "scripts/bobzzite-profile-validate.sh",
        "scripts/bobzzite-compat.sh",
        "scripts/bobzzite-ci.sh",
        "scripts/bobzzite-quirks.sh",
        "scripts/bobzzite-webdash.py",
        "scripts/bobzzite-sign.sh",
        "scripts/bobzzite-preview.sh",
        "scripts/bobzzite-security.sh",
        "scripts/bobzzite-summary.sh",
        "scripts/bobzzite-report.sh",
        "scripts/bobzzite-provenance.sh",
        "scripts/bobzzite-diff.sh",
        "scripts/bobzzite-migrate.sh",
        "scripts/bobzzite-ipfs.sh",
        "scripts/bobzzite-sandbox.sh",
        "scripts/bobzzite-metrics.sh",
        "scripts/bobzzite-bench-gate.sh",
        "scripts/bobzzite-eye-track.sh",
        "scripts/bobzzite-lockdown.sh",
        "scripts/bobzzite-shader-cache.sh",
        "scripts/bobzzite-coverage.sh",
        "scripts/bobzzite-ebpf.sh",
        "scripts/bobzzite-hdr.sh",
        "scripts/bobzzite-battery.sh",
        "scripts/bobzzite-microcode.sh",
        "scripts/bobzzite-raytracing.sh",
        "scripts/bobzzite-fan.sh",
        "scripts/bobzzite-hdr-cal.sh",
        "scripts/bobzzite-gyro.sh",
        "scripts/bobzzite-shm.sh",
        "scripts/bobzzite-audio-stress.sh",
        "scripts/bobzzite-prime.sh",
        "config/files/usr/local/bin/bobzzite-validate"
    ]
    errors = 0
    for script in scripts_to_check:
        if not os.path.exists(script):
            print(f"FAIL: Script not found: {script}")
            errors += 1
            continue

        if not os.access(script, os.X_OK):
            print(f"FAIL: Script is not executable: {script}")
            errors += 1
            continue

        with open(script, "r", encoding="utf-8", errors="replace") as f:
            first_line = f.readline().strip()
            if not first_line.startswith("#!"):
                print(f"FAIL: Script missing shebang: {script}")
                errors += 1
                continue

        if script.endswith(".sh"):
            bash = shutil.which("bash")
            if bash is None:
                print(f"SKIP: bash unavailable, syntax check skipped: {script}")
            else:
                # Normalize CRLF checkouts: the Linux image build consumes
                # LF blobs, so parse what Linux will execute, not raw bytes.
                with open(script, "r", encoding="utf-8", errors="replace", newline=None) as f:
                    normalized = f.read().replace("\r\n", "\n").replace("\r", "\n")
                try:
                    # Bytes in/out: text-mode pipes would re-introduce
                    # CRLF on Windows and mask real results vs EOL noise.
                    proc = subprocess.run(
                        [bash, "-n"],
                        input=normalized.encode("utf-8"),
                        stdout=subprocess.PIPE,
                        stderr=subprocess.STDOUT,
                        timeout=30,
                    )
                except Exception as exc:
                    print(f"FAIL: bash -n runner error for {script}: {exc}")
                    errors += 1
                    continue
                if proc.returncode != 0:
                    try:
                        out = (proc.stdout or b"").decode("utf-8", errors="replace")
                    except Exception:
                        out = ""
                    detail = out.strip().splitlines()
                    print(f"FAIL: bash syntax error in {script}: {detail[0] if detail else 'unknown'}")
                    errors += 1
                    continue
        elif script.endswith(".py"):
            with open(script, "r", encoding="utf-8", errors="replace") as f:
                source = f.read()
            try:
                compile(source, script, "exec")
            except SyntaxError as exc:
                print(f"FAIL: python syntax error in {script}: {exc}")
                errors += 1
                continue

        print(f"PASS: Script valid and executable: {script}")

    return errors == 0

def check_required_docs():
    required_docs = [
        "VERSION.md",
        "ROADMAP.md",
        "TODO.md",
        "VISION.md",
        "MEMORY.md",
        "DEPLOY.md",
        "IDEAS.md",
        "CHANGELOG.md",
        "HANDOFF.md",
        "README.md",
        "AGENTS.md",
        "docs/USER_GUIDE.md",
        "docs/ISO_BUILD.md",
        "docs/MULTIPLAYER.md",
        "docs/DIAGNOSTICS.md",
        "docs/HARDWARE_FLAVORS.md",
        "docs/BACKUP_ROLLBACK.md",
        "docs/FLATPAK_PACKAGING.md",
        "docs/PERFORMANCE_TUNING.md",
        "docs/CONTROLLER_SUPPORT.md",
        "docs/MAINTENANCE.md",
        "docs/BENCHMARKS.md",
        "docs/AUDIO_SETUP.md",
        "docs/STREAMING.md",
        "docs/BUILD_HEALTH.md",
        "docs/GAME_PACKAGING.md",
        "docs/VR_SETUP.md",
        "docs/HARDWARE_DETECTION.md",
        "docs/HARDWARE_MATRIX_TESTING.md",
        "docs/HARDWARE_MATRIX_PROFILES.md",
        "docs/ASSET_PIPELINE.md",
        "docs/LOCALIZATION.md",
        "docs/AUTOMATED_TESTING.md",
        "docs/HARDWARE_CUSTOMIZATION.md",
        "docs/GODOT_CODIUM_INTEGRATION.md",
        "docs/EXPORT_TEMPLATES.md",
        "docs/HARDWARE_CAPABILITIES.md",
        "docs/QUICK_REFERENCE.md",
        "docs/HARDWARE_COMPLIANCE.md",
        "docs/GDEXTENSION_GUIDE.md",
        "docs/HARDWARE_PROFILES_INTEGRATION.md",
        "docs/HARDWARE_MATRIX_COMPARISON.md",
        "docs/WEBRTC_STREAMING.md",
        "docs/HARDWARE_CONFIG_MATRIX.md",
        "docs/HARDWARE_PROFILE_VALIDATION.md",
        "docs/HARDWARE_PROFILE_ANALYSIS.md",
        "docs/HARDWARE_COMPATIBILITY_MATRIX.md",
        "docs/CONTINUOUS_INTEGRATION.md",
        "docs/MULTI_ARCH_BUILDS.md",
        "docs/WEBRTC_CLIENT_GUIDE.md",
        "docs/HARDWARE_QUIRKS.md",
        "docs/REMOTE_WEB_DASHBOARD.md",
        "docs/IMAGE_SIGNING_VERIFICATION.md",
        "docs/EPHEMERAL_PREVIEW_BUILDS.md",
        "docs/HARDWARE_PROFILES_CATALOG.md",
        "docs/SECURITY_AUDITING.md",
        "docs/HARDWARE_TELEMETRY.md",
        "docs/HARDWARE_PROFILE_SUMMARY.md",
        "docs/HARDWARE_COMPATIBILITY_REPORT.md",
        "docs/NETWORK_TELEMETRY.md",
        "docs/SUPPLY_CHAIN_PROVENANCE.md",
        "docs/HARDWARE_PROFILE_DIFF.md",
        "docs/HARDWARE_MIGRATION_ASSISTANT.md",
        "docs/DECENTRALIZED_MIRRORS.md",
        "docs/ROOTLESS_SANDBOXING.md",
        "docs/PROMETHEUS_METRICS.md",
        "docs/HARDWARE_PROFILE_COMPARISON_DATA.md",
        "docs/BENCHMARK_GATEKEEPER.md",
        "docs/VR_EYE_TRACKING.md",
        "docs/KERNEL_LOCKDOWN.md",
        "docs/SHADER_CACHE_MANAGEMENT.md",
        "docs/HARDWARE_DEPLOY_PROFILES.md",
        "docs/HARDWARE_COVERAGE_AUDIT.md",
        "docs/EBPF_NETWORKING.md",
        "docs/HARDWARE_DEPLOY_COMPLIANCE.md",
        "docs/HARDWARE_DEPLOYMENT_WORKFLOWS.md",
        "docs/WAYLAND_HDR_SETUP.md",
        "docs/BATTERY_HEALTH_MANAGEMENT.md",
        "docs/HARDWARE_PROFILE_SUMMARY_DATA.md",
        "docs/CPU_MICROCODE_MANAGEMENT.md",
        "docs/VULKAN_RAYTRACING.md",
        "docs/THERMAL_MANAGEMENT.md",
        "docs/GAMESCOPE_HDR_CALIBRATION.md",
        "docs/HANDHELD_GYRO_CALIBRATION.md",
        "docs/SHARED_MEMORY_PIPELINE.md",
        "docs/AUDIO_LATENCY_STRESS.md",
        "docs/PRIME_GPU_OFFLOAD.md",
    ]
    errors = 0
    for doc in required_docs:
        if not os.path.isfile(doc):
            print(f"FAIL: Missing required doc: {doc}")
            errors += 1
        else:
            size = os.path.getsize(doc)
            if size == 0:
                print(f"FAIL: Doc is empty: {doc}")
                errors += 1
            else:
                print(f"PASS: Doc exists ({size} bytes): {doc}")

    return errors == 0

def check_deploy_compliance():
    path = "scripts/bobzzite-deploy.sh"
    errors = 0
    try:
        with open(path, "r", encoding="utf-8", errors="replace") as f:
            content = f.read()
    except FileNotFoundError:
        print(f"FAIL: Missing deploy script: {path}")
        return False
    for token in ["profile-compliance", "bobzzite-coverage", "bobzzite-summary"]:
        if token in content:
            print(f"PASS: deploy exposes {token}")
        else:
            print(f"FAIL: deploy missing {token}")
            errors += 1
    return errors == 0

def check_webdash_live_probes():
    paths = ["scripts/bobzzite-webdash.py", "config/files/usr/local/bin/bobzzite-webdash"]
    errors = 0
    for path in paths:
        try:
            with open(path, "r", encoding="utf-8", errors="replace") as f:
                content = f.read()
        except FileNotFoundError:
            print(f"FAIL: Missing webdash copy: {path}")
            errors += 1
            continue
        for token in ["get_bobzzite_version", "probe_pipewire", "probe_vulkan", "probe_ostree", "probe_thermal_celsius", "get_diagnostics"]:
            if token in content:
                print(f"PASS: webdash exposes {token}: {path}")
            else:
                print(f"FAIL: webdash missing {token}: {path}")
                errors += 1
        for banned in ['"thermal_celsius": 42.0', '"pipewire": "Active (128/256 frames)"', "6.0.0"]:
            if banned in content:
                print(f"FAIL: webdash still carries placeholder {banned}: {path}")
                errors += 1
    return errors == 0

def main():
    print("=== Running bobzzite Build Validation ===")
    cf_ok = check_containerfile_copies()
    scripts_ok = check_scripts()
    docs_ok = check_required_docs()
    deploy_ok = check_deploy_compliance()
    webdash_ok = check_webdash_live_probes()

    if cf_ok and scripts_ok and docs_ok and deploy_ok and webdash_ok:
        print("\n=== ALL BUILD VALIDATION CHECKS PASSED ===")
        sys.exit(0)
    else:
        print("\n=== BUILD VALIDATION FAILED ===")
        sys.exit(1)

if __name__ == "__main__":
    main()
