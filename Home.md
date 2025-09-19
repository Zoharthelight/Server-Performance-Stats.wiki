Welcome to the Server-Performance-Stats detailed documentation

**Overview**
Server-stats.sh is a small, portable Bash script that collects basic Linux server performance statistics: CPU usage, memory usage, disk usage, and the top processes by CPU and memory. It can be used manually or scheduled with cron for lightweight monitoring.

**Features**
* Total CPU usage (computed from /proc/stat)
* Total memory usage (used vs total using MemAvailable when possible)
* Aggregate disk usage across mounted filesystems
* Top 5 processes by CPU and by memory
* Optional: OS, uptime, load average, logged-in users, failed login attempts (best-effort)

**Requirements**
* Any modern Linux system with Bash, awk, ps, df and access to /proc.
* No external dependencies required (no Python/Perl/other). Works with coreutils.

**Installation**
* Copy server-stats.sh into your repository (e.g., in a scripts/ folder).
* Make executable: chmod +x scripts/server-stats.sh.
* (Optional) Configure a cron job for recurring reports.

**Usage**
* Run the script directly:
_> ./scripts/server-stats.sh_

**Interpretation notes**
* CPU usage is sampled over 1 second — it’s a short snapshot and intended for quick health checks.
* Memory used is computed as MemTotal - MemAvailable which is a good indicator of memory pressure (it excludes reclaimable cache).
* Disk usage is aggregated across filesystems; adjust the script if you want per-filesystem details

**Troubleshooting**
* If Failed login attempts shows unknown (no readable log), the script could lack permission to read auth logs. Run the script as root or give the script read permission to the relevant log.
* Very old Linux kernels may not have MemAvailable in /proc/meminfo. The script has a fallback using MemFree+Buffers+Cached.
* Some embedded/very minimal systems may have a reduced set of df or ps features. Edit the script to match your platform's toolset if necessary

