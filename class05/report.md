# Meeting 5: Container security

The "before" version is `class05/insecure-compose.yaml` (never run it). The "after" version is `compose.yaml`.

## 1. What was unsafe and how I fixed it

- **`privileged: true`** basically gave the container full access to my machine, so I removed it and dropped the capabilities.
- **`user: "0"`** meant the app was running as root. It now runs as user 10001 (set in the `Dockerfile`), so it can't write to files owned by root.
- **Passwords in the file** could be seen by anyone with the repo. They now come from `.env`, so everyone has to create their own.
- **Same password for the app and root** meant one leak would give away the whole database. The app now has its own `flask` account and password. The downside is two passwords to manage.
- **`8000:8000`** let anyone on the network reach the app. I bound it to `127.0.0.1`, so it only works from my machine.
- **`3306:3306`** let anyone on the network reach the database. I removed the port, and now I get in with `docker compose exec`.
- **No restrictions** meant a hacked container could do more damage. I added `no-new-privileges`, resource limits and a read-only filesystem for `web`. The catch is that if the limits are too low, a service can crash.

## 2. Is the app still healthy?

Yes. With the hardened settings, `db` is healthy and `/db-time` returns 200.

## 3. What the scan found

**1: HTTP parser (critical)**
- **Owner:** service team (me)
- **Fix:** upgrade the parser, then rebuild, test and scan again.

**2: Compiler used only for building (high)**
- **Owner:** platform team (me)
- **Fix:** if it ended up in the final image, use a multi-stage build. If it didn't, mark it as not affected.

**3: Optional library (medium)**
- **Owner:** service team (me)
- **Fix:** remove it if we don't use it. If we do, find an alternative or wait for a patch.
