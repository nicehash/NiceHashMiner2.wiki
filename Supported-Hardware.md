# NiceHash Miner 2 hardware support:

## CPU
Supports CPUs with **AES and SSE42** features/instruction sets. There are no plans to support CPUs without these features/instruction sets.

## NVIDIA
Supports desktop GPUs with **CUDA Compute capability 5.0 and above** ([check your GPUs Compute capability here](https://en.wikipedia.org/wiki/CUDA)). Tested and works with gaming GPUs, non-gaming and mobile GPUs might work correctly or with degraded performance or not at all.

**There are no plans to support GPUs that have CUDA Compute capability below 5.0**.

### NVIDIA GPU supported but not detected
In order for NiceHash Miner to detect your GPU NVIDIA drivers **387.26 or newer** need to be installed.

## Hardware not supported?
If your hardware isn't supported you may consider trying the community [NiceHashMinerLegacy](https://github.com/nicehash/NiceHashMinerLegacy).

## AMD
From version 2.0.1.0 on, AMD video cards are not supported anymore. Please, use [NiceHashMinerLegacy](https://github.com/nicehash/NiceHashMinerLegacy) instead.