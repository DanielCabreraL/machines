# Instant

**Difficulty:** Medium | **OS:** Linux | **IP:** `10.129.231.155`

## Summary
**Instant** is an easy-difficulty Linux machine that demonstrates risks associated with hardcoded API tokens/JWTs inside distributed mobile applications (`.apk`), unauthenticated or weakly authorized administrative endpoints exposed via Swagger/API interfaces, arbitrary file read via path traversal in log-reading functionality, and sensitive session backups protected by weak passphrases. Initial access is achieved by decompiling `instant.apk` with `apktool`, extracting a JWT from decompiled Smali code (`AdminActivities.smali`), authenticating to the API/Swagger interface (`swagger-ui`.`instant.htb`), and exploiting a path traversal flaw in read/log to read user shirohige's SSH private key (`id_rsa`). Privilege escalation to `root` is completed by locating a Solar-PuTTY session backup owned by `shirohige` (`/opt/backups/Solar-PuTTY/sessions-backup.dat`), cracking its passphrase (`estrella`), and recovering the `root` password.

## Reconnaissance

### Port Scanning (Nmap)
We begin by enumerating active TCP ports and identifying running services:

- **22**: SSH (OpenSSH 9.6p1 (Ubuntu 3ubuntu13.5))
- **80**: HTTP (Apache httpd 2.4.58)

### APK Decompilation & Endpoint/Token Discovery
1) The main web application on port `80` provides an Android application package (`instant.apk`) for download.
2) Decompiling the APK with `apktool` exposes its resources and Smali bytecode:

```
apktool d instant.apk
```

3) Searching the decompiled source tree for `instant.htb` reveals subdomains including `mywalletv1.instant.htb` and `swagger-ui.instant.htb`:

```
grep -r 'instant.htb' --color
```

4) Inspecting `smali/com/instantlabs/instant/AdminActivities.smali` uncovers a hardcoded JSON Web Token (JWT) with an `Admin` role claim:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MSwicm9sZSI6IkFkbWluIiwid2FsSWQiOiJmMGVjYTZlNS03ODNhLTQ3MWQtOWQ4Zi0wMTYyY2JjOTAwZGIiLCJleHAiOjMzMjU5MzAzNjU2fQ.v0qyyAqDSgyoNFHU7MgRQcDA0Bw99_8AEXKGtWZ6rYA
```

5) Supplying this JWT in the Swagger UI `authorize` flow grants access to administrative API endpoints, including `/api/v1/admin/read/log`.

## Exploitation (Initial Access)

### Path Traversal in Log Reader Endpoint
The administrative log-reading endpoint accepts a `log_file_name` query parameter (`http://swagger-ui.instant.htb/api/v1/admin/read/log?log_file_name=...`) without sufficient path normalization or allowlist checks.

- **Vulnerability Mechanism:** Passing relative directory traversal sequences (`../`) in `log_file_name` allows escaping the intended log directory and reading arbitrary files accessible to the service account.
- **Execution:**
  1) Reading `/etc/passwd` via traversal identifies local user account `shirohige`.
  2) Traversing to `../../../../home/shirohige/.ssh/id_rsa` retrieves `shirohige`'s private SSH key.
  3) Saving the key locally with restricted permissions (`chmod 600 id_rsa`) enables direct SSH authentication:

```
ssh -i id_rsa shirohige@10.129.231.155
```
  This establishes shell access as `shirohige` and allows retrieval of `user.txt`.

## Privilege Escalation (Root Flag)

### Solar-PuTTY Backup Decryption
1) Enumerating files owned by `shirohige` locates an encrypted Solar-PuTTY session backup:

```
find / -user shirohige 2>/dev/null | grep -vE "cgroup|shirohige"
```
  - **File found:** `/opt/backups/Solar-PuTTY/sessions-backup.dat`

2) Transferring `sessions-backup.dat` to the local machine and running `solarputtydecrypt.py` against `rockyou.txt` recovers the backup passphrase (`estrella`):

```
python3 solarputtydecrypt.py session-backup.dat /usr/share/wordlists/rockyou.txt
```

3) Decrypting the session entries exposes the `root` credentials:
   - **Username:** `root`
   - **Password:** `12**24nzC!r0c%q12`

4) Authenticating as `root` (`su root`) provides full administrative control over the system and access to `root.txt`.
