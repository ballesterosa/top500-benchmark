# Mixed Pi 4 / Pi 5 cluster (6 nodes, balanced ranks) - HPL result

**Result: 111.14 Gflops** (PASSED) - run on 2026-12-05

| | |
| --- | --- |
| Nodes | `pi5-m2` (Pi 5 8 GB, M.2 HAT), `pi5` (Pi 5 8 GB), `pi5-cm5-0` (CM5 8 GB Lite), `pi4` (Pi 400 4 GB), `pi4-cm4-0` (CM4 4 GB), `pi4-cm4-1` (CM4 4 GB) |
| Cores | 24 (4 per node) |
| MPI ranks | 15: 4 single-threaded ranks on each Pi 5, 1 rank with 4 BLIS threads on each Pi 4 |
| Network | Gigabit Ethernet. 3 nodes PoE+ powered, 3 on AC adapters |
| Cooling | Passive heatsinks with thermal pads on the CM4s and CM5, plus a desk fan blowing across the cluster |
| Other load | k3s stopped on all nodes (`k3s-killall.sh`) |
| BLAS | BLIS (master, `auto` config). Built with `-t pthreads` on the Pi 4s |
| MPI | MPICH 4.3.2 (ch3:nemesis) |
| HPL opts | `-flto=auto -O3` |
| HPL.dat | N=42583, NB=256, P=3, Q=5 |
| Wattage | ≤ 70 W (upper bound, see notes) |
| Gflops/W | ≥ 1.59 |

## How it was run

The opt-in heterogeneous layout ("Heterogeneous clusters" in the project README), with
`hosts-mixed-hybrid.ini`:

```ini
[cluster]
pi5-m2.local
pi5.local
pi5-cm5-0.local
pi4.local mpi_slots=1 blis_threads=4 blis_threading=pthreads
pi4-cm4-0.local mpi_slots=1 blis_threads=4 blis_threading=pthreads
pi4-cm4-1.local mpi_slots=1 blis_threads=4 blis_threading=pthreads

[cluster:vars]
hpl_ps=3
hpl_qs=5
```

BLIS and HPL were deleted and recompiled on the Pi 4s, then the setup play was run (setting every
node's CPU governor to `performance`), k3s was stopped, and the benchmark was run with the matrix
size pinned:

```bash
ansible-playbook -i hosts-mixed-hybrid.ini main.yml -K --tags setup,ssh
ansible-playbook -i hosts-mixed-hybrid.ini main.yml --tags benchmark -e hpl_matrix_gb=16.68
```

The inventory now pins the same N with `hpl_ram_fraction=0.565` on the Pi 5s instead of `-e`.

With this configuration, `ps` showed 4 `xhpl` processes at ~91–99% CPU on each Pi 5 and 1 process
at 214–241% (lifetime average) on each Pi 4, confirming the rank placement and BLIS threading.

## Notes

- About 79% of the sum of three single Pi 5 8 GB and three single CM4 results from the project
  README (3 x 35.169 + 3 x 11.433 = 140 Gflops).
- Shortly before this run, every node showed `throttled=0x0`, no swap in use and k3s inactive.
  Throttle state after the run was not recorded.
- **Wattage is an upper bound.** 70 W is the sum of about 50 W at the wall for the PoE+ switch and
  about 20 W for the three AC-powered nodes. The switch figure includes the switch's own draw and a
  Pi that is not part of the cluster, so the cluster itself used less.

## Problem size: a larger N was slower

N was sized as if each node held an equal share of the matrix, so a larger N would fit on the
Pi 4s. The local `config.yml` was changed to size N per host from each host's share of the ranks
(`mpi_slots`), which gave N=49060 (each Pi 5 holding ~4.8 GB of matrix). Both runs had k3s stopped and used P=3 x Q=5
on the same hardware:

| N | Gflops |
| --- | --- |
| 42583 | 111.14 |
| 49060 | 96.804 |

- After the N=49060 run, no node had swapped, throttled (`throttled=0x0`) or rebooted. (k3s had
  been using ~1.85 GB on `pi5-m2` before it was stopped.)
- The larger N was ~13% slower. The cause wasn't identified. The inventory pins the Pi 5s'
  `hpl_ram_fraction` (a per-host override added to the local `config.yml`) so N comes out at
  ~42583.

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

N      :   42583
NB     :     256
PMAP   : Row-major process mapping
P      :       3
Q      :       5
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
WR11C2R4       42583   256     3     5             463.19             1.1114e+02
HPL_pdgesv() start time Sat Dec  5 12:06:34 2026

HPL_pdgesv() end time   Sat Dec  5 12:14:18 2026

--------------------------------------------------------------------------------
||Ax-b||_oo/(eps*(||A||_oo*||x||_oo+||b||_oo)*N)=   3.20699627e-03 ...... PASSED
================================================================================

Finished      1 tests with the following results:
              1 tests completed and passed residual checks,
              0 tests completed and failed residual checks,
              0 tests skipped because of illegal input values.
--------------------------------------------------------------------------------

End of Tests.
================================================================================
```
