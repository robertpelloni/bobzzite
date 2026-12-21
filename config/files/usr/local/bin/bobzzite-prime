#!/usr/bin/env bash
# ==============================================================================
# Bobzzite OS - Dynamic Multi-GPU & PRIME Render Offload Engine
# ==============================================================================
# Probes integrated (iGPU) and discrete (dGPU) adapters and configures
# dynamic PRIME render delegation for games and Godot 4 sessions.
#
# Usage:
#   bobzzite-prime status
#   bobzzite-prime env
#   bobzzite-prime offload <command> [args...]
#   bobzzite-prime json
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

detect_gpus() {
    GPU_LIST=""
    if command -v lspci >/dev/null 2>&1; then
        GPU_LIST=$(lspci -nn 2>/dev/null | grep -iE 'vga|3d controller|display controller' || true)
    fi
    if [ -z "$GPU_LIST" ]; then
        for node in /dev/dri/card* /dev/dri/renderD*; do
            if [ -e "$node" ]; then
                GPU_LIST="${GPU_LIST}${GPU_LIST:+$'\n'}${node}"
            fi
        done
    fi
    if [ -z "$GPU_LIST" ]; then
        GPU_LIST="No discrete GPU topology detected (single-GPU or containerized render node)"
    fi
}

has_nvidia() {
    echo "$GPU_LIST" | grep -qi nvidia
}

card_count() {
    local n=0
    for node in /dev/dri/card*; do
        if [ -e "$node" ]; then
            n=$((n + 1))
        fi
    done
    echo "$n"
}

offload_protocol() {
    if detect_cached_has_nvidia; then
        echo "nvidia-prime"
    elif [ "$(card_count)" -ge 2 ]; then
        echo "dri-prime"
    else
        echo "direct"
    fi
}

CACHED_NVIDIA=""
detect_cached_has_nvidia() {
    if [ -z "$CACHED_NVIDIA" ]; then
        if has_nvidia; then
            CACHED_NVIDIA="yes"
        else
            CACHED_NVIDIA="no"
        fi
    fi
    [ "$CACHED_NVIDIA" = "yes" ]
}

cmd_status() {
    detect_gpus
    echo -e "${BOLD}${BLUE}=== Bobzzite OS Multi-GPU & PRIME Offload ===${NC}"
    echo -e "\n${YELLOW}>>> Detected GPU Topology:${NC}"
    echo "$GPU_LIST" | while IFS= read -r line; do
        echo -e "  • ${CYAN}${line}${NC}"
    done
    echo -e "\n${YELLOW}>>> Active Offload Protocol:${NC}"
    case "$(offload_protocol)" in
        nvidia-prime)
            echo -e "  • Protocol : ${GREEN}NVIDIA PRIME Render Offload${NC}"
            echo -e "  • GLX      : ${CYAN}__GLX_VENDOR_LIBRARY_NAME=nvidia${NC}"
            echo -e "  • Vulkan   : ${CYAN}__VK_LAYER_NV_optimus=NVIDIA_only${NC}"
            ;;
        dri-prime)
            echo -e "  • Protocol : ${GREEN}Mesa DRI_PRIME Hybrid Offload${NC}"
            echo -e "  • Routing  : ${CYAN}DRI_PRIME=1 (secondary render node)${NC}"
            ;;
        *)
            echo -e "  • Protocol : ${GREEN}Direct Render (single GPU)${NC}"
            ;;
    esac
}

cmd_env() {
    detect_gpus
    case "$(offload_protocol)" in
        nvidia-prime)
            echo "export __NV_PRIME_RENDER_OFFLOAD=1"
            echo "export __GLX_VENDOR_LIBRARY_NAME=nvidia"
            echo "export __VK_LAYER_NV_optimus=NVIDIA_only"
            ;;
        dri-prime)
            echo "export DRI_PRIME=1"
            ;;
        *)
            echo "# Single-GPU direct render: no offload variables required."
            ;;
    esac
}

cmd_offload() {
    shift
    if [ "$#" -eq 0 ]; then
        echo "Usage: $0 offload <command> [args...]" >&2
        exit 1
    fi
    detect_gpus
    case "$(offload_protocol)" in
        nvidia-prime)
            env __NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia __VK_LAYER_NV_optimus=NVIDIA_only "$@"
            ;;
        dri-prime)
            env DRI_PRIME=1 "$@"
            ;;
        *)
            exec "$@"
            ;;
    esac
}

cmd_json() {
    detect_gpus
    local proto
    proto="$(offload_protocol)"
    local gpu_json
    gpu_json=$(echo "$GPU_LIST" | sed 's/"/\\"/g' | awk '{printf "%s%s", (NR>1?", ":""), "\"" $0 "\""}')
    echo "{"
    echo '  "tool": "bobzzite-prime",'
    echo '  "protocol": "'"$proto"'",'
    echo '  "gpus": ['"$gpu_json"'],'
    case "$proto" in
        nvidia-prime)
            echo '  "env": {"__NV_PRIME_RENDER_OFFLOAD": "1", "__GLX_VENDOR_LIBRARY_NAME": "nvidia", "__VK_LAYER_NV_optimus": "NVIDIA_only"}'
            ;;
        dri-prime)
            echo '  "env": {"DRI_PRIME": "1"}'
            ;;
        *)
            echo '  "env": {}'
            ;;
    esac
    echo "}"
}

case "$ACTION" in
    status)
        cmd_status
        ;;
    env)
        cmd_env
        ;;
    offload)
        cmd_offload "$@"
        ;;
    json)
        cmd_json
        ;;
    help|-h|--help)
        echo "Usage: $0 [status|env|offload <command> [args...]|json]"
        ;;
    *)
        echo "Usage: $0 [status|env|offload <command> [args...]|json]" >&2
        exit 1
        ;;
esac
