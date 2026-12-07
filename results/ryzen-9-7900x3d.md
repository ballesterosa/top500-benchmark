# AMD Ryzen 9 7900X3D - HPL result

**Result: 629.72 Gflops** (PASSED) at **3.23 Gflops/W** - run on 2026-11-29

| | |
| --- | --- |
| CPU | AMD Ryzen 9 7900X3D (Zen 4), 12 cores / 24 threads |
| RAM | 64 GB |
| GPU | NVIDIA GeForce RTX 4090 (idle, not used by this benchmark) |
| OS | Arch Linux |
| BLAS | BLIS (master, `auto` config) |
| MPI | MPICH 4.3.2 (ch3:nemesis) |
| HPL opts | `-flto=auto -O3 -march=native -mtune=native` |
| HPL.dat | N=70717, NB=256, P=1, Q=12 |
| Wattage | 195 W mean at the wall (whole desktop, GPU idle, nothing else on the meter) |
| Gflops/W | 3.23 |

## How it was run

From a clean clone, on the machine itself (local inventory from `example.hosts.ini`):

```bash
sed -i 's/^hpl_opts: .*/hpl_opts: "-flto=auto -O3 -march=native -mtune=native"/' config.yml
sed -i 's/^  Qs: 4$/  Qs: 12/' config.yml
sed -i 's/ansible_processor_vcpus/ansible_processor_cores/' templates/mpi-node-config.j2
ansible-playbook main.yml --tags "setup,benchmark" -K
```

The template change starts one MPI process per physical core (12) instead of per thread (24).
The processes were not pinned to cores (`-bind-to core` was not used).

## Full output

```bash
================================================================================
HPLinpack 2.3  --  High-Performance Linpack benchmark  --   December 2, 2018
Written by A. Petitet and R. Clint Whaley,  Innovative Computing Laboratory, UTK
Modified by Piotr Luszczek, Innovative Computing Laboratory, UTK
Modified by Julien Langou, University of Colorado Denver
================================================================================

An explanation of the input/output parameters follows:
T/V    : Wall time / encoded variant.
N      : The order of the coefficient matrix A.
NB     : The partitioning blocking factor.
P      : The number of process rows.
Q      : The number of process columns.
Time   : Time in seconds to solve the linear system.
Gflops : Rate of execution for solving the linear system.

The following parameter values will be used:

N      :   70717
NB     :     256
PMAP   : Row-major process mapping
P      :       1
Q      :      12
PFACT  :   Right
NBMIN  :       4
NDIV   :       2
RFACT  :   Crout
BCAST  :  1ringM
DEPTH  :       1
SWAP   : Mix (threshold = 64)
L1     : transposed form
U      : transposed form
EQUIL  : yes
ALIGN  : 8 double precision words

--------------------------------------------------------------------------------

- The matrix A is randomly generated for each test.
- The following scaled residual check will be computed:
      ||Ax-b||_oo / ( eps * ( || x ||_oo * || A ||_oo + || b ||_oo ) * N )
- The relative machine precision (eps) is taken to be               1.110223e-16
- Computational tests pass if scaled residuals are less than                16.0

================================================================================
T/V                N    NB     P     Q               Time                 Gflops
--------------------------------------------------------------------------------
WR11C2R4       70717   256     1    12             374.41             6.2972e+02
HPL_pdgesv() start time Sun Nov 29 15:14:34 2026

HPL_pdgesv() end time   Sun Nov 29 15:20:49 2026

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=   2.27045524e-03 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
