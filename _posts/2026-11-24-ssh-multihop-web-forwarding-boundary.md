---
layout: post
title: SSH 多跳访问边缘网页：本地转发的连接究竟从哪里发起
date: 2026-11-24 08:00:00 +0800
author: edyang
header-style: text
catalog: true
tags:
- SSH
- 网络排障
- 边缘计算
tech_note: true
note_id: ssh-multihop-web-forwarding-boundary
permalink: /tech/2026/11/24/ssh-multihop-web-forwarding-boundary/
excerpt: 从管理服务器访问网页端口超时出发，拆开本地监听、SSH 跳转与最终 TCP 连接，给出可核对的转发配置和分段排查方法。
privacy_reviewed: true
content_revision: 3
images:
- /img/tech-notes/ssh-multihop-web-forwarding-boundary.svg
technology_since: '2016-08-01'
---

远程维护边缘设备时，经常先进入一台跳板机，再登录管理服务器。终端已经能执行命令，看起来离设备只差“把网页转出来”这一步。但从管理服务器请求设备网页仍然超时，此时直接增加 SSH 本地转发，往往只是把同一个超时搬到了自己的浏览器里。

本文讨论一个通用问题：浏览器位于运维电脑，设备网页在另一侧网络，途中经过跳板机与管理服务器。已有现象是管理服务器上的 HTTP 连接尝试超时，而 SSH 登录本身可用；没有证据表明目标网页已经恢复。研究的关键不是换一个隧道工具，而是先判断：**最终向网页端口发起 TCP 连接的，到底是哪一台机器？**

以下使用保留示例域名、通用角色和演示端口，不对应真实环境。端口转发只承载获准访问的服务，不改变原有网络权限。

![两种 SSH 本地转发拓扑：终点为管理服务器时由管理服务器连接设备，终点为边缘设备时由设备连接自身回环网页端口](/img/tech-notes/ssh-multihop-web-forwarding-boundary.svg)

## 1. 先区分四个角色和两类连接

给四个角色命名：C 是运维电脑，J 是跳板机，M 是管理服务器，E 是边缘设备。浏览器可能运行在 C，也可能运行在 J。`-L` 中的“本地”，指运行 SSH 客户端的机器，不是当前思维上认为的“自己的电脑”。

如果先远程打开 J 的桌面，再在 J 上运行 SSH，那么监听端口就在 J。此时在 C 的浏览器访问 `127.0.0.1`，连接的仍是 C 自己，不会自动落到 J。反过来，若在 C 上使用 ProxyJump，监听端口才会留在 C。

另一条边界是 SSH 链路与目标连接的区别。`-J` 指定怎样到达最终 SSH 服务器；`-L` 的目标地址由那个最终服务器连接和解析。中间跳板可以帮助到达 SSH 终点，却不会自动为终点补上通往设备网页的路由。

| 写法中的对象 | 谁使用它 | 应当验证什么 |
| --- | --- | --- |
| 本地绑定地址与端口 | SSH 客户端所在机器 | 端口未被占用，浏览器也在这里 |
| 跳板 SSH 地址 | 前一跳或本地客户端 | SSH 可达、身份及转发权限 |
| 最终 SSH 服务器 | 经跳板建立的 SSH 会话 | 登录及目标连接权限 |
| `-L` 右侧目标地址与端口 | 最终 SSH 服务器 | DNS、路由、端口及应用响应 |

例如终点为 M，目标写 E 的网页地址，连接就从 M 发往 E。M 上的请求已超时，增加 C 到 M 的 SSH 隧道通常不会修复 M 到 E 这一段。

## 2. 在发起连接的机器上取证

不要把 Windows PowerShell 命令直接复制到 Linux 终端。`Test-NetConnection` 是 PowerShell 环境中的工具，Linux shell 报找不到命令，并不是目标端口拒绝访问的证据。需要先确认命令究竟在哪台机器、哪种 shell 中执行。

下面命令用于 **M 的 Linux shell**，要求已经安装 curl。将 `EDGE_HOST` 替换为 M 可解析的设备名，`WEB_PORT` 替换为实际网页端口。示例的 `edge.example` 是占位域名，不能直接访问真实设备。

```bash
EDGE_HOST='edge.example'
WEB_PORT='1880'
curl --noproxy '*' -v --connect-timeout 5 --max-time 10   "http://${EDGE_HOST}:${WEB_PORT}/"
```

显式绕过代理，是为了检查 M 到 E 的直接路径，避免代理环境变量把请求送到另一台机器。只有直连符合现场访问策略时才这样测试；如果正式入口必须经过代理，应另测代理路径并分别记录结果。

`--connect-timeout` 限制连接阶段，`--max-time` 限制整次操作。连接阶段超时、连接被拒绝、已经返回 HTTP 错误是不同证据：前者还可能来自路由、过滤或设备离线；拒绝说明收到拒绝响应，可能是无监听或主动拒绝；401、403、404、502 则说明某个 HTTP 服务已经回答，需要继续识别它是谁。

在不附带凭据的诊断请求中使用详细输出；分享日志前删除地址、请求头和业务内容。如果增加登录信息，不能继续把完整详细日志当作可公开资料。

如果能够进入 E，在 **E 的 Linux shell** 检查：

```bash
ss -lnt 'sport = :1880'
curl --noproxy '*' --connect-timeout 3 --max-time 5   http://127.0.0.1:1880/
```

这里同样要把 1880 换成实际端口。只监听回环地址时，E 自己可能能访问，M 却无法通过 E 的网卡地址访问。容器内监听、宿主机发布端口和防火墙又是不同层次：容器内有进程，不证明宿主机已有入口。不要为了试通就先把所有端口绑定到所有接口。

若 E 本机也失败，先解释服务监听与启动状态；若 E 本机成功而 M 失败，再查接口绑定、网络路径与访问控制。ping 不通不能单独证明 TCP 端口不通，ping 通也不能替代网页请求。

## 3. 方案 A：以管理服务器为 SSH 终点

这个方案要求 M 已经能连接 E 的网页。适用于 E 不提供 SSH、但 M 到 E 的网页路径已获准且可用的环境。

在运行浏览器的 C 上准备下面的 SSH 客户端配置片段，合并到自己的 SSH 配置中。`HostName`、`User` 和 `Port` 都需要由实际环境提供；不同机器可以使用不同账号与密钥。本例不包含任何凭据，身份文件可用已有的安全配置指定。

```sshconfig
Host ops-jump
    HostName jump.example
    User maint
    Port 22

Host ops-management
    HostName management.example
    User maint
    Port 22

Host ops-edge
    HostName edge.example
    User maint
    Port 22
```

随后在 **C 的终端** 运行，保留前台窗口便于看错误：

```bash
ssh -J ops-jump -N   -L 127.0.0.1:18880:edge.example:1880   -o ExitOnForwardFailure=yes   -o ServerAliveInterval=30   -o ServerAliveCountMax=3   ops-management
```

这是一条需替换配置后运行的操作示例，要求 OpenSSH 7.3 或更高版本支持 `-J`，并要求两侧 SSH 服务允许对应转发。浏览器在 C 打开 `http://127.0.0.1:18880/`。本地端口冲突时只改左侧 18880，并同步浏览器地址；右侧 1880 是目标服务端口。

回环绑定使端口仅供本机访问，避免无意把远程管理网页分享给所在网络。不要为解决连接失败而关闭主机指纹校验；首次连接应通过独立可信渠道核对指纹。这个方案也不需要启用 agent forwarding。

`ServerAliveInterval` 及计数用于发现 SSH 链路失去响应，不是目标网页的健康检查。`ExitOnForwardFailure=yes` 能帮助发现监听等转发建立失败，却不会保证后续目标连接成功。SSH 没有退出、端口看起来在监听，都不足以证明网页可用；必须再从 C 发起实际 HTTP 请求。

## 4. 方案 B：让边缘设备成为最终 SSH 终点

若 M 到 E 的网页端口不可达，但 M 可以连接 E 的 SSH，且 E 自己能访问回环网页端口，可以让 E 成为最终 SSH 服务器。使用上面的别名配置，在 C 上运行：

```bash
ssh -J ops-jump,ops-management -N   -L 127.0.0.1:18880:127.0.0.1:1880   -o ExitOnForwardFailure=yes   -o ServerAliveInterval=30   -o ServerAliveCountMax=3   ops-edge
```

这里两个 `127.0.0.1` 分属两台机器：左侧是 C 的监听，右侧是 E 自己连接的回环地址。J 需要能到达 M 的 SSH，M 需要能到达 E 的 SSH，E 需要允许本地转发并可访问自身网页。这个方案不要求 M 直接访问 E 的网页端口，却要求原本就存在一条获准的 E SSH 访问路径。

它不能凭空解决 E 不在线、M 到 E 完全没有网络或没有合法登录身份的问题。网页端口被网络策略明确禁止时，也要先确认通过设备 SSH 访问是否在授权范围内，不能把端口转发当作绕过策略的办法。

两种方案没有普遍优劣：A 少一个设备 SSH 会话，适合管理网提供统一访问；B 可承接只在设备回环提供的维护服务。选择依据是实际可达关系与运维政策，而不是跳数越多越可靠。

## 5. SSH 通了，网页还可能在哪一层失败

建立转发后，再在 C 上执行与浏览器相同入口的请求：

```bash
curl --noproxy '*' -v --connect-timeout 3 --max-time 8   http://127.0.0.1:18880/
```

| 现象 | 下一步检查 | 不应采取的推断 |
| --- | --- | --- |
| 本地端口绑定失败 | C 上端口占用及监听地址 | E 的网页服务已经故障 |
| `administratively prohibited` | 对应 SSH 服务器的转发限制及日志 | 关闭防火墙就一定解决 |
| `connect failed: Connection refused` | 最终服务器到右侧目标的连接 | SSH 密码一定错误 |
| 本地 TCP 建立后没有网页响应 | 最终目标、HTTP 服务和超时阶段 | 本地监听证明端到端成功 |
| HTML 返回，但视频或实时数据失败 | 子资源地址、WebSocket、媒体协议与来源限制 | 一条网页隧道覆盖全部设备能力 |

HTTP 页面可能生成绝对地址，重定向到设备域名；WebSocket 也可能连接另一个端口。浏览器入口换成回环后，Host、Origin、Cookie 作用域和 HTTPS 证书匹配条件会改变。此时先检查开发者工具中实际失败的请求，不要直接关闭证书验证或来源校验。

SSH 的 TCP 转发也不是通用媒体代理。一条维护网页隧道不能据此承诺 WebRTC 的 UDP 媒体路径可用。若要长期承载多服务，需要有明确域名、TLS、认证和协议设计的统一入口，不能把一次排障用的本地端口长期当作产品架构。

从 `ssh -v` 或 `-vv` 获取日志时，只保留相关阶段并先脱敏。服务端转发策略还可能由 `AllowTcpForwarding`、`PermitOpen` 以及账号密钥限制共同决定，应由管理员核查，不能仅凭能够进入 shell 就认定有全部转发权限。

## 6. 结论：每一段成功都要对应一个发起点

这个问题最有价值的证据，是管理服务器发起的网页连接已经超时。它提示先检查最终连接段，而不是不断尝试新的本地端口。现有材料不足以确认超时来自路由、过滤、设备供电还是服务监听，因此本文没有给出“已经修好”的结论。

可重复的处理顺序是：确定浏览器和 SSH 客户端所在机器，验证最终 SSH 服务器到网页的访问，再选择 A 或 B，最后从浏览器所在机器核验完整 HTTP 请求及必要子资源。每一步都回答“谁连接谁”，故障才能落到具体边界上。

这也把[远程现场排障中的只读取证](/tech/2026/08/06/remote-debugging-readonly/)落实成一条可执行的网络路径，而不是把“登录成功”泛化成“整套系统可用”。

## 参考资料

- [OpenSSH 7.3 发布说明](https://www.openssh.org/txt/release-7.3)：2016 年已提供 ProxyJump 与 `-J`，本文不依赖较新版本专有选项。
- [OpenSSH ssh 手册](https://man.openbsd.org/ssh)：本地转发、跳板和客户端命令参数。
- [OpenSSH ssh_config 手册](https://man.openbsd.org/ssh_config)：转发建立失败与目标连接失败的区别、保活及客户端配置。
- [curl 命令行文档](https://curl.se/docs/manpage.html)：连接超时、总超时及显式代理控制；本文只使用早已有的基础选项。
