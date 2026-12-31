# macOS Runner: what differs from Linux

Supported: macOS 13 or later on Apple Silicon and Intel, from Runner 0.3.8.
The Runner is the same program as on Linux, so `linux-runner.md` applies for
`runner.yaml`, script rules and the first-job test. This file lists the
differences.

## Install and upgrade

In the app: **Runners → New Runner**, then switch the dialog to **macOS** and
use **Copy command**. Run it in Terminal from an administrator account. It is
the same shell installer as on Linux; `--upgrade` works the same way too. macOS
may show a notice that a background item was added.

## Differences

| Purpose | macOS |
|---|---|
| Service account and group | `_cronpulser` (hidden) |
| Service | launchd, `system/com.cronpulser.runner` |
| Service definition | `/Library/LaunchDaemons/com.cronpulser.runner.plist` |
| Config | `/etc/cronpulser/runner.yaml` (as on Linux) |
| Duplicate-execution cache | `/var/db/cronpulser/executions.json` |
| Log | `/var/log/cronpulser/runner.log` (the Runner rotates it at 10 MB) |

- **Sleep:** a sleeping Mac is offline. Runs that come due meanwhile are
  recorded as failed and are not run later. Turn off automatic sleep on a Mac
  that runs scheduled jobs.
- **Files:** `_cronpulser` cannot read home folders. Keep scripts under
  `/opt/cronpulser/scripts`, owned `root:_cronpulser`, mode 0750.
- **Environment:** `PATH` includes the Homebrew folders (`/opt/homebrew/bin`,
  `/usr/local/bin`). `HOME` is `/var/empty`; set your own in a script that
  needs one.
- **Tools:** macOS has BSD versions of `stat`, `date` and `sed`, and no
  `flock` or `setfacl`, so the Linux example scripts need changes. For a file
  size use `/usr/bin/stat -f %z FILE`. `mv` is `/bin/mv`.
- The service runs without a signed-in user, so jobs cannot use the desktop,
  the login keychain or Docker Desktop's per-user socket.

## Operations

```bash
sudo cronpulser-runner status
sudo -u _cronpulser /usr/local/bin/cronpulser-runner validate
sudo launchctl kickstart -k system/com.cronpulser.runner   # after editing runner.yaml
sudo launchctl bootout system/com.cronpulser.runner        # stop until the next restart of the Mac
sudo launchctl bootstrap system /Library/LaunchDaemons/com.cronpulser.runner.plist   # start again
sudo tail -f /var/log/cronpulser/runner.log
```

## Uninstall

In the app, delete or reassign the jobs that use the Runner, then delete the
Runner. Then on the Mac:

```bash
sudo launchctl bootout system/com.cronpulser.runner
sudo rm -f /Library/LaunchDaemons/com.cronpulser.runner.plist /usr/local/bin/cronpulser-runner /usr/local/bin/cronpulser-runner.previous
sudo rm -rf /etc/cronpulser /var/db/cronpulser /var/log/cronpulser
sudo dscl . -delete /Users/_cronpulser
sudo dscl . -delete /Groups/_cronpulser
```
