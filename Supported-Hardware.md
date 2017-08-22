# NiceHash Miner 2 hardware support:

## CPU:
Supports CPUs with **AES and SSE42** features/instruction sets. There are no plans to support CPUs without these features/instruction sets.

## NVIDIA
Supports desktop GPUs with **CUDA Compute capability 5.0 and above** (so only Maxwell or Pascal [check your GPU here](https://en.wikipedia.org/wiki/CUDA)). Tested and works with gaming GPUs, non-gaming and mobile GPUs might work correctly or with degraded performance or not at all. There are no plans to support GPUs that have CUDA Compute capability below 5.0.

## AMD
GCN1+ and some older GPUs (TODO)