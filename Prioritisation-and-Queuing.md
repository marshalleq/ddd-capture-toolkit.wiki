# Prioritisation and Queuing

The toolkit runs every pipeline step through a single job queue. The queue decides **how many** things to run at once and **which CPU cores** each one runs on, so concurrent jobs don't trample each other's caches.

This page covers the scheduling model, the concurrent-decode cap, CPU pinning, and the configuration knobs.

---

## At a glance

| Layer | What it controls | Where it lives |
|---|---|---|
| Job types & categories | Whether a job is heavy I/O or light, used for per-storage limits | `job_queue_manager.py` `HEAVY_IO_JOBS` / `LIGHT_JOBS` |
| Storage-aware rules | How many heavy/light jobs run concurrently on the same disk | `SCHEDULING_RULES` |
| Decode cap | Maximum concurrent `vhs-decode` jobs (CPU-bound limit) | `JobQueueManager.get_max_concurrent_decodes()` |
| CPU affinity | Pins running decodes to disjoint L3-cache groups; re-affines non-decodes around them | `cpu_affinity.py` |

The scheduler applies them in that order. A queued decode is only started when (a) the storage-aware rule allows another light job on its source disk **and** (b) the decode cap isn't already hit.

---

## Job categories

```
HEAVY_IO_JOBS = {"tbc-export", "final-mux"}
LIGHT_JOBS    = {"vhs-decode", "lds-compress", "audio-align", "checksum"}
```

Heavy I/O jobs saturate disk bandwidth, so the scheduler refuses to run two of them on the same source disk simultaneously. Light jobs are algorithm-bound and can run many in parallel within the per-storage limits.

`compress-validate` is currently treated as light (it's mostly an I/O stream through `ld-ldf-reader`).

---

## Storage-aware rules

Each source location is classified once at startup:

```
STORAGE_TYPES = {
  "hdd1bpool": "hdd",
  "intel1tb":  "ssd",
  "nvme2tb":   "ssd",
}
```

Unknown locations default to the conservative `"default"` profile.

Per-storage concurrency caps:

| Storage | Normal (no heavy I/O running) | A heavy I/O job running |
|---|---|---|
| HDD | 4 light, 1 heavy | 2 light, 0 heavy |
| SSD / NVMe | 8 light, 1 heavy | 4 light, 0 heavy |
| default | 4 light, 1 heavy | 2 light, 0 heavy |

Rationale: on HDD, four parallel decodes were measured at ~16 fps total — beyond that, head-seek contention dominates. On SSDs each decode uses ~9% disk utilisation, so eight in flight is still comfortable for the disk.

These limits are **per source location**, not global. A decode on `nvme2tb` and another on `intel1tb` are independent for storage-rule purposes.

---

## The concurrent-decode cap

Beyond disk contention, decodes also need CPU. Each `vhs-decode` (with the toolkit's `-t 3`) runs four worker processes consuming roughly four physical cores. Concurrent decodes that share physical cores lose 30–50% per-decode fps to cache contention.

So in addition to the storage rule, the scheduler enforces a **global cap on concurrent decodes**:

```
cap = floor(physical_cores / 4)
```

On the development machine (AMD Ryzen 9 9950X3D, 16 physical cores) that resolves to **4**. On an 8-core box it would be 2; on a 32-core machine, 8.

Detection happens at WCC startup via `/sys/devices/system/cpu/.../cache/index3` (Linux only). On platforms without `/sys` the cap is `None` — no decode-specific limit is applied and scheduling defers entirely to the storage-aware rules.

### Overriding the cap

To set an explicit cap, edit `config/config.json`:

```json
"performance_settings": {
  "max_concurrent_decodes": 4
}
```

Or programmatically:

```python
from config import set_max_concurrent_decodes
set_max_concurrent_decodes(4)     # explicit cap
set_max_concurrent_decodes(None)  # clear override, use auto-detect
```

Lower the cap if you want CPU headroom for other work while decodes run. Raise it if you accept fps loss for more parallelism (e.g. on a 16-core machine, setting `6` lets the 5th and 6th decodes run, but the allocator won't be able to pin them to dedicated physical cores; expect contention).

The auto-detected value is what's used whenever the override is `null`.

---

## CPU affinity / pinning

When the cap allows the next decode to start, the toolkit doesn't just launch it — it **pins** the subprocess (and its multiprocessing children) to a specific set of physical cores. This is the win on chiplet-based CPUs (AMD Zen with separate CCDs, Intel hybrid with P/E clusters, anything with multiple L3 cache instances) where un-pinned worker threads bounce across cache boundaries and slow each other down.

### Discovery

At startup the toolkit parses `/sys/devices/system/cpu/cpu*/cache/index3/shared_cpu_list` and `/topology/thread_siblings_list` to build a list of **L3 groups**. Each group is a set of physical cores that share one L3 cache instance (typically one CCD on AMD).

Example, 9950X3D:
- **L3 group 0** — physical cores 0–7 (with SMT siblings 16–23). On X3D this is the V-Cache CCD: 96 MiB L3.
- **L3 group 1** — physical cores 8–15 (with SMT siblings 24–31). Standard CCD: 32 MiB L3.

SMT siblings are recorded but deliberately **not handed out** — a pinned job runs only on physical cores, so two threads never share execution units of the same physical core.

### Decode placement

The allocator's strategy:

1. Pick an empty L3 group if one exists (so each decode gets a dedicated L3 cache).
2. Otherwise, the least-occupied group.
3. If no full L3 group can fit the request, take whatever's free in the least-occupied group.

On a 9950X3D:

| Decode # | Cores | L3 cache |
|---|---|---|
| 1 | 0–3 | V-Cache CCD (96 MiB) |
| 2 | 8–11 | Standard CCD (32 MiB) |
| 3 | 4–7 | shares V-Cache CCD with decode 1 |
| 4 | 12–15 | shares standard CCD with decode 2 |
| 5+ | refused by the cap | — |

Pinning is applied via `os.sched_setaffinity` in a `subprocess.Popen` `preexec_fn`, so the child process is on its assigned cores from the moment it starts. The affinity is inherited by `vhs-decode`'s multiprocessing worker children.

### Non-decode pinning (dynamic)

Other CPU-heavy jobs — `lds-compress`, `tbc-export`, `audio-align`, `final-mux` — are pinned to **all physical cores not currently held by decodes**. So if a decode is running on cores 0–3, a compress kicked off afterwards runs only on cores 4–15.

The trickier case is when a non-decode is **already running** and a decode starts. The allocator handles this by re-affining the running non-decode's PID via `os.sched_setaffinity(pid, new_set)` — its allowed core set shrinks to exclude the new decode's cores. When the decode releases, the non-decode's set expands back. Decodes therefore always have exclusive cores, regardless of the order jobs started in.

If decodes saturate all physical cores, non-decodes fall back to the full physical-core set (they share with decodes — unavoidable at saturation, but it doesn't happen unless you've raised the decode cap above the topology can support).

`compress-validate` and `checksum` are intentionally **not pinned**: the former is I/O-bound, and the latter runs in-process (no subprocess to affine).

---

## Verifying what's actually pinned

The job-queue log (`logs/job_queue.log`) prints the topology snapshot at startup, and every pinned job logs the CPU set it was assigned:

```
CPU affinity allocator initialised:
2 L3 group(s), 16 physical cores total:
  L3 group 0: physical=[0, 1, 2, 3, 4, 5, 6, 7]; decode-held=[]; free=[0,1,2,3,4,5,6,7]
  L3 group 1: physical=[8, 9, 10, 11, 12, 13, 14, 15]; decode-held=[]; free=[8,9,10,11,12,13,14,15]
...
Pinning vhs-decode vhs-decode_1716623456_42 to physical CPUs [0, 1, 2, 3] (no SMT siblings)
Pinning lds-compress lds-compress_1716623501_43 to non-decode CPUs [4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
```

From a separate terminal, you can verify a running process's actual affinity:

```bash
for pid in $(pgrep -fa 'vhs-decode|ld-compress|tbc-video-export|ffmpeg|ld-ldf-reader' | awk '{print $1}'); do
  cmd=$(ps -p $pid -o comm=)
  cpus=$(taskset -cp $pid 2>/dev/null | awk -F': ' '{print $2}')
  echo "$cmd ($pid) → $cpus"
done
```

Each pinned process should report a small set (e.g. `0-3` for a decode). If you start or stop a decode, the non-decode jobs' affinity lines change — `taskset -cp <pid>` will show the new set.

---

## Configuration summary

In `config/config.json` under `performance_settings`:

| Key | Default | Effect |
|---|---|---|
| `max_concurrent_decodes` | `null` (auto) | Override the auto-detected decode cap. Integer ≥ 1, or `null` for auto. |
| `ffmpeg_threads` | `4` | Threads for `tbc-export` / `final-mux` ffmpeg. Lower for UI responsiveness; higher for export throughput. |
| `compress_use_gpu` | `false` | `ld-compress -a` (GPU/OpenCL) vs `-c` (CPU FLAC). |

Storage rules (`SCHEDULING_RULES`) and the cores-per-decode constant (`_CORES_PER_DECODE = 4`) are not currently exposed as config — change them in `job_queue_manager.py` if the defaults don't fit your hardware.

---

## What this is **not**

- **Not** a priority queue. Jobs are scheduled FIFO within their type, modulo the limits above.
- **Not** NUMA-aware. Single-socket consumer CPUs only have one NUMA node, so this hasn't mattered yet. Dual-socket EPYC would need additional logic.
- **Not** ETA-aware. The scheduler doesn't try to interleave long and short jobs for shortest total time; it just enforces the concurrency caps.

---

## Basis for these limits

The numbers in this page aren't guesses — they came out of a methodical pass through every workflow step on HDD, SATA SSD and NVMe storage, plus the cross-CCD cache observation that drove the cap-at-4 rule. The key findings:

- **HDD parallel-decode sweet spot:** 4 concurrent decodes @ ~4.0 FPS each = ~16 FPS total throughput (vs ~9.5 FPS for one). Beyond 4, head-seek contention dominates. → `SCHEDULING_RULES["hdd"]["normal"]["light"] = 4`.
- **Decode is algorithm-bound** (consistent ~9.5 FPS across storage types, ~7% CPU per job in `ps` but actually ~3.25 cores' worth across multiprocessing workers).
- **Export becomes CPU-bound on NVMe** (77% CPU, 9% disk util) where it was I/O-bound on SATA/HDD.
- **Final mux saturates SATA/HDD** (89–94% disk util) but is comfortable on NVMe.
- **CPU cap = `floor(cores / 4)`** comes from the observation that each `vhs-decode` consumes ~4 physical cores (3 workers + 1 main) and concurrent decodes lose meaningful per-job fps to L3 cache contention if they're not pinned to disjoint cache groups.

Full methodology, per-step measurements per storage type, and the gaps in the original analysis (no controlled before/after pinning benchmark) are in [[Performance Benchmarks]].

## Related pages

- [[Workflow Control Centre]] — how to queue jobs and read the matrix
- [[Pipeline Overview]] — what each step actually does
- [[Compress Validation]] — Tier 1/2/3 verification, which interacts with the queue via `compress-validate` jobs
- [[Checksums and Verification]] — how the auto-checksum hooks into the queue
- [[Performance Benchmarks]] — the measurements behind every limit on this page
