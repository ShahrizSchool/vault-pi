# Phase 2 - Host Hardening

I hardened the base OS before installing anything that would hold credentials. 

## SSH daemon

The imaging tool had already written a config fragment setting
`PasswordAuthentication no`. 

No conflict existed, so I added a separate fragment rather than editing the vendor's file. That keeps my changes identifiable and survives a vendor update to their own fragment.

What I set, beyond key-only authentication:

| Directive | Effect |
|---|---|
| `PermitRootLogin no` | No root session over SSH regardless of key |
| `AllowUsers` | Whitelist. Any account created later cannot log in unless listed |
| `MaxAuthTries 3` | Caps attempts per connection |
| `LoginGraceTime 30` | Closes unauthenticated sockets quickly |
| `AllowTcpForwarding no` | Removes the host as a pivot into the rest of the network |
| `AllowAgentForwarding no` | Prevents a compromised host from using my forwarded agent |
| `X11Forwarding no` | No use on a headless host |
| `PermitEmptyPasswords no` | Explicit, even though password auth is off |

`AllowUsers` is the one worth calling out. It converts SSH from "any valid account" to a whitelist, which means an account an attacker adds later still cannot authenticate.

I did not repeat `PasswordAuthentication` in my fragment. Declaring the same directive in two files is how future me ends up tracing which one took effect.

I validated syntax with `sshd -t` before restarting, kept the existing session open, and tested a new connection from a second terminal before closing anything. There is no working console on this host, so a bad sshd config is not recoverable without pulling the card.

## Root account

Disabling root over SSH and locking the root account are different controls, so I did both.

`PermitRootLogin no` closes the SSH path. Locking the account prefixes the password hash with a character that no input can produce, which closes password authentication as root everywhere, including at a console and through `su`.

I verified against the shadow file rather than the summary flag.

Worth being precise about what this does not do. `sudo` still yields a root shell, because sudo authenticates the calling user and never consults root's password field. That path stays open by design, since it is how I administer the machine. Locking root removes password-based root logins. `PermitRootLogin no`
removes SSH-based ones. `AllowUsers` removes everything not on the list. The coverage comes from the overlap, not from any one of them.

## Sudo

I confirmed sudo actually prompts for a password by clearing the cached credential first with `sudo -k`. Without that, a recent successful authentication makes an unprotected sudo look protected.

This matters more than it looks, because Phase 5 adds my user to the container daemon's group. That group is already root-equivalent. Passwordless sudo on top of it would mean any process running as me reaches root with no friction at all.

## Host firewall

Default deny inbound, allow outbound, with SSH explicitly permitted.

Rule order matters here more than the rules do. I added the SSH allow rule before enabling the firewall. Reversing those two steps locks you out of a headless host with no console.

I confirmed IPv6 was covered rather than assuming it. A v4-only firewall on a dual-stack host is a real gap, and the v6 rule appearing in the status output is the proof.

I skipped connection rate limiting on SSH. It adds little against key-only authentication and complicates the Phase 4 isolation tests.

This rule set is temporary. Phase 3 replaces it with interface-aware rules that allow inbound traffic on the VPN interface only and nothing on the wired interface.

The status output also showed the forward policy as disabled. That is fine now and is a known source of container networking problems, so it is flagged for Phase 5 rather than changed blind.

## Intrusion prevention

I configured fail2ban with the systemd journal backend rather than the default file backend.

## Automatic security updates

Enabled and confirmed active in the periodic configuration. Installed but not enabled is the common failure, and it looks identical to working from the outside.

I am also planning automatic reboots on a fixed overnight schedule. A kernel patch does nothing until reboot, and a few minutes of downtime at a set hour beats running a known-vulnerable kernel for weeks. Containers return on their own with a restart policy.

## Attack surface reduction

**Radios disabled at the device tree level.** This host is wired. Wi-Fi and Bluetooth are attack surface that needs physical proximity rather than network access, and Bluetooth in particular has a long history of remote exploits that
require no pairing.

I disabled both through boot configuration overlays rather than `rfkill` or a service. The overlay stops the kernel initializing the hardware at all. `rfkill` is reversible by anything running as root, and disabling a service leaves the driver loaded. Verification is a completely empty device list, meaning the
kernel has no radio hardware rather than having it present and blocked.

**mDNS responder disabled, service and socket.** The responder continuously broadcasts the host's name and services to every device on the network. Given what I already found on the gateway status page in Phase 1, that is a second channel announcing this host's existence and purpose.

Disabling the service was not sufficient. Its socket unit stayed active, and socket activation restarts the service on the first incoming request. I disabled the socket separately and verified it inactive.

**Listening port baseline recorded.** Only the SSH daemon listens, on IPv4 and IPv6.

I saved that output deliberately. It is the before picture for Phase 5, where publishing a container port can bind every interface while the firewall continues to report default deny. Comparing against a known baseline is faster and more reliable than trying to remember what normal looked like.

**Time synchronization verified.** Clock drift breaks TLS certificate validation in Phase 6 and time-based one-time passwords in Phase 7. A vault I cannot log into because the clock drifted is a bad thing to discover later.



