# Mixed Pi 4 / Pi 5 cluster (6 nodes, balanced ranks, Pi 4s overclocked) - HPL result

**Result: 114.16 Gflops** (PASSED) - run on 2026-12-05

| | |
| --- | --- |
| Nodes | `pi5-m2` (Pi 5 8 GB, M.2 HAT), `pi5` (Pi 5 8 GB), `pi5-cm5-0` (CM5 8 GB Lite), `pi4` (Pi 400 4 GB), `pi4-cm4-0` (CM4 4 GB), `pi4-cm4-1` (CM4 4 GB) |
| Clocks | Pi 5s at stock (2400 MHz). Pi 4s overclocked: `arm_freq=2000`, `over_voltage=6` (stock 1500 on the CM4s, 1800 on the Pi 400) |
| Cores | 24 (4 per node) |
| MPI ranks | 15: 4 single-threaded ranks on each Pi 5, 1 rank with 4 BLIS threads on each Pi 4 |
| Network | Gigabit Ethernet. 3 nodes PoE+ powered, 3 on AC adapters |
| Cooling | Passive heatsinks with thermal pads on the CM4s and CM5, plus a desk fan blowing across the cluster |
| Other load | k3s stopped on all nodes (`k3s-killall.sh`) |
| BLAS | BLIS (master, `auto` config). Built with `-t pthreads` on the Pi 4s |
| MPI | MPICH 4.3.2 (ch3:nemesis) |
| HPL opts | `-flto=auto -O3` |
| HPL.dat | N=42583, NB=256, P=3, Q=5 |
| Wattage | ≤ 80 W (upper bound, see notes) |
| Gflops/W | ≥ 1.43 |

## How it was run

Same configuration as [pi-cluster-mixed-6-node-balanced.md](pi-cluster-mixed-6-node-balanced.md)
(111.14 Gflops at stock clocks), with the Pi 4s overclocked using the repo's `overclock-pi.yml`:

```bash
ansible-playbook -i hosts-mixed-hybrid.ini overclock-pi.yml -K --limit 'pi4*' -e pi_arm_freq=2000 -e pi_over_voltage=6
```

(An attempt with the Pi 5s also overclocked to 2800 MHz throttled and was archived, see
[archive/pi-cluster-mixed-6-node-balanced-overclocked.md](archive/pi-cluster-mixed-6-node-balanced-overclocked.md).
The Pi 5s were then reverted to stock with `-e pi_arm_freq=2400 -e pi_over_voltage_delta=0`.)

Then k3s was stopped, the setup play was run, and the benchmark was run with the inventory pinning
N (`hpl_ram_fraction=0.565` on the Pi 5s):

```bash
ansible-playbook -i hosts-mixed-hybrid.ini main.yml -K --tags setup,ssh
ansible-playbook -i hosts-mixed-hybrid.ini main.yml --tags benchmark
```

## Notes

- **+2.7% over stock** (114.16 against 111.14 Gflops) for about 10 W more at the wall, so
  efficiency dropped from ≥ 1.59 to ≥ 1.43 Gflops/W. A 33% clock increase on the Pi 4s gave only a
  small gain, so they weren't the main bottleneck at stock clocks.
- State straight after the run: every node `throttled=0x0`, k3s inactive, no swap, CPU governor
  `performance`, `arm_freq` 2400 on the Pi 5s and 2000 on the Pi 4s. Temperatures 36–55 °C.
- **Wattage is an upper bound.** About 80 W in total: the PoE+ switch at the wall (3 nodes, the
  switch's own draw and a Pi that is not part of the cluster) plus the three AC-powered nodes.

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
WR11C2R4       42583   256     3     5             450.94             1.1416e+02
HPL_pdgesv() start time Sat Dec  5 12:39:48 2026

HPL_pdgesv() end time   Sat Dec  5 12:47:19 2026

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
