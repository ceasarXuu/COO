# Steam Deck 上的 mihomo（Clash 订阅 + TUN）

SteamOS 是不可变系统且 Flathub 没有 Clash 系客户端，因此直接在用户目录跑 mihomo 内核，
用 systemd 系统服务启动 TUN，Web 面板通过浏览器管理。

## 现状

- 设备：Steam Deck（SteamOS，x86_64），用户 `deck`，LAN IP `192.168.31.120`
- 访问方式：Desktop Mode 开启 SSH（`sudo systemctl enable --now sshd`），从 Mac `ssh deck@192.168.31.120`
- 内核二进制：`~/.local/bin/mihomo`
- 配置目录：`~/.config/mihomo/`
  - `subscription.yaml`：机场原始订阅（Clash 格式）
  - `build-config.sh`：subscription.yaml -> config.yaml（加 Steam 规则、TUN、面板等）
  - `config.yaml`：最终配置
  - `ui/`：metacubexd 面板静态文件
- 服务：`/etc/systemd/system/mihomo.service`（root 运行，已 enable，开机自启）
- 订阅更新：`~/.local/bin/mihomo-sub-update`（重新拉订阅、重建配置、重启服务）
- 管理面板：`http://192.168.31.120:9090/ui/`，secret 见 config.yaml 的 `secret`

## 关键配置点

- **Steam 下载保持直连**：`rules:` 之后最前面插入
  `DOMAIN-SUFFIX,steamcontent.com,DIRECT`、`steamcdn-a.akamaihd.net`、`steamstatic.com`，
  避免商店下载消耗机场流量。
- **fake-ip 过滤**：以上域名必须加入 `dns.fake-ip-filter`，否则 DIRECT 拨号会拨到假 IP
  198.18.x.x 而超时（现象：`dial tcp 198.18.0.11:443: i/o timeout`）。
- **TUN**：`tun.enable=true`、`stack=system`、`auto-route`、`auto-detect-interface`、
  `dns-hijack: any:53`，游戏流量一并接管。
- **节点选择**：主策略组「翻墙机场 GFWAirPort」固定到低延迟节点（Tokyo2 最快，约 134ms；
  Singapore 节点不可用）。可用面板或 API 重新选择。

## 常用操作

```bash
# 状态 / 日志
systemctl status mihomo
journalctl -u mihomo -f

# 验证配置后重启
~/.local/bin/mihomo -t -d ~/.config/mihomo
sudo systemctl restart mihomo

# 更新订阅（会提示 sudo 密码）
~/.local/bin/mihomo-sub-update
```

## 踩坑记录

- 首次启动时日志大量 `dial tcp 1.1.1.1:443: i/o timeout`：订阅的 nameserver 是
  走代理的 DoH，节点未就绪时短暂循环报错，选好节点后即恢复。
- `steamcontent.com` 裸域名没有 A 记录，验证要用真实 CDN 子域名，例如
  `cache12-tyo3.steamcontent.com`（可通过
  `api.steampowered.com/IContentServerDirectoryService/GetServersForSteamPipe` 获取）。
  日志中出现 `match DomainSuffix(steamcontent.com) using DIRECT` 即说明分流正确。
- 部署 TUN 时先用 `systemd-run --on-active=10min --unit=mihomo-safety systemctl stop mihomo`
  做自动回滚，验证 SSH/网络正常后再取消定时器。
- 无 tty 的 ssh 会话里 `sudo` 不会缓存凭据，root 操作要放在一次 `sudo bash -s` / `ssh -tt` 里完成。
- **Steam 商店 -105 / invalid SSL Certificate**：Deck 上残留的 Steam Community 302 加速工具
  （`steamcommunity302.service`，监听 127.0.0.1:443 做 TLS 中间人，CA 为
  `steamcommunityCA.crt`）配合 `/etc/hosts` 里几百条 `#S302` 条目把 Steam 域名指向 127.0.0.1。
  处理：备份 `/etc/hosts` 后注释 `#S302` 条目、`systemctl disable --now steamcommunity302.service`，
  刷新 DNS（`resolvectl flush-caches`）并重启 steamwebhelper。
- `pkill -f steamwebhelper` 在远程命令里会连自己所在的 shell 一起杀掉（命令行含同样字符串），
  要么用 `pkill -x`，要么接受会话中断后再单独确认状态。
