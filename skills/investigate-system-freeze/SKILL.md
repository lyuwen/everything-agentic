---
name: investigate-system-freeze
description: Use this skill when the user asks to investigate a system freeze, memory exhaustion, severe lag, crashing, or OOM (Out Of Memory) events. Make sure to use this skill whenever the user mentions a node or system freezing, crashing, or becoming unresponsive, to follow a rigorous operational procedure to pinpoint the root cause (especially when standard tools like `top` are purged post-crash).
---

# Investigate System Freeze

This skill provides a structured operational methodology to pinpoint the root cause of massive memory exhaustion and system freezes, particularly when standard process tables have been purged due to a crash or reboot.

## 1. Confirm the Freeze Signature and Timing
Check `/var/log/syslog`, `/var/log/kern.log`, or use `journalctl -b -1` to find logs indicating memory pressure.
- Look for "Under memory pressure, flushing caches" or OOM killer action right before logging ceased to identify the exact minute of the freeze.
- Confirm if the system spiked its load average extremely high (e.g., >300) before crashing, dropping into heavy cache thrashing.

## 2. Review Historical Resource Utilization
Ensure the system was actually out of memory (not just CPU locked).
- Use `sar -r -f /var/log/sysstat/sa<DD>` substituting the day of the crash.
- Map the memory climb (e.g., from 39% to 97%) across a multi-hour window to pinpoint exactly when the exhaustion began.

## 3. Identify High-Memory Processes via Archives
Check Performance Co-Pilot (PCP) or atop archives, as `top` is unavailable post-crash.
- Use `pmlogsummary` on the day's archive to locate processes with massive peak memory footprints (`proc.memory.rss`):
  `pmlogsummary /var/log/pcp/pmlogger/<hostname>/<archive> proc.memory.rss | sort -n | tail -n 20`
- Make note of massive allocations (e.g. 109GB) and their unique Process IDs (PIDs) pointing to the leak footprint.

## 4. Track Down Command Line Context
Linux purges `/proc/<pid>/cmdline` upon crash, making identifying specific scripts difficult. To trace back PIDs:
- Check if PCP captured command line strings via `proc.psinfo.psargs`.
- If unavailable, cross-reference the exact timing of the memory climb with user console histories:
  `grep -E "nohup|&" /root/.bash_history /home/*/.bash_history`
- Look for long-running scripts, cron jobs, or unconstrained deployments started precisely during the timeframe in question. Search iteratively across `~/.bash_history` for script invocations (e.g., `grep_search` for `.py` files in bash history).

## 5. Audit Candidate Code Logic for Memory Exhaustion Vectors
Once you suspect specific scripts mapping to the execution timelines, use `view_file` to review their source logic. Common leak vectors include:
- **Massive In-Memory Aggregation:** Logic that sequentially iterates through huge databases (like pandas dataframes, SQLite structures, or GBs of JSONL files) and appends all parsed rows into a single in-memory list (`all_rows.append()`).
- **Unbounded Multiprocessing:** Python's `ProcessPoolExecutor(max_workers=multiprocessing.cpu_count())` running on hardware with extreme core counts (e.g. 64 or 128 CPUs). If each worker extracts a huge state array, returning all parallel outputs back to the main process will create an instant exponential RAM duplication spike.

## 6. Audit System Integrations and Scalability Configurations
Containers that auto-scale based on cores can silently exhaust host RAM alongside local scripts.
- Use `docker ps -a` or container registries to check running services during the crash.
- Verify applications (like GitLab CE spawning Puma workers) have explicit `--memory` limits set in Docker. Uncapped processes that spawn identical background HTTP workers up to the full host thread count (256+ threads) can quickly run a server entirely out of swap space.
