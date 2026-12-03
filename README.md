# tailscale-derp

一条命令在 Linux 服务器上自建 **Tailscale DERP 中转**（derper），不需要域名、不需要在服务器上装 Go。

- **纯 IP 模式**：derper 自动生成自签证书，derpMap 用 CertName 固定，客户端照常走 TLS
- **默认 34789**（TCP + UDP 同号），避开 443/80 被 nginx、面板占用的常见情况
- **systemd 托管**：非 root 用户 derp、仅 CAP_NET_BIND_SERVICE、只读文件系统
- 安装完直接打印可粘贴进 Tailscale ACL 的 derpMap
- 提供 linux/amd64、linux/arm64 预编译二进制

> 这是纯 IP 模式的最小实现；域名 + Let's Encrypt 模式暂未包含。
>
> 已在腾讯云 Debian 12 上用 34789 + 自签 CertName 实际部署验证，`tailscale netcheck` 命中该节点。

## 一条命令

在云服务器上（root）：

    curl -fsSL https://raw.githubusercontent.com/lioez/tailscale-derp/main/install.sh | sudo bash -s

默认会自动探测公网 IPv4，使用 34789/tcp + 34789/udp。

指定端口 / IP / region：

    curl -fsSL https://raw.githubusercontent.com/lioez/tailscale-derp/main/install.sh | sudo bash -s -- --port 34789 --ip 203.0.113.10 --region-code myderp --region-name "My DERP"

## 安装后必须做的一步：放行云安全组

安装脚本只能开本机 ufw / firewalld，**改不了云厂商安全组**。必须放行选定的端口：

- 腾讯云 CVM：控制台 → 云服务器 → 安全组 → 入站规则
- 腾讯云轻量：控制台 → 防火墙
- 入站：TCP 34789、UDP 34789（来源 0.0.0.0/0）

没放行时：服务器本机 <code>curl -k https://127.0.0.1:34789/derp/probe</code> 是 200，但外网会超时。这是最常见的“装好了却不能用”。

## 接进 Tailscale

安装结束会打印 derpMap，也可以在服务器上随时查看：

    sudo ./install.sh --print-map

打开 <https://console.tailscale.com/admin/acls> → **JSON editor**，把打印的 "derpMap" 合并进策略最外层（保留原有 grants / ssh 等内容），保存。

默认不写 OmitDefaultRegions，即保留官方 DERP 作为兜底；想只走自建，安装时加 --omit-defaults。

如果 tailnet 里已经有 region 900（比如当前这台腾讯云），新服务器请加 --region-id 901；一个 region 只能放一个节点。

然后在任意一台 tailnet 设备上：

    tailscale netcheck
    tailscale status

netcheck 应出现你的 region 和延迟；status 里的 relay 可能出现该 region。

## 端口选择

- 默认 34789（TCP 和 UDP 同号），不常见，避免和 80/443/8443 冲突
- --port 443 也可以，但需要 443 空闲，且部分云安全组默认不放行
- 端口必须在云安全组和本机防火墙同时放行

IP 模式支持任意端口；如果以后加域名 + Let's Encrypt，DERP 端口必须是 443。

## 常用命令

    # 升级（保留证书/密钥，CertName 不变）
    curl -fsSL .../install.sh | sudo bash -s

    # 查看当前 derpMap
    sudo ./install.sh --print-map

    # 只看计划，不改系统
    ./install.sh --dry-run --ip 203.0.113.10 --port 34789

    # 卸载（保留 /var/lib/derper 里的证书，重装后 CertName 不变）
    sudo ./install.sh --uninstall

    # 彻底删除
    sudo ./install.sh --uninstall --purge

## 参数

| 参数 | 默认 | 说明 |
|---|---|---|
| --ip <IPv4 或 auto> | auto | 公网 IPv4；自动探测依次尝试腾讯 metadata / ipify / ifconfig / icanhazip |
| --port <n> | 34789 | DERP + STUN 端口（TCP/UDP 同号） |
| --region-id <n> | 900 | 900–999 |
| --region-code <s> | myderp | 区域短码 |
| --region-name <s> | My DERP | 区域名 |
| --omit-defaults | 否 | 不使用官方 DERP，只走自建 |
| --verify-clients | 否 | 要求本机已有 tailscaled 且已加入 tailnet |
| --no-firewall | 否 | 不改 ufw/firewalld |
| --binary <path> | — | 用本地二进制（测试/离线） |
| --version <tag> | latest | 指定 release 版本 |
| --force | 否 | 已有安装时允许改配置 |
| --dry-run | 否 | 只打印计划 |
| --uninstall [--purge] | — | 卸载 |

## 它做了什么

- /usr/local/bin/derper（从 GitHub Release 下载并校验 SHA256）
- /etc/systemd/system/derper.service
- 系统用户 derp，数据目录 /var/lib/derper
- 证书目录 /var/lib/derper/certs，由 derper 首次启动时生成
- /etc/derp/config.env（0600）、/etc/derp/derp-map.json

unit 关键点：

    User=derp
    AmbientCapabilities=CAP_NET_BIND_SERVICE
    CapabilityBoundingSet=CAP_NET_BIND_SERVICE
    NoNewPrivileges=yes
    ProtectSystem=strict
    ReadWritePaths=/var/lib/derper

## 证书与 CertName

- derper 用 -certmode manual，首次启动为服务器 IP 生成一张 1 年自签证书
- derpMap 里的 CertName: "sha256-raw:<证书 DER 的 SHA256>" 让客户端只认这张证书
- Tailscale 客户端用 CertName 时只校验 hash 和 hostname，不校验有效期（已核对 v1.106.3 源码）
- **删除 /var/lib/derper/certs 会重新生成证书，CertName 变了，必须同步更新 ACL**
- 重装/升级默认保留证书，所以 CertName 稳定

## 常见问题

### 本机 200，外网超时

云安全组没放行。按上面的“放行云安全组”检查，TCP 和 UDP 都要。

### 腾讯云的公网 IP 和默认路由不一致

腾讯云 EIP 是 1:1 NAT，ip route 显示 10.x 私网地址是正常的；只要公网 IP 有独立入站映射即可。

### 普通 STUN 检测器测这个端口没回复

derper 只接受 Tailscale 格式的 STUN 请求（必须带 SOFTWARE=tailnode 和 FINGERPRINT）。普通 STUN 包会被忽略，这是正常的；用 tailscale netcheck 验证。

### 想只走自建，不走官方

加 --omit-defaults，或手动在 derpMap 里加 "OmitDefaultRegions": true。代价是自建挂了没有兜底。

### 443 被 nginx 占用

换 --port（默认 34789 就是为此），不要试图用反向代理——Tailscale 官方不支持 DERP 走反代/负载均衡，客户端来源 IP 和协议会出问题。

### 服务器访问 GitHub 很慢或失败

安装脚本默认从 GitHub Release 下载 derper。如果服务器连不上 GitHub：

- 先在本机下载 derper 和 install.sh，scp 上去后用 --binary 安装；
- 或用 --download-base 指向自建镜像，目录结构要和 Release 一致（<base>/latest/download/derper_linux_$ARCH 和 SHA256SUMS）。

### 服务器没有公网 IP / 在 NAT 后面

DERP 需要独立公网入站；1:1 NAT（如腾讯云 EIP）可以，端口级 NAT/共享 IP 不行。

## 限制

- 只支持 Linux + systemd
- 只支持纯 IP 模式；域名 + ACME 未包含
- 不支持反向代理、负载均衡
- 一个 region 一个节点；多节点请用多个 region

## 开发与发布

构建二进制（需要 Go >= 1.27.4）：

    export CGO_ENABLED=0 GOOS=linux GOARCH=amd64
    go install tailscale.com/cmd/derper@v1.106.3
    cp "$(go env GOPATH)/bin/linux_amd64/derper" derper_linux_amd64

发布：改 TAILSCALE_VERSION（可选）、打 tag（例如 v0.1.3）并 push，GitHub Actions 会构建 amd64/arm64、生成 SHA256SUMS 并创建 Release。

## License

本项目 MIT。二进制来自 [Tailscale](https://github.com/tailscale/tailscale)（BSD-3-Clause），见 [NOTICE.md](NOTICE.md)。
