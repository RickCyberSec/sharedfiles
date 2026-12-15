# Tiger MOTD

| File | Purpose |
|------|---------|
| `tiger.ansi` | 40-column 24-bit colour art (needs a truecolor terminal) |
| `tiger.txt`  | 48-column plain-ASCII fallback |
| `motd`       | Static plain-text MOTD for `/etc/motd` |
| `10-tiger`   | Dynamic `update-motd.d` script (art + live host summary) |

## Static (any distro)

```bash
sudo cp motd /etc/motd
```

## Dynamic (Debian/Ubuntu, pam_motd)

```bash
sudo install -d /usr/local/share/motd-tiger
sudo install -m 644 tiger.ansi tiger.txt /usr/local/share/motd-tiger/
sudo install -m 755 10-tiger /etc/update-motd.d/10-tiger
```

Preview without logging in: `run-parts /etc/update-motd.d/`

Notes
- `/etc/motd` is shown **after** login. A pre-auth legal banner belongs in
  `/etc/issue.net` + `Banner /etc/issue.net` in `sshd_config`.
- pam_motd runs scripts as root without your terminal's env, so the script
  cannot detect truecolor support; on a non-truecolor terminal delete
  `tiger.ansi` and it falls back to `tiger.txt`.
