# Results

| System | Gflops | Watts | Gflops/W | Upfront cost[3] | Cost per year[5] | Date | Details |
| -------- | -------- | ------- | ---------- | --------------- | ---------------- | ------ | --------- |
| NVIDIA GeForce RTX 4090 (NVIDIA HPL) | 1,194 | ~100 W* | ~11.9* | ~$2,860 | ~$212* | 2026-11-29 | [rtx-4090-nvidia-hpl.md](rtx-4090-nvidia-hpl.md) |
| AMD Ryzen 9 7900X3D (12 cores) | 629.72 | 195 W[2] | 3.23[2] | ~$1,260 | ~$229 | 2026-11-29 | [ryzen-9-7900x3d.md](ryzen-9-7900x3d.md) |
| GCP e2-standard-8 (AMD EPYC 7B12) | 158.21 | n/a (cloud VM) | - | $0 | ~$2,348 | 2026-11-28 | [gcp-e2-standard-8.md](gcp-e2-standard-8.md) |
| MacBook Pro 14" (Apple M1 Pro, 8 cores) | 139.77 | 25 W | 5.59 | ~$1,999[4] | ~$29 | 2026-11-29 | [macbook-pro-m1-pro.md](macbook-pro-m1-pro.md) |
| Mixed Pi 4 / Pi 5 cluster (6 nodes, balanced ranks, Pi 4s overclocked) | 114.16 | <= 80 W[1] | >= 1.43[1] | ~$655 | <= ~$94[1] | 2026-12-05 | [pi-cluster-mixed-6-node-balanced-pi4-oc.md](pi-cluster-mixed-6-node-balanced-pi4-oc.md) |
| Mixed Pi 4 / Pi 5 cluster (6 nodes, balanced ranks) | 111.14 | <= 70 W[1] | >= 1.59[1] | ~$655 | <= ~$82[1] | 2026-12-05 | [pi-cluster-mixed-6-node-balanced.md](pi-cluster-mixed-6-node-balanced.md) |

\* GPU board power only, from one `nvidia-smi` sample during the run. It excludes the CPU, RAM,
motherboard and PSU losses, so it overstates efficiency compared with wall-power figures.

[1] Upper bound: wall power of the PoE+ switch (3 nodes, the switch itself and one Pi that isn't in
the cluster) plus the 3 AC-powered nodes. At stock clocks that was about 50 W + 20 W. So Gflops/W
is a lower bound and cost per year an upper bound.

[2] Mean wall power of the whole desktop (including the idle RTX 4090) during the run, with nothing
else on the meter.

[3] Rough estimates, so treat them as approximate.

- **Desktop (no GPU), ~$1,260:** estimated 2023 purchase prices. Ryzen 9 7900X3D ~$450 (launched at
  $599 in early 2023 and fell to ~$400–450 later that year), 64 GB DDR5 ~$190, B650 Plus WiFi
  motherboard ~$200, 2 TB NVMe SSD ~$100, PSU ~$160, case ~$100, cooler ~$60. Bought new in late
  2026, the same build would cost about $2,150, mostly because 64 GB of DDR5 had risen to ~$1,000
  in the DRAM shortage.
- **RTX 4090 system, ~$2,860:** the desktop above (~$1,260) plus the RTX 4090 at its $1,599 launch
  MSRP.
- **Pis (boards only):** new list prices in late 2026. Pi 5 8 GB ~$130, CM5 8 GB Lite ~$165,
  CM4 4 GB ~$85, Pi 4 2 GB ~$65, Pi 400 $60. Cluster rows multiply each board's price by its count:
  the 6-node cluster is 2 x $130 + $165 + 2 x $85 + $60 = $655. These figures
  don't include CM4/CM5 carrier boards, PoE+ HATs, the M.2 HAT, SD cards, coolers or the PoE+ switch.

[4] Launch price of the base 14" M1 Pro (8-core CPU, 16 GB, 512 GB) in October 2021, not a 2026 used price.

[5] Running 24/7 for a year. Owned hardware uses Seattle City Light's residential energy charge of
~13.4 cents / kWh at the measured wattage. The GCP figure is the on-demand list price in us-central1
(~$0.268/hr x 8,760 hrs), excluding disk and egress. A 1-year commitment brings it to ~$1,480 and a
3-year commitment to ~$1,060. Rows without a wall-power measurement are left blank, except the RTX 4090 row. That one uses an
estimated 181 W: the ~100 W GPU board power plus the desktop's 81 W idle baseline. It's a rough
figure, not a wall measurement under load.

## Notes

- **The GPU result** comes from NVIDIA's HPL build (`hpc-benchmarks` container). All other results
  use this repo's CPU build (HPL 2.3 + BLIS + MPICH).
- **Wattage:** Gflops/W is filled in only where a power reading exists. The Ryzen figure is a clean
  desktop-only wall measurement. The Pi cluster figure is an upper bound (see [1]).
  The GPU figure is board power only, so it isn't comparable with wall-power numbers.
- **Archived Pi results:** earlier Pi runs with known problems (k3s running, thermal throttling, an unstable overclock,
  undersized problem size) are kept in [archive/](archive/) for reference. They are not comparable
  with the results above.
