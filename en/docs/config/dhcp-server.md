---
hide:
  - toc
---

# DHCP Server

SmartDNS provides a plugin-based DHCP server (`dhcp_server.so`) supporting DHCPv4, DHCPv6, and Router Advertisements (RA) on a single interface. It is disabled by default and must be enabled in configuration.

Note:
* The DHCP server uses the plugin mechanism. Statically compiled SmartDNS binaries do not support loading plugins.
* Build with `make WITH_DHCP=1` (or use a distribution package that includes `dhcp_server.so`).

## Enable DHCP Server

Load the plugin with `plugin dhcp_server.so` and configure options with the `dhcp_server.` prefix in `smartdns.conf`. Example:

```shell
# Load the DHCP server plugin
plugin dhcp_server.so

# Resolve hostnames from DHCP leases in DNS and reverse DNS (same path as dhcp_server.lease-file)
dnsmasq-lease-file /var/lib/smartdns/dhcp.leases
# Allow resolving name.lan in addition to name
local-domain lan

# Enable DHCP server and specify the interface
dhcp_server.enable yes
dhcp_server.interface br-lan
dhcp_server.lease-time 43200

# IPv4 configuration
dhcp_server.ipv4.range 192.168.1.100-192.168.1.249
dhcp_server.ipv4.domain-name lan
dhcp_server.ipv4.static-lease 02:00:00:00:00:01,192.168.1.10,nas
dhcp_server.ipv4.static-lease 02:00:00:00:00:02,192.168.1.11

# IPv6 configuration
dhcp_server.ipv6.enable yes
dhcp_server.ipv6.mode managed,slaac,pd
```

Notes:
* List options (such as `ipv4.range`, `ipv4.option`, `ipv4.static-lease`, etc.) can be specified on multiple lines, and each line can hold multiple items separated by `;`. For non-list options, the last line takes effect.
* Long static lease lists can be placed in a separate file and included using SmartDNS's `conf-file` directive.
* Each kind of static reservation is limited to 1000 entries, and up to 1000 active leases (IPv4, IPv6, and delegated prefixes combined) are held at a time.
* Unknown `dhcp_server.` keys are ignored.
* If a setting fails validation, DHCP remains stopped with an error in the log while DNS continues running. If the specified interface is not ready yet, the plugin retries automatically.

## Options

For the full `dhcp_server.*` configuration options table, see [Configurations - DHCP Plugin Configuration](../configuration.md#dhcp-plugin-configuration).

## Replacing dnsmasq (IPv4)

* Address allocation (by hardware address, `client-id` first), static reservations, and IPv4 lease file format follow dnsmasq 2.90 in authoritative mode, so devices receive the same IP addresses.
* After stopping dnsmasq, you can point `dhcp_server.lease-file` to dnsmasq's lease file (or a copy of it) for a seamless migration, and vice versa.
* Intentional differences from dnsmasq:
  * A `REQUEST` naming another server is ignored (dnsmasq sends a `NAK`).
  * Replies are sent only to port 68 of the broadcast address or `ciaddr`, never unicast to an address the client does not have yet.
  * Hostnames `wpad` and `localhost` are not accepted from clients.
  * Relayed requests, BOOTP, and netboot options are not supported.

## IPv6 and Migrating from odhcpd

* Addresses and delegated prefixes (PD) are chosen the same way as `odhcpd`, so devices keep their addresses when replacing `odhcpd`.
* Leases store the interface ID (or subnet number of a delegated prefix) rather than a full address; when the upstream prefix changes, the interface ID remains the same. Deprecated or removed prefixes are announced for up to two hours with zero lifetimes (RFC 9096) so clients request new addresses promptly.
* Delegated prefixes install a route (protocol number `212`) via the client's link-local address, which is removed when the lease ends (leftover routes from a crash are cleaned up on next start). Adding routes requires `CAP_NET_ADMIN`; if SmartDNS runs as a non-root user, this capability must be retained.
* To migrate from `odhcpd`, stop it and set `dhcp_server.ipv6.odhcpd-lease-file` to its lease file (e.g. `/tmp/odhcpd.leases`, supports OpenWrt 23.05 to 25.12 format). The interface name in that file must match `dhcp_server.interface`.

## DNS Hostname Resolution

The SmartDNS core checks `dnsmasq-lease-file` every second. The `dhcp_server.so` plugin replaces the lease file atomically, so newly assigned hostnames resolve within a second. Expiry-only updates are written every quarter of the lease time (at most 300 seconds).
