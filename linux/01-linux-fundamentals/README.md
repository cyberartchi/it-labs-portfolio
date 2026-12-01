# Linux Fundamentals

This module documents three read-only checks on a Kali Linux VM: boot analysis, account and file permissions, and service, name resolution, and mount diagnostics.

## Objectives

- Identify the running kernel, PID 1, and the default boot target.
- Check the current account's privileges and the permissions on local account files.
- Inspect failed systemd units, the boot journal, name resolution, and filesystem table entries.

## Environment

Kali Linux (`x86_64`) running as a VM in Proxmox VE, with an Xfce desktop and the LightDM display manager. The checks were run from a standard lab account with access to `sudo`.

## Lab 1 - System and Boot Analysis

~~~bash
uname -r
uname -a
ps -p 1 -o pid,comm,args
systemctl get-default
systemd-analyze time
systemd-analyze critical-chain --no-pager
~~~

The running kernel was `7.2.15+kali-amd64`. PID 1 was `systemd` and the default target was `graphical.target`.

| Measurement | Observed time |
|---|---:|
| Kernel phase | 1.848 s |
| Userspace phase | 2.820 s |
| Reported startup time | 4.668 s |
| `graphical.target` reached | 2.819 s into userspace |

On this boot, `lightdm.service` started 2.713 s into userspace and took 106 ms to start. It appeared immediately below `graphical.target` in the critical chain.

![Boot timing and the systemd critical chain](evidence/01-boot-analysis.webp)

## Lab 2 - Accounts and Permissions

~~~bash
whoami
id
groups
getent passwd "$USER"
passwd -S "$USER"
sudo -l
stat -c '%A %a %U %G %n' /etc/passwd /etc/shadow
~~~

The lab account had UID and primary GID `1000` and belonged to the `sudo` group. `sudo -l` showed `(ALL : ALL) ALL`, which allows commands to run through `sudo` as any user and group. `passwd -S` returned `P`, indicating a usable password. The `x` field in the account entry pointed to the separate shadow password database.

| File | Owner and group | Mode | Read access | Write access |
|---|---|---|---|---|
| `/etc/passwd` | `root:root` | `644` | Owner, group, and other users | Owner |
| `/etc/shadow` | `root:shadow` | `640` | Owner and members of `shadow` | Owner |

![Ownership and permissions of the Linux account files](evidence/02-account-file-permissions.webp)

## Lab 3 - Services, DNS, and Mount Validation

### Services and Boot Journal

~~~bash
systemctl --failed
systemctl list-unit-files --state=enabled --no-pager | head -n 30
journalctl -b -p warning --no-pager | tail -n 30
~~~

`systemctl --failed` listed zero failed units at the time of the check. LightDM's unit-file state was `enabled`. Its preset policy was `disabled`. The boot journal recorded warnings related to PAM, the login keyring, and WirePlumber integrations.

![Systemd reports zero failed units](evidence/03-systemd-failed-units.webp)

### Name Resolution

~~~bash
grep '^hosts:' /etc/nsswitch.conf
getent hosts localhost
readlink -f /etc/resolv.conf
sed -n '1,20p' /etc/resolv.conf
~~~

The host lookup policy queried local files first. `getent hosts localhost` returned `::1`, the IPv6 loopback address. NetworkManager generated `/etc/resolv.conf` with an internal resolver and a lab search suffix.

![localhost resolves to the IPv6 loopback address](evidence/04-localhost-resolution.webp)

### Filesystem Table

~~~bash
findmnt --verify --verbose
~~~

The ext4 root entry resolved to `/dev/sda1` and the swap entry to `/dev/sda5`. Both source partitions existed. The command reported `0 parse errors, 0 errors, 1 warning`. The warning was `No medium found` for the empty virtual CD/DVD drive (`/dev/sr0`). Its `noauto` option leaves the entry available for manual mounting when a medium is present.

## What I Learned

- The critical chain shows how startup dependencies affect the time to reach a systemd target.
- I can inspect the policy that grants access through `sudo` and verify account-file protection through ownership and mode.
- Current unit state and the boot journal answer complementary questions during troubleshooting. Local name resolution and `fstab` can be checked independently with read-only commands.

## Security and Privacy

The screenshots contain purpose-built lab account and host labels. Resolver and mount observations are summarized using component roles and device types.

[Back to the main portfolio](../../)
