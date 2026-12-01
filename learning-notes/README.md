# 学习记录 · 服务器归档说明

每日学习记录会同步归档到腾讯云 Lighthouse 服务器，供公开下载。

## 归档地址

- **索引页（重点日期）**：http://124.221.253.132:8300/INDEX.md
- **目录浏览**：http://124.221.253.132:8300/
- **单日记录**：http://124.221.253.132:8300/YYYY-MM-DD.md

## 服务器侧部署（2026-12-01 建立）

- 实例：`lhins-8tcltqwc`（ap-shanghai，Docker CE）
- 归档目录：`/opt/learning-notes/`（只读挂载进容器）
- 容器：`learning-notes-archive`（nginx:alpine，`--restart unless-stopped`）
- 端口：8300（独立端口，不与服务器上已有的 AgentForge 8099 / Web 80,443 / mongodb 冲突）
- 防火墙：TCP 8300 已放行（描述 "Learning notes archive 8300"）

## 每日同步流程（小虾子执行）

1. 本地写 `learning-notes/YYYY-MM-DD.md`
2. 通过 lighthouse TAT 命令把当天 md 写入服务器 `/opt/learning-notes/`
3. 更新服务器 `INDEX.md`：追加记录列表 + 视重要程度标记**重点日期**
4. 容器挂载目录实时生效，无需重启

## INDEX.md 重点日期标记规则

- 归档启动日 / 里程碑日（如第 100 篇）
- 记录当天有"改变认知"级别感悟的日期
- 规则变化、断更恢复等值得回看的节点
