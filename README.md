# Linux Hardening Lab

A small home lab where I harden an AlmaLinux host step by step. The
end goal is a web server that I'll later drop into a bigger lab with
SIEM, an external firewall, an internal network, and with other stuff.

For now it's just notes on each stage — what I did, why, and how to
verify that it actually applied.

## Why this exists

I want a solid base to build everything else on top of. If the host
itself is loose, no SIEM and no TheHive will save you. So first I'm
cleaning up what's actually under my control: packages, services,
users, SSH, firewall.

It's also good practice: every command here is here because I can
explain what it does and what breaks if it's missing — not because
some guide said so.

## What's inside

Four stages, going from basic to slightly more network-facing:

| Stage | File | What it covers |
|-------|------|----------------|
| 01 | `01 Packages and Services.md` | Trimming packages, disabling and masking unneeded services, auto-updates, auditing what's actually listening |
| 02 | `02 Users and Accounds Policies.md` | Dedicated `sysadmin`, locking root, password policy, `faillock`, password aging, restricting `su` |
| 03 | `03 SSH Hardening.md` | Keys instead of passwords, no root login, separate config file, crypto policy without SHA1 |
| 04 | `04 Firewalld.md` | Zones, default zone, allowed services, logging denied packets |
| 05 | `05 Filesystem security.md` | Disabling execution from /tmp, Freezing /etc/passwd, /etc/shadow and /etc/group |
| 06 | `06 Apache and a bit of SELinux.md` | Installing and configuring Apache. And adding ssl module with self signed certificate |

Each stage is not just commands. It has:
- what I'm doing and why;
- which commands I run;
- how I verify it applied;
- what to look at if something went wrong.

## Requirements

- AlmaLinux 9 or 10(I use 10) (built in a VM, 2 vCPU / 2 GB RAM is enough)
- But I gave it only 512mb of RAM and everything worked perfectly
- Isolated network — this is a learning lab, not production
- SSH on a non-standard port because of VirtualBox port forwarding from 22 to 2222

## How to use

Go through them in order, 01 to 06. After each stage, reboot or
restart the relevant service and make sure the host didn't fall off.
Especially after the SSH stage: keep a second session open while you
verify the new config works.

Quick checks after each stage:

```bash
# what's listening externally
ss -tulnp

# what's actually running and enabled
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled

# firewall state
firewall-cmd --list-all
firewall-cmd --get-active-zones

# password policy and lockout
faillock --user sysadmin
chage -l sysadmin

# SSH
sshd -T | grep -E 'permitrootlogin|passwordauthentication|port'
