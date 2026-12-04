# Phase 4 - Isolation Verification

I tested the controls from Phase 3 configuration that produced them.

## Tests and results

I scanned from a virtual machine that is not a member of the tailnet. That is closer to the real threat than scanning from my own desktop, which is a tailnet member even when it uses the local route.

Ports report **filtered**, not closed. The host drops the packet instead of rejecting it, so nothing comes back at all. Closed would mean the host answered and said no, which confirms something is there.

The full sweep is slow for the same reason. Nothing replies, so the scanner waits out a timeout on every one of 65535 ports. If those ports were closed it would finish in under a minute. 

UDP results are weak evidence and I recorded them as such. UDP has no handshake. Every port came back as open or filtered because the scanner cannot distinguish them.

## The IPv6 test

This is the result that matters most, and it is the one most home setups never run.

I ran it from my phone on cellular, with wifi and the VPN off, against the
host's global IPv6 address on the SSH port. Nothing connected.

## What this phase establishes

The host does not answer on the local network, on any TCP port, on either protocol. It does not answer from the public internet, including on a globally routable address with no translation in the path. The VPN route works throughout.

A compromised device on my own network cannot open a connection to this host.




