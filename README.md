# classroom-server-deploy

A reusable agent skill (`SKILL.md`) for safe, atomic deployments from **Windows PowerShell 5.1** to a **Linux Docker Compose** server over SSH on a local network.

## What It Prevents

- **Stalled deploys under disk I/O pressure:** Mandatory pre-flight `loadavg` and `D`-state process check before uploading or invoking Docker.
- **Corrupted files on flaky links:** Atomic `.new -> mv -f` uploads plus Python syntax checks (`py_compile`) and LF line-ending normalization.
- **PowerShell 5.1 SSH quoting & CRLF bugs:** Pipes Bash scripts safely via stdin with `tr -d '\r' | bash -s`.
- **Accidental database recreation / `.env` loss:** Preserves host-specific port bindings, never overwrites `.env`, and always uses `--no-deps`.
- **Root-owned bind-mount permission errors:** Documents using `docker exec` for container-owned directories.
- **Hardcoded secrets or IPs:** Uses placeholders (`<SERVER_HOST>`, `<REMOTE_DIR>`, `$env:DEPLOY_HOST`) and verifies LAN/SSH reachability in Step 0.

## Installation

### Project-scoped (Antigravity / `.agents/skills/`)
```powershell
git clone https://github.com/Poomwillbeprogrammer/classroom-server-deploy.git .agents/skills/classroom-server-deploy
```

### Or copy just `SKILL.md`
Place `SKILL.md` inside `.agents/skills/classroom-server-deploy/SKILL.md` (workspace) or `~/.gemini/config/skills/classroom-server-deploy/SKILL.md` (global).

## Usage

Set your target SSH alias or `user@host` in an environment variable or `~/.ssh/config` (do not commit private IPs or keys into the skill):

```powershell
$env:DEPLOY_HOST = "my-lab-server"
```

Then ask your coding agent to deploy or restart a service on the server — the skill guides it through:

1. **Step 0:** Resolve `$env:DEPLOY_HOST` / `~/.ssh/config`, check LAN reachability, and verify non-interactive SSH (`echo SSH_OK`).
2. **Step 1:** Check `/proc/loadavg` and `D`-state processes; abort if `loadavg > 15` with stalled disk commands.
3. **Step 2:** Upload atomically to `.new` and pipe Bash scripts cleanly from PowerShell 5.1.
4. **Step 3:** Diff/preserve server `docker-compose.yml` bindings, keep `.env` untouched, normalize CRLF, and run `py_compile`.
5. **Step 4:** Restart only the changed service (`--no-deps`), verify `/health` and logs, and stop stacks cleanly before reboot.

## License

[MIT](./LICENSE)
