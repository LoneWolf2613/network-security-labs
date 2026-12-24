# Network Security Labs

Hands-on networking and network-security practice inside my isolated lab
(Kali + Ubuntu VMs, host-only/internal network — no traffic leaves my machine).

## Labs planned / in progress
- [ ] IP addressing, subnets, and gateways — explained with my own lab network
- [ ] DNS: how name resolution works, observed in Wireshark
- [ ] TCP vs UDP: handshake capture and analysis in Wireshark
- [ ] Port scanning my own target VM with Nmap (and reading the results properly)
- [ ] Common services and their ports (SSH, HTTP, DNS, DHCP)
- [ ] Firewall basics: allowing/blocking traffic on my target VM
- [ ] Detecting a scan: what scanning looks like from the defender's side

## Safety
Every scan and capture in this repo targets only my own lab VMs.
Scanning networks you do not own or have permission to test is illegal
in most places — don't do it.

See `wireshark-lab-template.md` for my capture-analysis format.
