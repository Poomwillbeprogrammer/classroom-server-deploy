---
name: classroom-server-deploy
description: >-
  Safe deployment and recovery runbook for pushing code and configs from
  Windows PowerShell 5.1 to a Linux Docker server over SSH on a local network.
  Use when resolving target host reachability, uploading Python/HTML/config
  files atomically, restarting individual Docker Compose services without
  disrupting databases, or aborting safely during high loadavg / disk I/O stalls.
---

# Safe Docker Server Deploy (Windows PowerShell 5.1 -> Linux)

Use placeholders or environment variables instead of hardcoding private IPs,
usernames, passwords, or API keys:

- `<SERVER_HOST>` — SSH host alias from `~/.ssh/config` or `<user>@<ip>` (prefer `$env:DEPLOY_HOST`)
- `<REMOTE_DIR>` — Remote Compose project directory (e.g., `~/app-stack`)
- `<APP_SERVICE>` / `<APP_CONTAINER>` — Target application service/container
- `<DB_CONTAINER>` — Database container that must not be accidentally recreated
- `<APP_PORT>` / `<HEALTH_PORT>` — Application API and sibling healthcheck ports

## Step 0: Resolve Target Host & Verify LAN Reachability

1. Resolve `<SERVER_HOST>` from `$env:DEPLOY_HOST`, the user's request, or `~/.ssh/config` (never guess credentials or subnets):
```powershell
$target = if ($env:DEPLOY_HOST) { $env:DEPLOY_HOST } else { "<SERVER_HOST>" }
$sshOpts = @(
  "-o", "ConnectTimeout=8",
  "-o", "ServerAliveInterval=4",
  "-o", "ServerAliveCountMax=2",
  "-o", "BatchMode=yes"
)
```
2. Optional LAN/ICMP probe when `$target` is a raw IP or hostname (skip ICMP if blocked by firewall or if using an SSH alias with `HostName`):
```powershell
$probeHost = (ssh -G $target | Select-String '^hostname\s+(.+)$').Matches.Groups[1].Value
if ($probeHost) {
  Test-Connection -ComputerName $probeHost -Count 2 -Quiet
}
```
3. Verify non-interactive SSH connectivity before making any changes:
```powershell
ssh @sshOpts $target "echo SSH_OK"
```
- If `SSH_OK` fails (timeout, unreachable LAN, missing SSH key, or host key mismatch), **stop and report**. Do not bypass host-key checks or disable authentication controls.

## Step 1: Pre-Flight Load & Disk I/O Stall Gate (Mandatory)

Run before any `scp` or `docker` command:
```powershell
ssh @sshOpts $target "cat /proc/loadavg; ps -eo pid,stat,comm | grep ' D' | head -n 5 || true"
```
- **Normal:** Moderate `loadavg` matching active CPU workloads (e.g., computer vision inference containers) with **0 `D`-state (uninterruptible sleep) processes**.
- **Abort immediately** if `loadavg > 15` and filesystem commands (`ls`, `scp`, `docker`) hang while an HTTP health endpoint still responds. That indicates a **disk or RAID controller I/O stall**. Do not pile extra writes or container recreations onto the host; report and wait for safe recovery/reboot.

## Step 2: Atomic Upload & PowerShell 5.1 Safe Piping

Always upload to a temporary `.new` file first, verify it, then replace atomically with `mv -f` (prevents truncated files if SSH drops or disk stalls):
```powershell
scp @sshOpts "<local-file>" "${target}:<REMOTE_DIR>/<remote-path>.new"
```

When sending multi-line Bash commands from **Windows PowerShell 5.1** over `ssh`:
- **Never** rely on nested double quotes inside `ssh` arguments (`ssh.exe` strips them on Windows).
- Pipe clean LF (`\n`) script text via stdin and strip `\r` remotely:
```powershell
$script = @'
set -euo pipefail
cd <REMOTE_DIR>
mv -f <remote-path>.new <remote-path>
'@
($script -replace "`r`n", "`n") | ssh @sshOpts $target "tr -d '\r' | bash -s"
```

## Step 3: Preserve Server-Specific Configs, Bindings & Permissions

- **Never overwrite `.env`** with local templates or placeholder secrets.
- **Preserve host-specific `docker-compose.yml` port bindings** (e.g., explicit host-IP bindings used by sibling containers or external services) before moving `docker-compose.yml.new` into place. Diff the old and new files first.
- **Normalize scripts and validate syntax** before restarting:
  - Strip CR line endings: `sed -i 's/\r$//' <file>`
  - Restore execute bit on shell scripts: `chmod +x <script.sh>`
  - Syntax-check Python files: `python3 -m py_compile <file.py>` (or run inside the container if host Python lacks dependencies)
- **Root-owned bind mounts:** Directories created by Docker containers (e.g., `<REMOTE_DIR>/logs/`) are often owned by `root:root`. Create subdirectories via `docker exec <APP_CONTAINER> mkdir -p /app/logs/<subdir>` instead of running `mkdir` as an unprivileged SSH user.

## Step 4: Targeted Restart, Verification & Graceful Shutdown

1. Restart **only** the component that changed:
   - **Static/HTML bind-mounted assets:** No container restart needed.
   - **Python/application code:** `docker restart <APP_CONTAINER>`
   - **Compose changes for app service only:** `docker compose up -d --no-deps <APP_SERVICE>` (always pass `--no-deps` so `<DB_CONTAINER>` is never unexpectedly recreated).
2. Verify live endpoints and recent logs:
```bash
curl -sS --max-time 5 http://localhost:<APP_PORT>/health
docker logs --tail 20 <APP_CONTAINER>
```
3. Before a planned host reboot or poweroff, stop Docker stacks cleanly (for example via a dedicated `safe-stop-docker.sh` script or systemd shutdown hook) to flush database buffers and prevent interrupted writes.
