# Tiger MOTD — Ubuntu 26.04 LTS

Tested in an `ubuntu:26.04` (26.04.1 LTS) container: rust-coreutils 0.10.0,
systemd 259. Script exits 0 and passes `run-parts --test`.

| File | Purpose |
|------|---------|
| `tiger.ansi` | 40-column 24-bit colour art (needs a truecolor terminal) |
| `tiger.txt`  | 48-column plain-ASCII fallback |
| `motd`       | Static plain-text MOTD for `/etc/motd` |
| `10-tiger`   | Dynamic `update-motd.d` script (art + live host summary) |
| `preview.png`| Output captured on Ubuntu 26.04.1 |

## Install (dynamic)

```bash
sudo install -d /usr/local/share/motd-tiger
sudo install -m 644 tiger.ansi tiger.txt /usr/local/share/motd-tiger/
sudo install -m 755 10-tiger /etc/update-motd.d/10-tiger
```

Preview without logging in: `sudo run-parts /etc/update-motd.d/`

## Optional: show only the tiger

Ubuntu 26.04 ships `00-header`, `10-help-text`, `50-motd-news`. Disable them
(non-executable scripts are skipped; package upgrades keep your change):

```bash
sudo chmod -x /etc/update-motd.d/00-header /etc/update-motd.d/10-help-text /etc/update-motd.d/50-motd-news
sudo sed -i 's/^ENABLED=1/ENABLED=0/' /etc/default/motd-news
```

`motd-news` fetches content from motd.ubuntu.com; disabling it also removes
an outbound request from the server.

## Install (static, any distro)

```bash
sudo cp motd /etc/motd
```

## Notes

- 26.04 uses **rust-coreutils** (uutils) for most core tools. The script reads
  `/proc` and uses awk instead of `cut`/`free`/`uptime -p`, so it does not
  depend on GNU-vs-uutils differences.
- No `hostname -f`: a DNS lookup there would stall every SSH login when DNS
  is broken. Hostname comes from `/proc/sys/kernel/hostname`.
- User count uses `loginctl` (systemd-logind), falling back to `who`.
- `/etc/motd` is shown **after** login. A pre-auth legal banner belongs in
  `/etc/issue.net` and `Banner /etc/issue.net` in a file under
  `/etc/ssh/sshd_config.d/`.
- pam_motd runs scripts as root without your terminal's env, so the script
  cannot detect truecolor support; on a non-truecolor terminal delete
  `tiger.ansi` and it falls back to `tiger.txt`.
