# Bifrost AI 网关 (简体中文默认 & 人民币适配 Docker 版)

本项目基于开源 AI 网关 [Maxim AI Bifrost](https://github.com/maximhq/bifrost)（已同步至上游 **`v2.9.0`**），默认启用**简体中文界面**并完成**全局人民币（`CNY / ¥`）计费展示适配**，同时提供多阶段 Docker 镜像构建与 GitHub Actions 自动发布流水线。

---

## 🌟 定制特性说明

### 1. 默认简体中文 & 全界面本地化
- 首次打开管理控制台默认即启用 **`zh-CN`（简体中文）**，不依赖浏览器语言设置；用户在设置页手动切换其他语言后会持久化保存到 `localStorage`，缺省词条自动回退至英文。
- 完整继承上游 `v2.9.0` 全套多语言能力与最新中文翻译（涵盖仪表盘、LLM/MCP/Agent/Relay 日志、模型路由器 Model Routers、Safeguard 审查、虚拟密钥、治理与系统配置等）。

### 2. 全局人民币（CNY / ¥）适配
- 全局货币格式化工具（`numbers.ts`、`chartUtils.ts`、`rankingsShared.tsx`、`governance.ts`、`budgetOutline.ts` 等）、仪表盘总额与悬停提示（`NumberFlow`）、日志/会话/中继费用明细、模型价格与预算配置界面均统一采用 **`CNY / ¥`**（`currencyDisplay: "narrowSymbol"`）。
- 优化 `zh-CN` 语言包中的预算、定价与费用单位说明，统一标注为人民币（`CNY / ¥`）。

### 3. 开箱即用的 Docker 与 GitHub Actions CI
- 多阶段构建：Node 25 构建并校验 UI（`vite build` + `tsc --noEmit` + `i18n:check --locales`）→ Go `1.27.4` 静态 CGO 编译 → Alpine `3.23.7` 轻量运行时镜像。
- 支持通过 `NPM_REGISTRY` / `GOPROXY` 构建参数加速，默认时区设为 `Asia/Shanghai`。
- `docker-publish.yml` 每次推送自动触发 Docker 镜像构建推送至 GHCR，并并行执行全量 UI 类型检查、语言包校验与 Vitest 单元测试。

---

## 🚀 快速启动

### 方式一：使用 Docker Compose（推荐）

```bash
docker compose up -d --build
```

查看运行日志与停止容器：
```bash
docker compose logs -f
docker compose down
```

### 方式二：拉取或构建 Docker 镜像

```bash
docker build \
  --build-arg NPM_REGISTRY=https://registry.npmmirror.com \
  --build-arg GOPROXY=https://goproxy.cn,direct \
  -t bifrost-zh:latest .

mkdir -p ./data
docker run -d \
  --name bifrost \
  --restart unless-stopped \
  -p 8080:8080 \
  -e APP_PORT=8080 \
  -e APP_HOST=0.0.0.0 \
  -e LOG_LEVEL=info \
  -e LOG_STYLE=console \
  -e BIFROST_SETUP_TOKEN=bifrost-admin-token \
  -e TZ=Asia/Shanghai \
  -v $(pwd)/data:/app/data \
  bifrost-zh:latest
```

---

## ⚙️ 核心环境变量说明

| 环境变量 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `APP_PORT` | `8080` | Bifrost 网关服务监听端口 |
| `APP_HOST` | `0.0.0.0` | 监听的主机网络接口 |
| `BIFROST_SETUP_TOKEN` | `bifrost-admin-token` | 首次初始化控制台的访问令牌 |
| `APP_DIR` | `/app/data` | 数据持久化存储目录（包含 SQLite 库与日志） |
| `LOG_LEVEL` | `info` | 日志级别：`debug` / `info` / `warn` / `error` |
| `LOG_STYLE` | `console` | 日志输出风格：`console`（彩色可读） / `json`（生产结构化） |
| `TZ` | `Asia/Shanghai` | 容器默认系统时区 |
