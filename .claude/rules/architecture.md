<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- 本 fork 的 VPS 部署在 `deploy/`。Navidrome 听 `127.0.0.1:4533`，`ND_BASEURL=/music`，Nginx **不剥** `/music`。
- 镜像钉 `deluan/navidrome:0.64.2`。升官方新 tag 前先复制 `/home/ubuntu/navidrome`。
- 生产路径 `/home/ubuntu/Code/VPS/navidrome`。数据 `/home/ubuntu/navidrome`。媒体 `/home/ubuntu/music`。
- 不改上游应用核心。细节见 [`deploy/AGENTS.md`](../../deploy/AGENTS.md)。

