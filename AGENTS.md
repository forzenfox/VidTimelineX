# VidTimelineX 项目 Agent 协作规范

本文件适用于仓库根目录及所有子目录。开始任何任务前，先阅读本文件和与任务相关的项目文档；若发现规范冲突、缺失或过时，先说明冲突并请求确认，不擅自偏离。

## 1. 项目定位

- 本项目正在从“多主题 B 站视频时间线聚合站”重构为“主播专题粉丝站”。
- 正式方案见 `docs/主播专题粉丝站重构方案.md`，实施分支为 `refactor/streamer-fansite`。
- 首批主播：`lvjiang`、`tiantong`、`yuxiaoc`。
- 平台范围：斗鱼、抖音；现有 B 站视频源保留。
- 首期只做展示型网站，不实现用户互动写入。

## 2. 硬性约束

### 2.1 TDD 与质量门禁

- 默认使用中文交流；代码、命令、配置项和专有名词保留原文。
- 严格遵循 TDD：先编写或修改测试并确认其因预期原因失败，再写最小实现使测试通过，最后重构。不得先写实现后补测试。
- 若客观无法测试（例如纯文档、纯配置说明），在结果中说明原因；不得用“时间不够”跳过测试。
- 任何代码或配置修改完成后，在结束前执行项目定义的静态检查、格式化和相关测试；失败时修复至通过，或明确说明无法修复的原因。
- 格式化不得引入无关变更；保持最小必要改动，不顺手修复无关问题。

### 2.2 依赖隔离与锁定

- Python 项目必须使用项目级虚拟环境 `.venv`，依赖变更必须同步锁文件；目标方案为 `pyproject.toml` + 锁文件（优先 `uv.lock`），CI 使用锁定安装。
- 前端继续使用 `frontend/package-lock.json`；Worker/管理前端必须有自己的项目级 `package.json` 与 lockfile。
- 不得污染全局 Python/Node 环境，不得提交 `.venv`、`node_modules`、本地状态库、日志或密钥。
- 仓库根目录遗留的 `package-lock.json` 无对应 `package.json`，不要把它当作项目依赖来源；清理前先确认没有 workflow 引用。

### 2.3 架构边界

- `douyu_danmu` 是独立基础服务：只负责斗鱼弹幕采集、解析和写入自己的 PostgreSQL。
- VidTimelineX 应用层只允许用独立只读账号读取 `douyu_danmu` 数据库；禁止写入、建表、改表或依赖应用层专用接口。
- 不要修改 `douyu_danmu` 仓库来实现上层展示逻辑；确需通用索引/字段优化时，作为独立变更评审并保持与上层解耦。
- 同步进程属于 VidTimelineX，运行在 `xiaoxin-server`，主动出站访问 Cloudflare；GitHub Actions 只做 CI 和部署，不做业务数据同步。
- Cloudflare 公开 Worker 只读；管理 Worker 才允许写入 D1，且所有管理和 ingest 接口必须服务端认证。

### 2.4 隐私与数据

- 不采集用户个人信息、浏览器指纹、Canvas/WebGL 指纹、字体列表、设备码，不引入第三方追踪脚本；现有百度统计在重构中移除。
- 从 `douyu_danmu` 只读取展示所需弹幕字段，禁止读取或推送 `users` 表，禁止同步 `uid`、昵称、头像、粉丝牌等用户信息。
- 后续互动只使用服务端签发的随机匿名 `visitor_id`，保存在安全的 Cookie 中；具体方案另行确认，首期不得预埋公开写接口。
- 密钥只放 Cloudflare Worker Secrets / 环境变量，不写入 `VITE_*`、仓库文件、日志或文档。

### 2.5 首期范围

- 首期管理站仅支持：token 登录、同步状态查看、GIF 元数据管理、主播/主题配置查看。
- 首期 GIF 文件随仓库静态发布，不做在线上传、不启用 R2。
- 首期不提供视频人工修正。
- 首期不实现弹幕烂梗的筛选/AI/审核逻辑；只允许在文档和模型中预留，不要自行发明规则或建表。
- 主题只允许“配置 + 已注册组件变体”，禁止把任意 CSS/JS/HTML 注入主题配置。

## 3. 开发与验证命令

当前仓库现状（执行前先确认依赖是否已安装）：

### 前端

```powershell
cd frontend
npm ci
npm run lint
npx prettier --check <changed-files>
npm run test:ci
npm run build
```

- 局部测试可运行 `npm test -- <path>`，但最终应运行与改动相关的完整测试范围。

### 后端（现有 Python 代码）

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest tests/ -v
```

- 若尚未建立虚拟环境，先按项目依赖隔离要求创建并安装依赖，不要使用全局 `pip install` 替代。
- 重构中引入 `pyproject.toml`/锁文件后，使用锁定的依赖安装方式。

### Cloudflare Worker / 管理前端（实施后）

- 使用对应子项目的 lockfile 安装依赖。
- 运行类型检查、ESLint（如配置）、Vitest 和 Wrangler dry-run 构建；具体脚本以项目新增的 `package.json` 为准。

### 文档任务

- 纯文档修改无需强行编写运行时测试，但应检查 Markdown 格式、路径链接和 `git diff --check`，并说明未运行测试的原因。

完成后在最终回复中报告：修改内容、实际执行的测试/检查命令及结果；有未执行项时说明原因。

## 4. 目录与代码约定

- `backend/`：Python 视频/弹幕同步与数据生成代码；重构后增加应用层同步进程。
- `frontend/`：公开站 React + TypeScript + Vite 应用。
- `docs/`：项目文档；正式重构方案为 `docs/主播专题粉丝站重构方案.md`。
- `cloudflare/`（规划中）：Worker、D1 migrations、管理前端和 Worker 测试。
- 主题/页面优先复用通用模块，不得为单个主播复制整套 feature；主播差异通过配置和已注册主题实现。
- 不新增未确认的抽象层、框架或依赖；先查找现有代码与约定。

## 5. 数据与安全约定

- 同步批次必须幂等、可重试、可观测；游标只在成功提交后推进。
- 同步事件/状态错误信息不得包含密钥、DSN、密码或用户资料。
- 管理入口隐藏（独立子域名、`noindex`、`robots.txt`）只用于降噪，不能替代服务端认证。
- 管理 token 与同步 HMAC 密钥分离；管理接口写操作校验 Origin/CSRF，并记录审计日志。
- 公开 API 不返回草稿、内部同步字段、用户信息或密钥字段。

## 6. 文档与变更纪律

- 修改架构、数据模型、API 或流程时同步更新 `docs/主播专题粉丝站重构方案.md` 及相关运行手册。
- `docs/README.md` 当前包含指向不存在目录的过时导航；不要基于其中的失效链接判断项目规范，重构方案和本文件优先。
- 不提交 `git commit` 或创建新分支，除非用户明确要求；当前共享分支变更需先检查 `git status`。
- 不修改 `douyu_danmu` 仓库，除非用户明确把该仓库纳入任务范围。

