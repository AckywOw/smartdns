---
hide:
  - toc
---

# DHCP服务器

SmartDNS 提供了插件化的 DHCP 服务器功能（`dhcp_server.so`），支持在单个网络接口上提供 DHCPv4、DHCPv6 以及路由通告（RA）服务。默认情况下处于关闭状态，需要通过配置启用。

注意：
* DHCP 服务器采用插件机制，若 SmartDNS 程序为静态编译的版本，则不支持加载插件。
* 需在编译时启用 `make WITH_DHCP=1`（或安装包含 `dhcp_server.so` 的发行包）。

## 启用 DHCP 服务器

通过 `plugin dhcp_server.so` 加载插件，并在 `smartdns.conf` 中配置 `dhcp_server.` 前缀的参数。完整示例：

```shell
# 加载 DHCP 服务器插件
plugin dhcp_server.so

# 将 DHCP 租约中的主机名用于 DNS 与反向 DNS 解析，路径需与 dhcp_server.lease-file 一致
dnsmasq-lease-file /var/lib/smartdns/dhcp.leases
# 使 name.lan 也能解析，而不仅是 name
local-domain lan

# 启用 DHCP 服务器并指定接口
dhcp_server.enable yes
dhcp_server.interface br-lan
dhcp_server.lease-time 43200

# IPv4 配置
dhcp_server.ipv4.range 192.168.1.100-192.168.1.249
dhcp_server.ipv4.domain-name lan
dhcp_server.ipv4.static-lease 02:00:00:00:00:01,192.168.1.10,nas
dhcp_server.ipv4.static-lease 02:00:00:00:00:02,192.168.1.11

# IPv6 配置
dhcp_server.ipv6.enable yes
dhcp_server.ipv6.mode managed,slaac,pd
```

说明：
* 列表类型的配置项（如 `ipv4.range`、`ipv4.option`、`ipv4.static-lease` 等）可以分多行配置，也可以在同一行中使用 `;` 分隔多个条目；非列表类型的配置项以最后一行配置为准。
* 较长的静态租约列表可以单独存放在一个文件中，并通过 SmartDNS 的 `conf-file` 指令引入。
* 每种静态租约最多支持 1000 条，同时最多支持 1000 个活动租约（IPv4、IPv6 及前缀委派合计）。
* 未知的 `dhcp_server.` 配置项会被忽略。
* 若配置校验失败，DHCP 服务将保持停止并在日志中输出错误，DNS 服务不受影响；若指定的网络接口尚未就绪，插件会自动重试。

## 配置参数说明

完整的 `dhcp_server.*` 配置参数表请参考：[配置选项 - DHCP插件配置项](../configuration.md#dhcp)。

## 替换 dnsmasq（IPv4）

* 地址分配策略（按硬件地址、客户端标识 `client-id` 优先）、静态租约以及 IPv4 租约文件格式与权威模式下的 dnsmasq 2.90 保持一致，同一设备可获得相同的 IP 地址。
* 停止 dnsmasq 后，可直接将 `dhcp_server.lease-file` 指向原 dnsmasq 租约文件（或其副本）实现平滑迁移，反之亦然。
* 与 dnsmasq 的主要差异：
  * 不会对指向其他服务器的 `REQUEST` 发送 `NAK`（直接忽略）。
  * 响应报文仅发送至广播地址或 `ciaddr` 的 68 端口，不向客户端尚未拥有的地址发送单播。
  * 不接受客户端上报的 `wpad` 和 `localhost` 主机名。
  * 不支持中继请求（Relay）、BOOTP 及网络启动（netboot）选项。

## IPv6 与 odhcpd 迁移

* 地址与前缀委派（PD）的选择方式与 `odhcpd` 一致，替换 `odhcpd` 时设备可保持原有地址。
* 租约记录的是接口 ID（或委派前缀的子网号）而非完整地址，上游前缀变化时接口 ID 保持不变；旧前缀失效后最多通告 2 小时（lifetime 为 0，符合 RFC 9096），促使客户端立即请求新地址。
* 委派前缀会通过客户端的链路本地地址添加路由（协议号 `212`），租约结束时自动清理；若发生异常退出，下次启动时会自动清理残留路由。添加路由需要 `CAP_NET_ADMIN` 权限，若 SmartDNS 以非 root 用户运行，需保留该能力。
* 从 `odhcpd` 迁移时，先停止 `odhcpd`，并将 `dhcp_server.ipv6.odhcpd-lease-file` 指向其租约文件（如 `/tmp/odhcpd.leases`，支持 OpenWrt 23.05 至 25.12 格式），文件中的接口名需与 `dhcp_server.interface` 一致。

## DNS 主机名解析

SmartDNS 核心会每秒检查一次 `dnsmasq-lease-file` 指定的租约文件。`dhcp_server.so` 插件以整体替换的方式更新租约文件，因此新分配的主机名可在 1 秒内生效。仅续期导致的过期时间变更会按租约时间的四分之一周期写入（最长不超过 300 秒）。
