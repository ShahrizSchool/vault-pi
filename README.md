# Password Manager 

A self-hosted password manager built on dedicated Raspberry Pi hardware and designed around network isolation. Vaultwarden runs in a Docker container and is reachable only through a private Tailscale network, with no exposure to the public internet or the local network. The build follows a phased approach covering container fundamentals, host hardening, isolation verification, deployment, encrypted backups, and multi-user rollout. Every security control is validated by testing rather than assumed from configuration. This repository documents the architecture decisions, the reasoning behind them, and the troubleshooting encountered during the build.

## Build plan

The host is fully hardened and verified before I store a single real credential
on it. I confirm every control by attempting the connection it should block,
not by reading its configuration.

### Phase 0 - Container fundamentals

- Containers against virtualization, images and layers, Dockerfiles, Compose, networking, volumes, container security practices.
- TryHackMe rooms plus sandbox practice. Storage, database, and transport decisions locked.

[Phase 0 Report](phases/phase-00-container-fundamentals.md)

### Phase 1 - Host provisioning

- Flashed Lite 64-bit headless. Key-only SSH from first boot. Non-default username. Full patch. DHCP reservation.

[Phase 1 Report](phases/phase-01-host-provisioning.md)

### Phase 2 - Host hardening

- ed25519 key-only SSH, password authentication disabled
- SSH account whitelist, agent and TCP forwarding disabled
- Root login refused over SSH and root account locked
- Sudo password requirement verified
- Host firewall enabled, default deny inbound, IPv4 and IPv6
- Intrusion prevention watching the SSH service on the systemd journal
- Unattended security upgrades enabled and verified
- Wi-Fi and Bluetooth disabled at the device tree level
- mDNS responder disabled, service and socket
- Listening port baseline recorded for later comparison
- Time synchronization verified
- Bootloader firmware updated
- Private key backed up to a second location

[Phase 2 Report](phases/phase-02-host-hardening.md)

### Phase 3 - Mesh VPN and network isolation

- VPN client installed on the host and joined to the tailnet
- MFA enabled at the identity provider, recovery codes stored offline
- Key expiry disabled on the host, retained on client devices
- Default-deny access policy with a single explicit grant
- Provider's own SSH service removed from the policy
- Host tagged, client devices left under user ownership
- Firewall rewritten to accept SSH on the VPN interface only
- Local network path confirmed closed

[Phase 3 Report](phases/phase-03-mesh-vpn-isolation.md)

### Phase 4 - Isolation verification

- Scanned from a non-member device on the local network, all ports filtered
- SSH to the local address times out, VPN path works at the same moment
- Tested from an outside network against the public IPv6 address, no connection
- Confirmed the test path itself before trusting the negative result
- Results recorded as evidence

[Phase 4 Report](phases/phase-04-isolation-verification.md)

### Phase 5 - Container runtime installation

- Install the container engine and Compose plugin
- Evaluate daemon group membership as a privilege-escalation path before
  granting it
- Publish a port from a throwaway container, then re-run the Phase 4 tests. The
  daemon writes packet-filter rules ahead of the host firewall

### Phase 6 - Application deployment

- Compose file with a named volume and the port bound to the VPN interface only
- Strong admin token
- Public signups disabled after account creation
- HTTPS for the web vault over the tailnet

### Phase 7 - Application hardening

- Strong master passphrase, KDF raised to Argon2
- 2FA on the vault account
- Admin panel restricted or disabled after setup
- Intrusion prevention jail on application logs
- Update cadence defined and documented

### Phase 8 - Client rollout

- Mobile app, self-hosted URL, system autofill provider
- Desktop app and browser extension
- Confirm sync on and off the home network
- Migrate personal credentials

### Phase 9 - Backups

- Destination and method for the application data directory
- Encrypt the backups
- Automate the schedule
- Run a real restore test to a fresh container

### Phase 10 - Family rollout

- Individual accounts with separate master passwords
- Sharing through organization collections
- Onboarding walkthrough for each user

### Phase 11 - Documentation

- Build and hardening log
- Architecture diagram
- Publish with no secrets committed

### Phase 12 - Ongoing hardening (continuous)

**Weekly:** review intrusion-prevention and application logs for failed logins
and admin panel hits. Confirm unattended upgrades ran. Verify the latest backup
exists and is non-zero.

**Monthly:** patch and reboot if a kernel update landed. Pull updated images,
redeploy, verify the service. Read release notes for security fixes before
updating. Audit the VPN device list and access-control policy against reality.

**Quarterly:** full restore test to a fresh container. Re-run the Phase 4
isolation tests. Review firewall rules and listening ports for drift. Audit user
accounts and authorized keys. Review the vault for weak, reused, or breached
credentials.

**Annually:** rotate the SSH key and admin token. Rotate the master passphrase
if warranted. Review whether the architecture still fits. Update documentation
to match the build.

**Standing rules**

- Never expose the host to the public internet, including temporarily
- Never commit secrets, tokens, or keys
- Pin image versions and read release notes before updating
- Test every change against the Phase 4 isolation criteria before closing it
- Log every change with the date and the reason

## Repository structure

```
README.md                 Overview, architecture, build plan
phases/
  phase-00-*.md           Container fundamentals and design decisions
  phase-01-*.md           Host provisioning and troubleshooting log
```

Phase files record decisions and the reasoning behind them rather than
step-by-step instructions.

## Omitted from this repository

Hostnames, IP addresses, usernames, MAC addresses, key material, tokens, and
network topology. Examples use placeholders.

