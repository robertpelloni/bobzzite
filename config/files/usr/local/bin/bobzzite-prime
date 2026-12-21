#!/usr/bin/env bash
# ==============================================================================
# Bobzzite OS - Multi-GPU & Dynamic PRIME Render Offload Engine
# ==============================================================================
# Probes integrated/discrete GPU topology and configures dynamic PRIME
# render offloading for NVIDIA (GLX/EGL vendor dispatch) and AMD (DRI_PRIME).
#
# Usage:
#   bobzzite-prime [status|probe|env|offload <cmd>|json]
# ==============================================================================

set -euo pipefail

ACTION="${1:-status}"

BOLD='\033[1m'
GREEN='\033[0;32m'
BLUE='\033[0;34m'
YELLOW='\033[1;33m'
CYAN='\033[0;36m'
RED='\033[0;31m'
NC='\033[0m'

echo -e "${BOLD}${BLUE}=== Bobzzite OS Multi-GPU & PRIME Offload ===${NC}"

list_drm_cards() {
    for card in /dev/dri/card* /dev/dri/renderD*; do
        if [ -e "$card" ]; then
            echo "$card"
        fi
    done
}

detect_vendor() {
    local pci_info=""
    if command -v lspci >/dev/null 2>&1; then
        pci_info=$(lspci -nn 2>/dev/null | grep -iE 'vga|3d|display' || true)
    fi
    echo "$pci_info"
}

probe_topology() {
    echo -e "\n${YELLOW}>>> GPU Topology:${NC}"
    local pci
    pci=$(detect_vendor)
    if [ -n "$pci" ]; then
        echo "$pci" | while IFS= read -r line; do
            echo -e "  • ${CYAN}${line}${NC}"
        done
    else
        echo -e "  • PCI probe: ${YELLOW}lspci unavailable or no VGA nodes found${NC}"
    fi
    echo -e "\n${YELLOW}>>> DRM Nodes:${NC}"
    local nodes
    nodes=$(list_drm_cards || true)
    if [ -n "$nodes" ]; then
        echo "$nodes" | while IFS= read -r node; do
            echo -e "  • ${CYAN}${node}${NC}"
        done
    else
        echo -e "  • DRM nodes: ${YELLOW}none visible in this namespace${NC}"
    fi
    if echo "$pci" | grep -qi 'nvidia'; then
        echo -e "  • Discrete adapter: ${BOLD}NVIDIA GeForce (PRIME render offload)${NC}"
    elif echo "$pci" | grep -qiE 'amd|radeon'; then
        echo -e "  • Discrete/secondary: ${BOLD}AMD Radeon (DRI_PRIME)${NC}"
    else
        echo -e "  • Discrete adapter: ${YELLOW}not detected here${NC}"
    fi
}

print_env() {
    echo -e "\n${YELLOW}>>> Offload Environment:${NC}"
    echo -e "  • NVIDIA: ${CYAN}__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia __VK_LAYER_NV_optimus=NVIDIA_only${NC}"
    echo -e "  • AMD/APU hybrid: ${CYAN}DRI_PRIME=1${NC}"
    echo ""
    echo "export __NV_PRIME_RENDER_OFFLOAD=1"
    echo "export __GLX_VENDOR_LIBRARY_NAME=nvidia"
    echo "export __VK_LAYER_NV_optimus=NVIDIA_only"
    echo "export DRI_PRIME=1"
}

print_json() {
    local pci_count=0
    local has_nvidia=false
    local has_amd=false
    local pci
    pci=$(detect_vendor)
    if [ -n "$pci" ]; then
        pci_count=$(echo "$pci" | wc -l | tr -d ' ')
        if echo "$pci" | grep -qi 'nvidia'; then has_nvidia=true; fi
        if echo "$pci" | grep -qiE 'amd|radeon'; then has_amd=true; fi
    fi
    local drm_count=0
    if ls /dev/dri/card* >/dev/null 2>&1; then
        drm_count=$(ls -1 /dev/dri/card* 2>/dev/null | wc -l | tr -d ' ')
    fi
    printf '{"tool":"bobzzite-prime","pci_nodes":%s,"drm_cards":%s,"nvidia_detected":%s,"amd_detected":%s}\n' \
        "$pci_count" "$drm_count" "$has_nvidia" "$has_amd"
}

case "$ACTION" in
    status)
        echo -e "Action: ${CYAN}Probing Multi-GPU Topology & Active Offload${NC}"
        probe_topology
        ;;
    probe)
        echo -e "Action: ${CYAN}Scanning GPU Bus & Discrete Adapters${NC}"
        probe_topology
        ;;
    env)
        echo -e "Action: ${CYAN}Printing Offload Shell Bindings${NC}"
        print_env
        ;;
    offload)
        shift || true
        if [ "$#" -eq 0 ]; then
            echo "Usage: $0 offload <command> [args...]" >&2
            exit 1
        fi
        echo -e "Action: ${CYAN}Launching on Discrete GPU: $*${NC}"
        export __NV_PRIME_RENDER_OFFLOAD=1
        export __GLX_VENDOR_LIBRARY_NAME=nvidia
        export __VK_LAYER_NV_optimus=NVIDIA_only
        export DRI_PRIME=1
        exec "$@"
        ;;
    json)
        print_json
        ;;
    *)
        echo "Usage: $0 [status|probe|env|offload <cmd>|json]" >&2
        exit 1
        ;;
esac
