# NVIDIA GeForce RTX 4090 (NVIDIA HPL) - HPL result

**Result: 1,194 Gflops** (PASSED) - run on 2026-11-29

> This uses NVIDIA's own GPU-accelerated HPL build (HPL-NVIDIA 26.2.1, based on HPLinpack 2.1),
> not this repo's CPU build. It is still a full FP64 HPL run, not HPL-MxP.

| | |
| --- | --- |
| GPU | NVIDIA GeForce RTX 4090 (Ada, SM 8.9), 128 SMs, 24 GB, peak clock 2520 MHz |
| Host | AMD Ryzen 9 7900X3D, 64 GB RAM, Arch Linux |
| Driver | 620.73.04 (CUDA 13.5) |
| Container | `nvcr.io/nvidia/hpc-benchmarks:26.02.01` |
| HPL.dat | N=40960, NB=512 and 1024, P=1, Q=1 |
| Result shown | NB=1024 |
| GPU memory used | ~18.2 GB (`xhpl`) |
| Wattage | ~100 W GPU board power (one `nvidia-smi` sample during the run, GPU only, not wall power) |
| Gflops/W | ~11.9 (GPU board power only) |

The RTX 4090 isn't on NVIDIA's supported list for this container (Ampere, Hopper and Blackwell),
but it ran.

The 4090's theoretical FP64 peak is 128 SMs x 4 FLOP/clock x 2.52 GHz = 1.29 Tflops, so this result
is about 92% of peak.

## How it was run

```bash
sudo docker run --rm -it --gpus all --ipc=host \
  --ulimit memlock=-1 --ulimit stack=67108864 \
  -v ~/hpl-gpu:/my-dat \
  nvcr.io/nvidia/hpc-benchmarks:26.02.01 bash

# inside the container, in the directory containing hpl.sh:
HPL_USE_NVSHMEM=0 ./hpl.sh --dat /my-dat/HPL.dat
```

`HPL.dat` was based on this repo's `templates/HPL.dat.j2`, with the values above. HPL-NVIDIA ignores
the broadcast, panel factorization, look-ahead, L1/U layout, equilibration and alignment parameters.

## Output (NB=1024 result; the NB=512 result was not recorded)

```bash
================================================================================
T/V                N    NB     P     Q         Time          Gflops (   per GPU)
--------------------------------------------------------------------------------
WR0            40960  1024     1     1        38.36       1.194e+03 ( 1.194e+03)

HPL_pdgesv() start time Sun Nov 29 20:43:03 2026
HPL_pdgesv() end time   Sun Nov 29 20:43:41 2026

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=   0.000456048651 ...... PASSED
||Ax-b||_oo  . . . . . . . . . . . . . . . . . = 0.0000000004207190
||A||_oo . . . . . . . . . . . . . . . . . . . = 10363.7719041832751827
||x||_oo . . . . . . . . . . . . . . . . . . . = 19.5745538129235470
||b||_oo . . . . . . . . . . . . . . . . . . . = 0.4999724873181534
================================================================================

Finished      2 tests with the following results:
              2 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
