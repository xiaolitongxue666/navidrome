# Project Memory (Compact)

1) **部署** — `cd deploy && COMPOSE_IGNORE_ORPHANS=true docker compose up -d --no-build`。镜像钉 `0.64.2`。
2) **路径** — 生产 `/home/ubuntu/Code/VPS/navidrome`。数据 `~/navidrome`。媒体 `~/music`。`ND_BASEURL=/music`，不剥前缀。
3) **音频** — 禁止网易云下音频。主路径 DoubleDouble，兜底 Soulseek。统一 MP3 + ID3 + APIC。
4) **探针** — `curl --noproxy '*'`。
5) **上游** — 不改 Navidrome 应用核心。部署约定在 `deploy/` 与本 `.agent/`。
