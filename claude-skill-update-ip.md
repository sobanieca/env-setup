---
name: update-ip
description: Limit SSH on this server to one IPv4 address with two iptables rules at the top of INPUT (accept the SSH port from that address, drop it from everyone else), or move the limit to a new address. Use when asked to update, change or set the IP allowed to connect over SSH.
argument-hint: <ipv4-address>
disable-model-invocation: true
allowed-tools: Bash(sudo -n iptables -S:*) Bash(sudo -n iptables -L:*) Bash(sudo -n ss:*)
---

Goal: only the given IPv4 address can connect to this server's SSH port. Everyone else is dropped. ufw allows the SSH port from anywhere, so the limit is two plain iptables rules placed before the ufw chains, at the top of INPUT:

```
-A INPUT -s <ip>/32 -p tcp -m tcp --dport <ssh-port> -j ACCEPT
-A INPUT -p tcp -m tcp --dport <ssh-port> -j DROP
```

The rules are not saved on purpose: a reboot or `ufw reload` drops them and SSH is open to everyone again (ufw's own rule). That is fine, do not persist them (no iptables-persistent, no edits to `/etc/ufw/*.rules`).

New address: `$ARGUMENTS`

Steps:

1. If no address was given, or it is not a valid IPv4 address, ask for one and stop.
2. Find the SSH port: the port `sshd` listens on, from `sudo -n ss -Htlnp | grep '"sshd'`.
3. Show the current rules for that port: `sudo -n iptables -S INPUT | grep -- '--dport <port>'`, with their positions from `sudo -n iptables -L INPUT -n --line-numbers`.
4. Check open SSH sessions: `sudo -n ss -Htn state established '( sport = :<port> )'`. The DROP rule also matches packets of sessions that are already open, so a session from any other address than the new one is cut off once the old address is gone. If there is such a session, list its peer address and ask before going on.
5. Apply:
   - If the ACCEPT rule with `-s` for the port exists, replace it in place, at its line number: `sudo -n iptables -R INPUT <n> -s <ip>/32 -p tcp -m tcp --dport <port> -j ACCEPT`. Replacing in place keeps it above the DROP rule, there is no moment where both addresses or neither is allowed.
   - If the rules are missing (after a reboot), insert both at the top, DROP first so the ACCEPT ends up above it:
     `sudo -n iptables -I INPUT 1 -p tcp -m tcp --dport <port> -j DROP`, then
     `sudo -n iptables -I INPUT 1 -s <ip>/32 -p tcp -m tcp --dport <port> -j ACCEPT`.
   - If the address is already the allowed one, say so and change nothing.
   - Leave IPv6 (ip6tables) alone.
6. Show the first lines of `sudo -n iptables -S INPUT` and report the old and the new address in one or two sentences, mentioning that the limit is gone after a reboot.
