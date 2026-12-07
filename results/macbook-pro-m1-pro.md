# MacBook Pro 14" (M1 Pro, 8-core) - HPL result

**Result: 139.77 Gflops** (PASSED) at **5.59 Gflops/W** - run on 2026-11-29

| | |
| --- | --- |
| Machine | MacBook Pro 14" (MacBookPro18,3) |
| CPU | Apple M1 Pro, 8 cores (6 performance + 2 efficiency) |
| RAM | 16 GB unified memory |
| OS | macOS 27.2.1 (native, not Docker) |
| BLAS | BLIS (master, `auto` config) |
| MPI | MPICH 4.3.2 (ch3:nemesis) |
| HPL opts | `-flto=auto -O3` |
| HPL.dat | N=36119, NB=256, P=1, Q=8 |
| Wattage | 25 W |
| Gflops/W | 5.59 |

## How it was run

On the Mac itself, with a local inventory (`hosts-local.ini`: `127.0.0.1 ansible_connection=local`,
`hpl_ps=1`, `hpl_qs=8`) and macOS overrides passed as extra vars (`local-mac.yml`):

```bash
ansible-playbook -i hosts-local.ini main.yml -e @local-mac.yml --tags "setup,benchmark" -K
```

`local-mac.yml` sets `ssh_user_home: /Users/username`, `ssh_group`/`hpl_root_group: staff`,
and `compile_nproc: 8` (Ansible facts on Darwin have no `processor_nproc`).

## Notes

- One MPI process per core, 8 in all, so the 2 efficiency cores carry the same share of the matrix
  as the 6 performance cores. A 6-process run (P=1, Q=6) might score differently.
- Time to solve: 224.77 s.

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

N      :   36119
NB     :     256
PMAP   : Row-major process mapping
P      :       1
Q      :       8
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
WR11C2R4       36119   256     1     8             224.77             1.3977e+02
HPL_pdgesv() start time Sun Nov 29 19:30:09 2026

HPL_pdgesv() end time   Sun Nov 29 19:33:54 2026

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=   2.54668546e-03 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
