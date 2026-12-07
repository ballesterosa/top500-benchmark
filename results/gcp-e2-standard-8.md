# GCP e2-standard-8 (AMD EPYC 7B12) - HPL result

**Result: 158.21 Gflops** (PASSED) - run on 2026-11-28

| | |
| --- | --- |
| Instance | Google Cloud `e2-standard-8` (KVM) |
| CPU | AMD EPYC 7B12 (Zen 2), 4 cores / 8 threads |
| RAM | 31 GB |
| OS | Ubuntu 24.04.5 LTS, kernel 7.0.0-1017-gcp |
| Kernel cmdline | `isolcpus=0-2` |
| BLAS | BLIS (master) |
| MPI | MPICH 4.3.2 (ch3:nemesis) |
| HPL opts | `-flto=auto -O3 -march=native -mtune=native` |
| HPL.dat | N=50004, NB=256, P=1, Q=4 |
| Wattage | n/a (cloud VM) |

## How it was run

The playbook compiled everything (`ansible-playbook main.yml --tags setup`). Then `HPL.dat` and
`cluster-hosts` were generated from `templates/`, and the benchmark was launched by hand so that the
4 ranks were pinned one per physical core. Without pinning, `isolcpus=0-2` would have confined
unpinned ranks to CPUs 3-7, where CPUs 3 and 7 are SMT siblings:

```bash
cd /opt/top500/tmp/hpl-2.3/bin/top500
taskset -c 0-7 /opt/top500/mpich/bin/mpirun -n 4 -bind-to core ./xhpl
```

Note: e2 instances don't guarantee sustained CPU performance, so results may vary between runs.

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

N      :   50004
NB     :     256
PMAP   : Row-major process mapping
P      :       1
Q      :       4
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
WR11C2R4       50004   256     1     4             526.88             1.5821e+02
HPL_pdgesv() start time Sat Nov 28 20:27:35 2026

HPL_pdgesv() end time   Sat Nov 28 20:36:22 2026

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=   3.52177024e-03 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
