<!-- generated-from: .agent/rules/coding.md -->

# 编码规范

- 部署：`cd deploy && COMPOSE_IGNORE_ORPHANS=true docker compose up -d --no-build`
- 曲库统一 MP3 + ID3v2.4 UTF-8 + APIC。禁止 `TCMP=1`。
- 音频主路径 DoubleDouble，兜底 Soulseek。禁止网易云下载音频。
- Git 用 `git -C`，避免 `cd navidrome` 触发 nvm。

