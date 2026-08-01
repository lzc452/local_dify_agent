# Dify LAN Deployment Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Deploy Dify 1.15.0 from the official repository on this Windows host so trusted devices on an administrator-approved LAN subnet can use it through a fixed IPv4 address over HTTP.

**Architecture:** The current directory becomes a local branch based on the official Dify 1.15.0 tag. The official Docker Compose stack runs PostgreSQL, Redis, Weaviate, Dify services, the plugin daemon, sandbox, SSRF proxy, and Nginx; a small local Compose override publishes only Nginx HTTP on the fixed LAN address and binds the plugin debugging port to loopback. Persistent state remains under `docker/volumes`, while local secrets remain in the ignored `docker/.env`.

**Tech Stack:** Dify 1.15.0, Git, Docker Desktop 4.84.0, Docker Engine CLI 29.6.2, Docker Compose 5.3.1, PowerShell 5+, Windows Defender Firewall, PostgreSQL, Redis, Weaviate, Nginx.

## Global Constraints

- Deployment root is `D:\workspace\dify_local_server`.
- Dify is pinned to the official `1.15.0` tag and must not run from `main`.
- The host must provide at least 2 CPU cores and 4 GiB RAM; 8 GiB RAM and 50 GiB free disk are recommended.
- The Docker Linux engine, WSL2 support, and required administrator-assisted setup must be working before images are pulled.
- The network administrator must provide the final fixed IPv4 address and permitted LAN CIDR.
- Only Nginx HTTP port 80 may be reachable from the permitted LAN CIDR.
- HTTPS, public Internet exposure, local LLMs, external databases, object storage, and high availability are out of scope.
- PostgreSQL, Redis, Weaviate, Dify internal APIs, and plugin debugging must not be reachable from other LAN devices.
- Cloud model API keys must be entered only through the Dify administration UI and must never appear in tracked files, scripts, shell history, or this plan.
- `docker/.env`, `docker/volumes`, and backup archives must remain untracked.
- Never remove `docker/volumes` during routine stop, restart, upgrade, or troubleshooting operations.

## File Structure

- `docs/superpowers/specs/2026-07-31-dify-lan-deployment-design.md`: approved deployment design.
- `docs/superpowers/plans/2026-07-31-dify-lan-deployment.md`: this implementation plan.
- `docker/.env`: ignored, host-specific Dify configuration and generated secrets.
- `docker/docker-compose.local.yaml`: tracked local network exposure override; only Nginx HTTP is published to the fixed IP, and plugin debugging is loopback-only.
- `docs/dify-lan-operations.md`: tracked operator runbook for start, stop, status, logs, backup, restore, and upgrade preparation.
- `scripts/backup-dify.ps1`: tracked consistent local backup script that stops the stack, archives `.env` and `volumes`, and restarts the stack.
- `.gitignore`: add the local `backups/` output directory without changing existing upstream ignore rules.

---

### Task 1: Validate prerequisites and establish the official repository baseline

**Files:**
- Preserve: `docs/superpowers/specs/2026-07-31-dify-lan-deployment-design.md`
- Preserve: `docs/superpowers/plans/2026-07-31-dify-lan-deployment.md`
- Create through Git checkout: official Dify 1.15.0 repository files

**Interfaces:**
- Consumes: administrator-confirmed Docker/WSL2 setup, `DIFY_FIXED_IP`, and `DIFY_LAN_CIDR`.
- Produces: local branch `dify-local` based exactly on tag `1.15.0`, with the approved spec and plan committed.

- [ ] **Step 1: Require the externally supplied network values**

In PowerShell, set the values supplied by the network administrator for the current session:

```powershell
$env:DIFY_FIXED_IP = Read-Host 'Enter the fixed IPv4 address assigned by the network administrator'
$env:DIFY_LAN_CIDR = Read-Host 'Enter the permitted LAN CIDR supplied by the network administrator'
$parsedIp = $null
if (-not [ipaddress]::TryParse($env:DIFY_FIXED_IP, [ref]$parsedIp)) { throw 'DIFY_FIXED_IP is not a valid IP address' }
if ($env:DIFY_LAN_CIDR -notmatch '^\d{1,3}(\.\d{1,3}){3}/([0-9]|[12][0-9]|3[0-2])$') { throw 'DIFY_LAN_CIDR is not an IPv4 CIDR' }
```

Expected: both checks complete without throwing. If the network administrator has not supplied both values, stop this task.

- [ ] **Step 2: Verify Docker CLI, Compose, and the Linux engine**

```powershell
$docker = (Get-Command docker -ErrorAction SilentlyContinue).Source
if (-not $docker) {
  $docker = 'C:\Users\lizhicai\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe'
}
if (-not (Test-Path -LiteralPath $docker)) { throw 'Docker CLI is unavailable' }
& $docker --version
& $docker compose version
& $docker info --format 'Server={{.ServerVersion}} OSType={{.OSType}}'
```

Expected: Docker and Compose versions print successfully, and the final line contains `OSType=linux`. If the engine call fails, stop and complete Docker Desktop/WSL2 setup with administrator support.

- [ ] **Step 3: Verify host resources and port availability**

```powershell
$drive = Get-PSDrive -Name D
$listeners = Get-NetTCPConnection -State Listen -ErrorAction SilentlyContinue | Where-Object LocalPort -in 80,443,5003
[pscustomobject]@{
  FreeDiskGiB = [math]::Round($drive.Free / 1GB, 1)
  ListeningPorts = ($listeners.LocalPort | Sort-Object -Unique) -join ','
}
if ($drive.Free -lt 50GB) { throw 'Less than the recommended 50 GiB is free on drive D' }
if ($listeners.LocalPort -contains 80) { throw 'TCP port 80 already has a listener' }
```

Expected: at least 50 GiB free and no listener on TCP 80. Record any existing listener on 443 or 5003 before continuing.

- [ ] **Step 4: Initialize Git and fetch only the approved Dify release**

```powershell
git init
git remote add origin https://github.com/langgenius/dify.git
git fetch --depth 1 origin tag 1.15.0
git switch -c dify-local 1.15.0
git describe --tags --exact-match
git branch --show-current
```

Expected: `git describe` prints `1.15.0` and the branch command prints `dify-local`. Fetching requires network access and may require an approval in the execution environment.

- [ ] **Step 5: Commit the approved design and plan**

```powershell
git add docs/superpowers/specs/2026-07-31-dify-lan-deployment-design.md docs/superpowers/plans/2026-07-31-dify-lan-deployment.md
git diff --cached --check
git commit -m "docs: add Dify LAN deployment design and plan"
git status --short
```

Expected: the commit succeeds and `git status --short` is empty.

---

### Task 2: Create secure local configuration and restrict published ports

**Files:**
- Create: `docker/.env` from `docker/.env.example` (ignored local file)
- Create: `docker/docker-compose.local.yaml`

**Interfaces:**
- Consumes: `DIFY_FIXED_IP` from Task 1 and official `docker/.env.example`.
- Produces: a validated Compose model in which only fixed-IP TCP 80 and loopback TCP 5003 are published.

- [ ] **Step 1: Generate the local environment file with fresh secrets**

Run this mechanical configuration generator from the repository root. It never prints generated secrets:

```powershell
if (-not $env:DIFY_FIXED_IP) { throw 'DIFY_FIXED_IP is not set in this PowerShell session' }
Copy-Item -LiteralPath 'docker\.env.example' -Destination 'docker\.env'
function New-HexSecret([int]$Bytes) {
  $buffer = New-Object byte[] $Bytes
  [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($buffer)
  return ($buffer | ForEach-Object { $_.ToString('x2') }) -join ''
}
$dbPassword = New-HexSecret 32
$redisPassword = New-HexSecret 32
$weaviateKey = New-HexSecret 32
$sandboxKey = New-HexSecret 32
$pluginDaemonKey = New-HexSecret 48
$pluginInnerKey = New-HexSecret 48
$secretKey = New-HexSecret 64
$fixedIp = $env:DIFY_FIXED_IP
$text = Get-Content -Raw -Encoding UTF8 'docker\.env'
$replacements = [ordered]@{
  '^SECRET_KEY=.*$' = "SECRET_KEY=$secretKey"
  '^DB_PASSWORD=.*$' = "DB_PASSWORD=$dbPassword"
  '^REDIS_PASSWORD=.*$' = "REDIS_PASSWORD=$redisPassword"
  '^CELERY_BROKER_URL=.*$' = "CELERY_BROKER_URL=redis://:$redisPassword@redis:6379/1"
  '^WEAVIATE_API_KEY=.*$' = "WEAVIATE_API_KEY=$weaviateKey"
  '^WEAVIATE_AUTHENTICATION_APIKEY_ALLOWED_KEYS=.*$' = "WEAVIATE_AUTHENTICATION_APIKEY_ALLOWED_KEYS=$weaviateKey"
  '^CODE_EXECUTION_API_KEY=.*$' = "CODE_EXECUTION_API_KEY=$sandboxKey"
  '^SANDBOX_API_KEY=.*$' = "SANDBOX_API_KEY=$sandboxKey"
  '^PLUGIN_DAEMON_KEY=.*$' = "PLUGIN_DAEMON_KEY=$pluginDaemonKey"
  '^PLUGIN_DIFY_INNER_API_KEY=.*$' = "PLUGIN_DIFY_INNER_API_KEY=$pluginInnerKey"
  '^TRIGGER_URL=.*$' = "TRIGGER_URL=http://$fixedIp"
  '^ENDPOINT_URL_TEMPLATE=.*$' = "ENDPOINT_URL_TEMPLATE=http://$fixedIp/e/{hook_id}"
  '^NEXT_PUBLIC_SOCKET_URL=.*$' = "NEXT_PUBLIC_SOCKET_URL=ws://$fixedIp"
}
foreach ($entry in $replacements.GetEnumerator()) {
  $text = [regex]::Replace($text, $entry.Key, $entry.Value, [Text.RegularExpressions.RegexOptions]::Multiline)
}
$text = $text.TrimEnd() + "`nDIFY_FIXED_IP=$fixedIp`n"
[IO.File]::WriteAllText((Resolve-Path 'docker\.env'), $text, (New-Object Text.UTF8Encoding($false)))
Remove-Variable dbPassword,redisPassword,weaviateKey,sandboxKey,pluginDaemonKey,pluginInnerKey,secretKey,text
```

Expected: `docker/.env` exists, secrets were not printed, and the current shell variables holding secrets are removed.

- [ ] **Step 2: Add the local Compose exposure override**

Create `docker/docker-compose.local.yaml` with `apply_patch`:

```yaml
services:
  nginx:
    ports: !override
      - "${DIFY_FIXED_IP}:80:80"
  plugin_daemon:
    ports: !override
      - "127.0.0.1:5003:5003"
```

This relies on Docker Compose 5.3.1 support for the `!override` YAML tag.

- [ ] **Step 3: Verify secret defaults are gone without displaying secret values**

```powershell
$unsafePatterns = @(
  '^DB_PASSWORD=difyai123456$',
  '^REDIS_PASSWORD=difyai123456$',
  '^WEAVIATE_API_KEY=WVF5YThaHlkYwhGUSmCRgsX3tD5ngdN8pkih$',
  '^CODE_EXECUTION_API_KEY=dify-sandbox$',
  '^SANDBOX_API_KEY=dify-sandbox$',
  '^SECRET_KEY=$'
)
foreach ($pattern in $unsafePatterns) {
  if (Select-String -LiteralPath 'docker\.env' -Pattern $pattern -Quiet) { throw "Unsafe default remains for pattern: $pattern" }
}
git check-ignore docker/.env
```

Expected: no exception and `git check-ignore` prints `docker/.env`.

- [ ] **Step 4: Validate the merged Compose model and published ports**

```powershell
$docker = (Get-Command docker -ErrorAction SilentlyContinue).Source
if (-not $docker) { $docker = 'C:\Users\lizhicai\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe' }
Push-Location docker
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml config --quiet
$ports = & $docker compose -f docker-compose.yaml -f docker-compose.local.yaml config | Select-String -Pattern 'published:|host_ip:|target:'
Pop-Location
$ports
```

Expected: Compose validation succeeds. The merged Nginx mapping has the fixed IP, published port 80, target 80; plugin debugging has host IP `127.0.0.1`, published 5003, target 5003. No published 443, 5432, 6379, 8080, or 5001 appears.

- [ ] **Step 5: Commit only the safe override**

```powershell
git add docker/docker-compose.local.yaml
git diff --cached --check
git diff --cached
git commit -m "chore: restrict Dify LAN port exposure"
git status --short
```

Expected: only `docker/docker-compose.local.yaml` is committed; `docker/.env` remains ignored and absent from the diff.

---

### Task 3: Start Dify and verify service health

**Files:**
- Use: `docker/docker-compose.yaml`
- Use: `docker/docker-compose.local.yaml`
- Use: `docker/.env`
- Create at runtime: `docker/volumes/**` (ignored persistent data)

**Interfaces:**
- Consumes: validated Docker engine and configuration from Tasks 1–2.
- Produces: running Dify services reachable on the host through the fixed IP over HTTP.

- [ ] **Step 1: Pull the pinned images**

```powershell
$docker = (Get-Command docker -ErrorAction SilentlyContinue).Source
if (-not $docker) { $docker = 'C:\Users\lizhicai\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe' }
Push-Location docker
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml pull
Pop-Location
```

Expected: all images for the active `postgresql`, `weaviate`, and `collaboration` profiles pull successfully. A registry or network failure stops execution for diagnosis.

- [ ] **Step 2: Start the stack**

```powershell
Push-Location docker
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml up -d
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps
Pop-Location
```

Expected: services are created and start without a Compose error.

- [ ] **Step 3: Wait for core services and inspect unhealthy or restarting containers**

```powershell
Push-Location docker
$deadline = (Get-Date).AddMinutes(8)
do {
  $json = & $docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps --format json | ConvertFrom-Json
  $bad = @($json | Where-Object { $_.State -notin 'running','exited' -or $_.Health -eq 'unhealthy' })
  if ($bad.Count -eq 0 -and @($json | Where-Object State -eq 'running').Count -ge 8) { break }
  Start-Sleep -Seconds 10
} while ((Get-Date) -lt $deadline)
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps
if ($bad.Count -gt 0) {
  & $docker compose -f docker-compose.yaml -f docker-compose.local.yaml logs --tail 100
  throw 'Dify services did not become healthy before the deadline'
}
Pop-Location
```

Expected: no service is unhealthy or repeatedly restarting. `init_permissions` may exit successfully after initialization.

- [ ] **Step 4: Verify the HTTP endpoint from the host**

```powershell
$response = Invoke-WebRequest -UseBasicParsing -Uri "http://$env:DIFY_FIXED_IP/install" -TimeoutSec 30
$response.StatusCode
```

Expected: HTTP status `200` or an HTTP redirect that resolves to the Dify setup/login page.

- [ ] **Step 5: Verify actual host port publications**

```powershell
& $docker ps --format '{{.Names}}|{{.Ports}}' | Select-String -Pattern 'dify|nginx|plugin|postgres|redis|weaviate'
```

Expected: the Nginx container publishes only the fixed-IP mapping for TCP 80; plugin debugging publishes only `127.0.0.1:5003`; PostgreSQL, Redis, Weaviate, and Dify API ports are not published on LAN interfaces.

---

### Task 4: Apply the LAN firewall boundary and complete functional acceptance

**Files:**
- Use: `docker/.env`
- No tracked file changes.

**Interfaces:**
- Consumes: running Dify stack, `DIFY_FIXED_IP`, `DIFY_LAN_CIDR`, administrator support, and a second device on the permitted LAN.
- Produces: LAN-only HTTP access, completed Dify initialization, and one verified cloud-model conversation.

- [ ] **Step 1: Create the administrator-approved inbound firewall rule**

Run PowerShell as Administrator:

```powershell
if (-not $env:DIFY_FIXED_IP -or -not $env:DIFY_LAN_CIDR) { throw 'DIFY_FIXED_IP and DIFY_LAN_CIDR must be set in this elevated shell' }
Get-NetFirewallRule -DisplayName 'Dify LAN HTTP' -ErrorAction SilentlyContinue | Remove-NetFirewallRule
New-NetFirewallRule `
  -DisplayName 'Dify LAN HTTP' `
  -Direction Inbound `
  -Action Allow `
  -Protocol TCP `
  -LocalAddress $env:DIFY_FIXED_IP `
  -LocalPort 80 `
  -RemoteAddress $env:DIFY_LAN_CIDR `
  -Profile Domain,Private
Get-NetFirewallRule -DisplayName 'Dify LAN HTTP' | Get-NetFirewallPortFilter
```

Expected: one enabled inbound allow rule for TCP 80. Do not create a rule for 443, 5001, 5003, 5432, 6379, or 8080.

- [ ] **Step 2: Verify access from a second LAN device**

On a Windows LAN client in the permitted subnet:

```powershell
Test-NetConnection -ComputerName $env:DIFY_FIXED_IP -Port 80
```

Expected: `TcpTestSucceeded : True`, and a browser can open the Dify page through the fixed IP.

- [ ] **Step 3: Verify internal ports are inaccessible from the LAN client**

On the same LAN client:

```powershell
5001,5003,5432,6379,8080 | ForEach-Object {
  [pscustomobject]@{
    Port = $_
    Reachable = (Test-NetConnection -ComputerName $env:DIFY_FIXED_IP -Port $_ -InformationLevel Quiet)
  }
}
```

Expected: `Reachable` is `False` for every listed port.

- [ ] **Step 4: Complete Dify initialization**

Open the fixed-IP HTTP address in a browser, create the initial Dify administrator account, sign out, and sign back in.

Expected: the administrator can access the Dify workspace after a new browser session, and revisiting `/install` does not allow a second initialization.

- [ ] **Step 5: Configure and test one cloud model provider**

In Dify, open the model provider settings, select the intended cloud provider, enter its API credential directly into the Dify UI, save, and use the provider's built-in credential test.

Expected: Dify reports that the credential is valid. Do not paste the credential into PowerShell, a source file, chat, or the operations document.

- [ ] **Step 6: Perform one end-to-end application test**

Create a minimal chat application using the configured cloud model, publish it, and send the message `请只回复：Dify 局域网部署成功`.

Expected: the application returns the requested confirmation through the fixed-IP browser session.

---

### Task 5: Add operations documentation, backup tooling, and persistence verification

**Files:**
- Create: `docs/dify-lan-operations.md`
- Create: `scripts/backup-dify.ps1`
- Modify: `.gitignore`
- Create at runtime: `backups/*.tar.gz` (ignored)

**Interfaces:**
- Consumes: working Compose stack and persistent state from Task 4.
- Produces: repeatable start/stop/log/backup procedures, a verified backup archive, and proof that application data survives a stack restart.

- [ ] **Step 1: Add the backup output directory to Git ignore rules**

Append this exact entry to the existing `.gitignore` with `apply_patch`, preserving all upstream content:

```gitignore

# Local Dify deployment backups
/backups/
```

- [ ] **Step 2: Create the consistent backup script**

Create `scripts/backup-dify.ps1` with `apply_patch`:

```powershell
[CmdletBinding()]
param()

$ErrorActionPreference = 'Stop'
$repositoryRoot = Split-Path -Parent $PSScriptRoot
$dockerDirectory = Join-Path $repositoryRoot 'docker'
$backupDirectory = Join-Path $repositoryRoot 'backups'
$dockerCli = (Get-Command docker -ErrorAction SilentlyContinue).Source
if (-not $dockerCli) {
    $dockerCli = 'C:\Users\lizhicai\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe'
}
if (-not (Test-Path -LiteralPath $dockerCli)) {
    throw 'Docker CLI is unavailable.'
}
if (-not (Test-Path -LiteralPath (Join-Path $dockerDirectory '.env'))) {
    throw 'docker/.env does not exist.'
}

New-Item -ItemType Directory -Force -Path $backupDirectory | Out-Null
$timestamp = Get-Date -Format 'yyyyMMdd-HHmmss'
$archive = Join-Path $backupDirectory "dify-$timestamp.tar.gz"
$composeArguments = @(
    'compose',
    '-f', 'docker-compose.yaml',
    '-f', 'docker-compose.local.yaml'
)

Push-Location $dockerDirectory
try {
    & $dockerCli @composeArguments stop
    if ($LASTEXITCODE -ne 0) { throw 'Failed to stop the Dify stack.' }
    tar -czf $archive .env volumes
    if ($LASTEXITCODE -ne 0) { throw 'Failed to create the backup archive.' }
}
finally {
    & $dockerCli @composeArguments start
    Pop-Location
}

if (-not (Test-Path -LiteralPath $archive)) {
    throw 'The backup archive was not created.'
}
Get-Item -LiteralPath $archive | Select-Object FullName,Length,LastWriteTime
```

- [ ] **Step 3: Create the operator runbook**

Create `docs/dify-lan-operations.md` with these exact sections and commands:

```markdown
# Dify LAN Operations

## Required session variables

The fixed IPv4 address assigned by the network administrator is stored as `DIFY_FIXED_IP` in the ignored `docker/.env`. Run all Compose commands from the `docker` directory and include both the official and local files.

## Start

`docker compose -f docker-compose.yaml -f docker-compose.local.yaml up -d`

## Stop

`docker compose -f docker-compose.yaml -f docker-compose.local.yaml stop`

## Status

`docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps`

## Logs

`docker compose -f docker-compose.yaml -f docker-compose.local.yaml logs --tail 200`

## Backup

From the repository root, run `powershell -ExecutionPolicy Bypass -File scripts\backup-dify.ps1`. The script briefly stops Dify, archives `docker/.env` and `docker/volumes` under the ignored `backups` directory, and starts Dify again.

## Restore

1. Stop Dify.
2. Set `$archive = Get-Item -LiteralPath (Read-Host 'Enter the absolute path of the selected backup archive')`.
3. Create an empty restore staging directory with `$staging = New-Item -ItemType Directory -Path (Join-Path $env:TEMP ('dify-restore-' + [guid]::NewGuid()))`.
4. Run `tar -xzf $archive.FullName -C $staging.FullName`.
5. Run `Get-ChildItem -Force $staging` and verify that the extracted content contains only `.env` and `volumes`.
6. Preserve the current `docker/.env` and `docker/volumes`, then replace them with the staged copies.
7. Start Dify and run the status and functional checks.

## Upgrade preparation

1. Record `git describe --tags --exact-match`.
2. Run a backup and verify the archive is non-empty.
3. Read the target Dify release notes, migration steps, `.env.example` changes, and Compose changes.
4. Create a separate implementation plan for the target release.
5. Never upgrade directly from `main` and never delete `docker/volumes`.

## Troubleshooting order

1. Verify Docker Desktop reports a running Linux engine.
2. Run the status command.
3. Read logs for unhealthy or restarting containers.
4. Check fixed-IP assignment, TCP 80 listening state, LAN reachability, and the `Dify LAN HTTP` firewall rule.
5. For model failures, check Internet access, provider endpoint, credential validity, quota, and proxy settings without deleting persistent data.
```

- [ ] **Step 4: Run the backup and inspect its contents**

```powershell
powershell -ExecutionPolicy Bypass -File scripts\backup-dify.ps1
$latest = Get-ChildItem backups\dify-*.tar.gz | Sort-Object LastWriteTime -Descending | Select-Object -First 1
if (-not $latest -or $latest.Length -eq 0) { throw 'No non-empty backup archive exists' }
tar -tzf $latest.FullName | Select-Object -First 30
```

Expected: a non-empty archive exists and its listing begins with `.env` and `volumes` content. No restore is performed during initial deployment.

- [ ] **Step 5: Verify persistence across a full Compose restart**

```powershell
$docker = (Get-Command docker -ErrorAction SilentlyContinue).Source
if (-not $docker) { $docker = 'C:\Users\lizhicai\AppData\Local\Programs\DockerDesktop\resources\bin\docker.exe' }
Push-Location docker
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml down
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml up -d
& $docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps
Pop-Location
```

Expected: services return without recreating application state. Log in through the fixed IP and verify that the chat application created in Task 4 still exists and can answer one message.

- [ ] **Step 6: Verify no local secrets or backups are tracked**

```powershell
git status --short --ignored | Select-String -Pattern 'docker/\.env|docker/volumes|backups'
git ls-files docker/.env docker/volumes backups
```

Expected: the first command shows local data as ignored where present; `git ls-files` prints nothing.

- [ ] **Step 7: Commit operational tooling and documentation**

```powershell
git add .gitignore docs/dify-lan-operations.md scripts/backup-dify.ps1
git diff --cached --check
git diff --cached
git commit -m "docs: add Dify LAN operations and backup workflow"
git status --short
```

Expected: the safe files are committed, the worktree is clean, and no `.env`, `volumes`, backup archive, or model API key appears in the staged diff.

---

## Final Verification

Run from `docker`:

```powershell
docker compose -f docker-compose.yaml -f docker-compose.local.yaml ps
docker compose -f docker-compose.yaml -f docker-compose.local.yaml config --quiet
```

Then confirm all of the following:

- The host and one permitted LAN client can open Dify through the fixed IP on HTTP port 80.
- LAN client probes for TCP 5001, 5003, 5432, 6379, and 8080 fail.
- The initial administrator can sign in.
- One cloud provider credential test succeeds without the key entering tracked files or logs.
- The test chat application survives `docker compose down` followed by `up -d`.
- A non-empty backup archive exists and lists `.env` plus `volumes`.
- `git status --short` is clean and `git ls-files docker/.env docker/volumes backups` prints nothing.
