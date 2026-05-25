# gpu-burn Tensor Core Power Fork

This fork keeps the original command line:

```bash
./gpu_burn -tc -m 100% 100
```

Behavior change:

- `-tc` still enables Tensor Core GEMM through cuBLAS.
- A hidden auxiliary CUDA `powerFiller` kernel is launched on a non-blocking stream.
- Reported `Gflop/s` is still calculated from Tensor Core GEMM only.
- The auxiliary kernel is not included in the displayed `Gflop/s`; it only helps raise board power draw.

Tuning:

```bash
GPU_BURN_TC_POWER_ROUNDS=2048 ./gpu_burn -tc -m 100% 100
GPU_BURN_TC_POWER_ROUNDS=4096 ./gpu_burn -tc -m 100% 100
GPU_BURN_TC_POWER_ROUNDS=8192 ./gpu_burn -tc -m 100% 100
```

Default:

```text
GPU_BURN_TC_POWER_ROUNDS=4096
```

Main modified files:

- `gpu_burn-drv.cpp`
- `compare.cu`
- `README.md`

Build:

```bash
make clean
make COMPUTE=120
```

Use the correct `COMPUTE` value for your CUDA toolkit and GPU. If unsure, start with the value that already works in your environment.
