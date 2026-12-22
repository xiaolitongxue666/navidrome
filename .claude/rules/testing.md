<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 单仓：`docker compose -f deploy/docker-compose.yml config` + `curl --noproxy '*' http://127.0.0.1:4533/ping`
- 关联仓：生产 `/music/`（要 vps_nginx）

