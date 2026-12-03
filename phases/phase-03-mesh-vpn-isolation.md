# Phase 3 - Mesh VPN and Network Isolation

I moved the host onto a private mesh VPN and closed the local network path entirely. SSH now answers on the VPN interface and nowhere else.

## The problem this phase solves

A mesh VPN does not isolate anything by itself. By default every device on the
tailnet can reach every other device, so joining the host to one does not reduce
its exposure. It moves the host onto a different network and changes who the
neighbours are.

That means the work splits into two jobs that are easy to blur together.

1. Get the host onto the tailnet and reachable by my own devices
2. Restrict the tailnet, so only chosen devices can reach the host

## Ordering, and why it mattered

If I bound SSH to the VPN interface before the VPN was proven working, I would have had no way in at all. So the local network path stayed open as a fallback through every step, and I kept a live session on it the whole time.

The sequence I used:

1. Identity provider account with MFA enabled
2. Install the VPN client on the host
3. Authenticate and confirm the host appears in the admin console
4. Disable key expiry for the host
5. Install the client on my phone and desktop
6. SSH over the VPN address and confirm it works
7. Write the access policy and tag the host
8. Confirm VPN SSH still works under the new policy
9. Rewrite the firewall to bind SSH to the VPN interface
10. Confirm from a local network device that the host no longer answers


## Identity and authentication

The VPN has no password of its own. Authentication is delegated entirely to an
external identity provider, which means **that account is a credential to my
password vault.** Anyone who takes it over can add a device to the tailnet.

I considered creating a dedicated account used for nothing else. The separation
is appealing, and it keeps a compromise of my main identity away from the vault.
I decided against it for two reasons.

A rarely used account is a rarely monitored account. I would not notice a
suspicious login on something I sign into twice a year. And account recovery on a
new, low-activity account is the hardest kind to complete, which matters a great
deal once the VPN becomes the only path into the host.

I used an account I already sign into regularly, which is not my primary email.
Email accounts are the master key to everything else through password resets, so
keeping the tailnet off that identity gets most of the separation benefit without
the dormancy and recovery problems.

MFA is enabled at the identity provider, not in the VPN console. On the free
plan there is nothing to enable there, because there is no password to protect.
Recovery codes are stored offline on paper. Storing them in a password manager
would be circular, since the manager I am building sits behind this account.

## Key expiry

Node keys expire by default and the device drops off the tailnet until a human
reauthenticates it in a browser.

**I disabled expiry on the host and left it enabled on my client devices.**

Same setting, opposite decision, because the consequence differs. On a headless
host whose only access path is the VPN, expiry is a scheduled lockout with a
six month fuse, and it fires on a day I have forgotten this decision exists. On
a phone or a desktop it is a browser prompt I answer while holding the device.

Expiry also does real work on clients. A lost or forgotten device falls off the
tailnet on its own. I would revoke it manually the moment I noticed, but expiry
covers the case where I do not notice.

Blanket advice to disable key expiry is common. It is correct for servers and
wrong for the devices people carry.

## Device ownership and tags

Tags exist for devices with no human owner. A tagged device is owned by the tag
rather than by a user account, which is right for a server and wrong for a
laptop.

I tagged the host and left my client devices owned by my account. That gives the
isolation I wanted without tagging personal hardware, because a server added for
a future project joins with its own tag and is therefore not a member of my user
group. It gets nothing from the policy unless I write a rule for it.

The one thing this allows is a future client device I sign in myself. That is my
own device under my own identity, which is a reasonable thing to trust.

## Access policy

The default policy shipped with two things worth fixing.

**It contained both an older rule model and a newer one, each allowing
everything.** Access is permitted if either model allows it, so a restrictive
rule written in one would have done nothing while the other stayed open. This is
a quiet failure. The policy would have looked locked down and would not have
been. I collapsed it to the newer model and deleted the older block.

**It enabled the VPN provider's own SSH server.** That is a second SSH service
authenticating through tailnet identity rather than through the daemon I
hardened in Phase 2. Leaving it on would have routed around the key requirement,
the user whitelist, the attempt limits, and the intrusion prevention jail. I
removed it, so the hardened daemon remains the only way in.

The resulting policy is default deny.

One rule. Devices owned by my account may reach the vault host on SSH and
HTTPS. Everything else is denied, including anything added later that I forget
to think about.

That last point is the design decision. A policy written as "allow everything,
then add exceptions" fails open when I forget a rule. Written as "deny
everything, then add grants," it fails closed. Same outcome when I remember,
opposite outcome when I do not.

HTTPS is granted in advance for the application in Phase 6. Granting a port with
nothing listening behind it costs nothing.

## Firewall

I added the interface bound rule before removing the broad one, so there was
never a gap where neither applied.

The host now accepts inbound SSH on the VPN interface only, on both IPv4 and
IPv6. The wired interface accepts nothing. A compromised device on my local
network cannot complete a connection to this host. The port does not refuse the
connection, it does not answer at all.

I did not open the VPN's direct connection port inbound on the wired interface.
Leaving it closed may push some connections onto the provider's relay
infrastructure, which costs latency I will never notice on a password manager
and keeps the local facing interface fully closed. That is a deliberate trade.

## Troubleshooting

### Tagging client devices broke them, and was close to one way

I initially tagged my phone and desktop alongside the host, intending to write
access rules between tags.

Both clients dropped off the tailnet. Tagging transfers device ownership from
the user account to the tag, and the clients lost their sessions in the
transfer. Remote SSH stopped working, which looked at first like an access
policy problem.

It was not. Diagnosing it meant checking the layer below SSH. The VPN status
output showed one client as offline, which located the fault immediately and
ruled out the policy, since the policy was still permissive at that point.

Undoing it was the real lesson. **A tag can be added from the admin console in
one click and cannot be removed there.** The console refuses, and says the only
way to remove all tags from a machine is to reauthenticate it, with whoever
reauthenticates becoming its owner. I had to log out and back in on each device
physically.

Removing the tag from the policy file first made it worse. The tag became
orphaned, still attached to the devices and no longer defined anywhere, so it
granted nothing while still holding ownership.

Two things I took from it:

- Tags are for unattended devices. Using them on hardware a person signs into
  works against their design
- A one click action that requires physical access to undo deserves more thought
  than a one click action usually gets. If I had tagged a device I could not
  reach, I would have had a problem

The fix was to reauthenticate both clients, which returned ownership to my
account, and write the policy around user ownership instead.

## Carried forward

**HTTPS is granted in the VPN policy but not yet allowed in the host firewall.**
Since nothing listens on that port until Phase 6.
