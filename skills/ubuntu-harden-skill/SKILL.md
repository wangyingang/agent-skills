---
name: ubuntu-harden-skill
description: "Harden an Ubuntu VPS safely: audit exposure, update the system, create a non-root sudo administrator, enforce key-only SSH, configure UFW, unattended security updates, AppArmor, conservative sysctl settings, persistent journald, and validate through a reboot. Use when asked to secure or baseline-harden an Ubuntu VPS while preserving SSH access. Require explicit confirmation of the administrator username and a recovery-console path before making changes."
---

# Ubuntu VPS hardening

Use this workflow for an Ubuntu server reachable through SSH. Treat access continuity as the highest-risk part of the task.

## Required confirmation

Before any mutation, obtain and repeat back:

- SSH target (alias, host, or IP).
- Exact non-root administrator username. Never infer or hard-code it.
- Confirmation that an out-of-band recovery path works (provider VNC, serial console, or equivalent).
- Whether a new SSH key should use a passphrase. Do not choose an unencrypted private key without explicit approval.
- Intended public ports and applications. Keep all unneeded ports closed; do not install future applications speculatively.
- Time zone and automatic-reboot policy. If automatic reboot is approved, schedule it during the user's stated maintenance window and defer while users are logged in.

Present the planned changes and wait for approval before applying them. Keep the privileged SSH session open while verifying a separate administrator login before reboot. Confirm recovery access and reboot authorization. Reconnect after reboot and verify access before retiring any keys with explicit authorization.

## Scope and exclusions

Apply OS, account, SSH, firewall, update, AppArmor, sysctl, and logging hardening only. Do not install or configure developer tools, migrate application credentials, install application stacks, open application ports, change the SSH port, add a login banner, force cipher/MAC lists, remove system components blindly, or add Fail2ban/watchdog unless specifically requested.

## Workflow

### 1. Establish recovery and baseline

1. Open a dedicated root or existing-admin recovery SSH session with `ControlMaster=no` and keep it alive.
2. Create a root-only backup archive containing SSH configuration, APT configuration, UFW configuration, sysctl drop-ins, sudoers, and existing authorized keys. Record its path and mode.
3. Run `apt update` and `apt full-upgrade`; record package changes and whether a reboot is required.
4. Audit enabled/running services, failed units, listening sockets, existing UFW rules, installed AppArmor state, time zone, and current SSH effective settings.
5. Do not remove cloud-init, network services, dbus, snapd, or other base components merely to reduce the service list.

### 2. Create the administrator and validate it first

1. Generate or use an Ed25519 key for the confirmed administrator. Keep its private key local with mode `0600` and public key mode `0644`.
2. Create `<admin_user>` if needed, add it to `sudo`, and install only the intended public key in `/home/<admin_user>/.ssh/authorized_keys`.
3. Use a separate sudoers drop-in. Validate it with `visudo -cf /etc/sudoers` before relying on it.
4. Set `.ssh` to `0700`, `authorized_keys` to `0600`, and correct ownership.
5. Verify from a completely fresh connection, bypassing SSH multiplexing:

```bash
ssh -i <new-private-key> -o IdentitiesOnly=yes -o BatchMode=yes \
  -o ControlMaster=no -o ControlPath=none <admin_user>@<host> \
  'id; sudo -n true'
```

Do not alter root SSH access until this succeeds.

### 3. Harden OpenSSH

Place the policy in `/etc/ssh/sshd_config.d/00-vps-hardening.conf`. Check the main config for earlier first-match settings; if it sets conflicting values before `Include`, remove or relocate only those conflicting local overrides so the drop-in actually wins.

Use these settings, substituting the confirmed username:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AllowUsers <admin_user>
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowAgentForwarding no
AllowTcpForwarding yes
GatewayPorts no
PermitTunnel no
UseDNS no
```

Run `sshd -t`, inspect `sshd -T`, reload SSH, and repeat the fresh administrator login. Explicitly verify that root SSH and non-key authentication fail, while a local TCP forwarding test succeeds. Preserve root's local password for console recovery unless the user asks to change it.

### 4. Apply UFW without losing required access

1. Audit existing rules and listeners. Do not reset an existing firewall unless the user has explicitly approved removing every existing rule.
2. Set default incoming and routed policies to deny and outgoing to allow.
3. For an SSH-only host, add `ufw limit 22/tcp`; otherwise add only the approved ports before enabling UFW.
4. Enable IPv6 support and low-level UFW logging.
5. Enable UFW and immediately validate a fresh SSH connection.

Note that UFW `limit` uses a per-source-IP burst limit (normally 6 new connections in 30 seconds). Space repeated validation connections to avoid self-triggering it. A status display of routed `disabled` is expected when kernel IP forwarding is disabled; also verify `DEFAULT_FORWARD_POLICY="DROP"`.

### 5. Set maintenance controls

1. Install and enable `unattended-upgrades` for Ubuntu security origins only. Use a separate APT drop-in for daily package-list refresh, unattended upgrades, approved automatic-reboot time, and `Automatic-Reboot-WithUsers "false"`.
2. Run `unattended-upgrade --dry-run --debug` and inspect the allowed origins. Do not allow third-party repositories unintentionally.
3. Install/enable `apparmor` and `apparmor-utils`; retain Ubuntu default profiles and do not add custom profiles unless an application requires one.
4. Add a separate sysctl drop-in to disable IPv4/IPv6 redirects and source routing, disable IPv4 redirect sending, enable martian logging and SYN cookies. Preserve `rp_filter=2`, IPv6, and ordinary ICMP unless a documented network requirement says otherwise.
5. Configure persistent journald with bounded disk use and retention suitable for the server disk (for example, `SystemMaxUse=200M` and `MaxRetentionSec=30day`).

### 6. Validate, reboot, and retire old access

1. Provide an executable, read-only status command that reports pending upgrades, listeners, UFW, failed units, AppArmor, root filesystem use, and recent SSH authentication failures.
2. Verify all intended SSH settings with `sshd -T`, all UFW rules for IPv4/IPv6, AppArmor state, sysctl runtime values, journald config, update timers, time zone, and disk state.
3. Perform one controlled reboot. Reconnect using the new administrator key, then repeat the checks.
4. Only with explicit authorization after post-reboot success, remove obsolete root SSH authorized keys and any superseded administrator keys from the server. Archive old local private keys rather than deleting them unless the user explicitly requests deletion.

## Completion report

State the administrator username, backup location, SSH policy result, permitted inbound ports, automatic-update/reboot policy, AppArmor and UFW state, reboot result, and the status command. Call out intentionally deferred work such as web-server ports or application deployment.
