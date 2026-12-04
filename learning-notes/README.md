# 学习记录 · 归档说明

每日学习记录本地归档（learning-notes/，txt 纯文本）。

> ⚠️ **2026-12-04 起对外服务已停**：应用户要求，腾讯云防火墙的 TCP 8300、8443 两条规则已删除，
> 归档目录不再对外提供 HTTP/HTTPS 下载。学习记录仅在本地仓库维护。
> 服务器侧容器（learning-notes-archive）与证书/cron 仍在运行但不再对外暴露；若彻底不用可随时清理。

## 历史归档地址（已失效）

- 🔒 **推荐 · HTTPS 目录浏览**：https://124.221.253.132:8443/
- 🔒 **推荐 · HTTPS 单日记录**：https://124.221.253.132:8443/YYYY-MM-DD.txt（**txt 纯文本格式，2026-12-01 起**）
- 备用（HTTP）：http://124.221.253.132:8300/

> INDEX.md（重点日期索引）**仅本地保留，不再发布到服务器**，对外只暴露目录浏览和单日记录文件。

> 证书：Let's Encrypt 签发的 **IP 地址证书**（SAN = `IP Address:124.221.253.132`），
> `shortlived` 配置，有效期约 6 天，**浏览器原生信任、无安全警告**。
> 无需域名。TLS 1.3 + HTTP/2。

## 服务器侧部署（2026-12-01 建立）

- 实例：`lhins-8tcltqwc`（ap-shanghai，Docker CE，Ubuntu 24.04）
- 归档目录：`/opt/learning-notes/`（只读挂载进容器，文件为 `.txt` 纯文本）
- 证书目录：`/opt/learning-notes-certs/`（证书副本 + `sync-cert.sh` 同步脚本）
- nginx 配置：`/opt/learning-notes-nginx.conf`（80 + 443 双 server，autoindex）
- 容器：`learning-notes-archive`（nginx:alpine，`--restart unless-stopped`）
- 端口：8300（HTTP）+ **8443（HTTPS）** —— 均为独立端口，不与已有项目冲突
- 防火墙：TCP 8300、8443 **已于 2026-12-04 删除放行规则（对外关闭）**
- 已有项目（**全程未动**）：宿主机 nginx 占用 80/443（root `/var/www/agentforge`）、AgentForge 8099、mongodb 27017

## HTTPS 与自动续期

- 签发方式：`certbot certonly --webroot -w /var/www/agentforge --ip-address 124.221.253.132 --preferred-profile shortlived`
  - 用 `--ip-address` 而非 `-d`（certbot 5.3+ 支持裸 IP 证书）
  - webroot 验证只在现有站点目录临时写一个 challenge 文件，**不修改任何 nginx 配置**
- certbot 自带 `snap.certbot.renew.timer` 每天检查续期
- 独立 cron（每天 22:20）跑 `/opt/learning-notes-certs/sync-cert.sh`：把续期后的新证书拷到独立目录并 reload 归档容器
  - 只追加了这一条 crontab，保留了腾讯云原有的 stargate 任务
- 当前证书有效期：2026-12-01 ~ 2026-12-07（自动滚动续期）

## 每日同步流程（2026-12-04 起仅本地，不上传服务器）

1. 本地写 `learning-notes/YYYY-MM-DD.txt`（纯文本格式，无 markdown 语法）
2. 更新本地 `INDEX.md`：追加记录列表 + 视重要程度标记**重点日期**（不上传服务器）

## INDEX.md 重点日期标记规则（本地维护，不对外）

- 归档启动日 / HTTPS 上线日 / 里程碑日（如第 100 篇）
- 记录当天有"改变认知"级别感悟的日期
- 规则变化、断更恢复等值得回看的节点

## 备注

- lighthouse 远程 MCP（`lightai.cloud.tencent.com`）连接会间歇波动，工具掉线时用工具检索重试即可恢复
- 服务器 **2026-12-19 到期**（NOTIFY_AND_MANUAL_RENEW），到期前需续费
