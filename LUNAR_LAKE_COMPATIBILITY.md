# Lunar Lake Xe2 140V Compatibility Report

**Status: FULLY COMPATIBLE**

This project was specifically designed and tested for the Intel Lunar Lake platform with the Arc 140V (Xe2) integrated GPU.

## Target Hardware

| Component | Specification |
|-----------|--------------|
| **CPU** | Intel Core Ultra 7 258V (Lunar Lake) — 4P + 4E cores |
| **GPU** | Intel Arc 140V (Xe2 / Battlemage) — 8 Xe2 cores |
| **GPU Device ID** | `8086:64a0` |
| **RAM** | 32GB LPDDR5x-8533 (on-package, shared with iGPU) |
| **Memory Bandwidth** | 136.5 GB/s (quad-channel) |

## Why It Works

1. **Vulkan GPU acceleration** — The correct compute API for Arc 140V iGPU (not CUDA/ROCm)
2. **xe driver support** — Proper kernel driver forcing (`xe.force_probe=64a0`) for Xe2 architecture
3. **llama.cpp from source** — Built with `-DGGML_VULKAN=ON` since Ollama lacks Intel iGPU Vulkan support
4. **Thread tuning** — Configured for Lunar Lake's 4P+4E core topology (8 threads)
5. **Memory-aware** — Models sized for ~24GB usable shared iGPU memory from 32GB system RAM

## Verified Performance (Arc 140V + Vulkan)

| Model | Tokens/sec | VRAM Usage |
|-------|-----------|------------|
| LFM2-24B-A2B | 20.7 tok/s | ~23.7GB |
| Qwen3.5-4B | 11.5 tok/s | ~2.8GB |
| Qwen3.5-35B-A3B | 9.5 tok/s | ~20GB |

## vLLM path on Lunar Lake (status 2026-11)

The tables above are the llama.cpp + Vulkan path. vLLM with the Intel XPU backend now runs the larger
models faster on the same hardware; the details live in the companion repo
[`llm-scaler/LUNAR_LAKE_COMPATIBILITY.md`](https://github.com/MegaStood/llm-scaler/blob/claude/check-lunar-lake-compatibility-CB5w6/LUNAR_LAKE_COMPATIBILITY.md)
and its `issues/` reports.

| Item | State |
|---|---|
| Working stack | upstream vLLM **v0.32.0** + vllm-xpu-kernels 0.1.15.4 + torch 2.14.0+xpu, eager mode (v0.33.0 has identical pins and is the next step; avoid `main`) |
| Resident ceiling | **~21 GiB** for weights + KV + activations on the 32 GB package |
| Measured (single stream) | Gemma 4 26B-A4B INT4 ~30 tok/s; Qwen3-Coder-30B-A3B sym INT4 gs32 18 tok/s; Qwen3.6-35B-A3B INT4 ~19 tok/s (27.7 with MTP k=2); GPT-OSS-20B MXFP4 ~23 tok/s |
| Rules | never `source /opt/intel/oneapi/setvars.sh` in the shell that runs vLLM on torch ≥ 2.11 (it causes oneDNN "Backends mismatch"); `export SYCL_UR_USE_LEVEL_ZERO_V2=0`; keep `--enforce-eager`; MoE checkpoints must be symmetric INT4 in GPTQ or compressed-tensors packing (AWQ-packed MoE does not work on XPU); `--no-enable-prefix-caching` with native MTP on Qwen3.5/3.6-class models |
| Recovery | crashed launches leak Level Zero shared memory: `sync && echo 3 \| sudo tee /proc/sys/vm/drop_caches`, reboot if that fails twice |

`scripts/claw-post-install-vllm.sh` in this repo builds the **legacy v0.14 native stack** (torch 2.10 + IPEX, which
did need oneAPI sourced at runtime). It is kept for reference; for the current stack use the upstream
`vllm/vllm-openai-xpu` image or the pins from vLLM's `requirements/xpu.txt`, as described in the llm-scaler doc.

## Lunar Lake-Specific Fixes Included

- WiFi D3Cold workaround (Intel iwlwifi bug on Lunar Lake)
- Sleep/wake handling for Lunar Lake kernel issues
- `nvtop` instead of `intel_gpu_top` (incompatible with xe driver)
- Correct BIOS settings (different from Meteor Lake A1M guides)

---

*Report generated: 2026-03-20; vLLM section added 2026-11-11*
