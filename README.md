# 纺织智能体 · 前端应用（Textile AI Agent UI）

面向纺织外贸行业的一站式 AI 智能体前端，覆盖**询价报价 → 竞品行情调研 → 合同合规审查 → 面料疵点质检 → 日常专业问答**的接单全流程。基于 **Vue 3 + Vite** 构建，配合 **LangChain4j + 阿里云百炼（DashScope）** 后端，并内置管理后台（数据概览 / 知识库 / 关键词映射 / 链路追踪）。

![Vue](https://img.shields.io/badge/Vue-3.3-4FC08D?logo=vue.js)
![Vite](https://img.shields.io/badge/Vite-4.4-646CFF?logo=vite)
![SSE](https://img.shields.io/badge/Stream-SSE-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

> **EN** — A Vue 3 + Vite frontend for a textile-trade AI agent. Five business modules
> (Q&A, quotation, market research, contract compliance, fabric defect detection) with
> SSE streaming, multimodal input, speech recognition, and an admin dashboard with live
> model-usage analytics. Backend: Spring Boot + LangChain4j + DashScope.
>
> **中文** — 本项目为纺织外贸 AI 智能体的前端，详见下方功能特性与快速开始。


## 🖼️ 预览

**综合问答**（SSE 流式输出 · 多模态附件 · 语音输入）

![综合问答页面](imgs/qa.png)


**管理后台**（数据概览 · 模型调用用量与耗时 · 最近调用明细）

![数据概览](imgs/dashboard.png)

## ✨ 功能特性

### 业务前台
- 💬 **综合问答**：纺织专业问答，支持 SSE 流式打字机输出、Markdown 渲染，可上传**文档（PDF/txt/md）与图片**进行多模态理解，并支持**语音输入**（服务端 ASR）。
- 💰 **智能报价**：基于 ERP 布号成本计算报价，大模型生成中/英双语报价邮件并可导出。
- 📊 **竞品调研**：输入面料关键词，联网检索各平台竞品行情并聚合比价报告。
- 🛡️ **合规校验**：上传合同条款文档（txt/md/pdf）或粘贴文本，输出逐条审查报告与风险提示。
- 🔍 **面料识别**：上传面料图片，视觉模型按四分制检测布面疵点并给出等级评定。

### 管理后台（仅管理员）
- 📈 **数据概览**：提问量、注册用户、知识库文档、会话总数，以及各模块调用量、百炼模型用量（次数 / tokens / 耗时）与最近调用明细，全部来自实时接口。
- 📚 **知识库管理**：维护纺织领域知识文档，供 RAG 检索。
- 🔑 **关键词映射**：维护「口语词 → 标准术语」映射，问答链路自动做**查询改写**以提升检索精度。
- 🧭 **链路追踪**：查看每次 API / 模型调用的会话、用户、耗时与状态。

### 平台能力
- 🔐 登录鉴权 + 基于角色的模块权限守卫
- 📱 响应式设计，适配桌面与移动端
- 🧮 **按用户 token 日预算限额**（后端 `QuotaService`），有效约束文档多模态问答等高消耗场景

## 🧭 业务模块与实现

五大业务模块全部遵循同一套后端分层：**Controller（协议/校验）→ Service（编排/降级/归一化）→ Agent（prompt + 模型 I/O）**，并且每个模块都有**确定性兜底**（本地模板 / 规则引擎 / 演示数据），模型不可用时页面依然有可用结果。

| 模块 | 后端入口 | 实现要点 |
|------|----------|----------|
| 💬 综合问答 | `/ai/chat`、`/ai/asr` | langchain4j AiServices 声明式链路（记忆+护栏+RAG），SSE 流式；文档/图片轮走 DashScope 官方 SDK 多模态流式；提问前先做关键词术语改写 |
| 💰 智能报价 | `/erp/fabric/list`、`/quote/email` | **数字归代码、文字归模型**：报价由前端基于 ERP 布号成本五项（料/工/染/检/包）确定性计算（利润率+阶梯折扣），模型只把既定数字组织成中/英双语报价邮件，失败降级本地 Java 模板 |
| 📊 竞品调研 | `/research/fabric` | **三级降级**：百度 ai_search MCP 联网 Agent 多轮检索 → 模型离线行业知识 → 内置演示数据；结果经归一化护栏（价格/评分强制数值化） |
| 🛡️ 合规校验 | `/compliance/check` | **规则引擎基线 + Reflection 双轮审查**：Java 关键词/正则先扫 10 类必备条款与 4 类高风险表述，大模型 generator 出初稿、reflection 对照原文纠偏；统计结论一律在 Java 端重算保证自洽 |
| 🔍 面料识别 | `/fabric/defect/detect` | **两段式视觉审查**：先「门禁」判定是否面料实物特写（非面料直接拒绝省一次调用），再按纺织四分制检测断纬/油污/色差/破洞/竹节纱等疵点，输出缺陷定位 + A/B/C 等级 + 综合评级 |

管理后台的数据也来自同一套旁路采集：API 调用由拦截器、模型调用由各 Agent 调用点
统一落 `ai_business_log`，聚合后支撑数据概览与链路追踪。

## 🧱 技术栈

| 层 | 技术 | 说明 |
|------|------|------|
| 前端框架 | Vue 3.3 | Options API 组件 |
| 路由 | vue-router 4.6 | History 模式 + 全局守卫 |
| 构建 | Vite 4.4 | 开发代理 `/api` → 后端 |
| HTTP | Axios 1.5 | REST 请求 |
| 渲染 | Marked 16.0 | Markdown / 代码高亮 |
| 流式 | SSE（fetch / EventSource） | 打字机增量输出 |
| 后端 | Spring Boot + LangChain4j + MyBatis-Plus | Agent 编排与持久化 |
| 模型 | 阿里云百炼 DashScope | 文本 / 多模态 / ASR |
| 存储 | MinIO | 知识库与附件对象存储 |

## 🚀 快速开始

### 环境要求
- Node.js >= 16
- 已启动的纺织智能体后端（默认 `http://localhost:8881`）

### 安装与开发
```bash
npm install
npm run dev       # 默认 http://localhost:3000，/api 经 Vite 代理转发至后端
```

### 生产构建
```bash
npm run build     # 产物输出到 dist/
npm run preview   # 本地预览构建产物
```

## 📁 项目结构

```
textile-multi-modal-agent-ui/
├── index.html                # 入口 HTML
├── vite.config.js            # Vite 配置（含 /api 开发代理）
├── Dockerfile                # 多阶段构建（Node 构建 + Nginx 托管）
├── nginx.conf                # 生产环境反向代理配置
├── docs/                     # README 配图（问答页、数据概览）
├── mock/mock-server.mjs      # 无后端时的本地 mock 服务（npm run mock）
├── src/
│   ├── main.js               # 应用入口
│   ├── App.vue               # 根组件
│   ├── router/index.js       # 路由表 + 登录/权限守卫
│   ├── store/index.js        # 全局状态（用户、会话、流式）
│   ├── api/                  # chatApi / bizApi / adminApi / authApi 接口封装
│   ├── views/                # 业务页面 + admin/（后台页面）
│   ├── components/           # 通用组件（布局、输入框、消息、图标）
│   ├── config.js             # 应用级配置
│   └── utils/                # 工具函数与后台页面配置
├── LICENSE                   # MIT
└── README.md
```

## 🔌 后端接口约定

前端统一以 `/api` 为前缀访问后端；开发环境由 Vite 代理转发，生产环境由 Nginx 同域代理，避免跨域。

核心接口：

| 场景 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 文本问答 | GET | `/api/ai/chat` | SSE 流式，参数 `memoryId`、`message`、`token` |
| 多模态问答 | POST | `/api/ai/chat` | `multipart`：`images` / `files` / `message` |
| 语音识别 | POST | `/api/ai/asr` | 上传 16k 单声道 WAV，返回 `{text}` |
| ERP 布号数据 | GET | `/api/erp/fabric/list` | 面料成本五项拆分，智能报价取数入口 |
| 报价邮件 | POST | `/api/quote/email` | 入参前端计算好的报价，生成 zh/en/both 邮件 Markdown |
| 竞品调研 | GET | `/api/research/fabric` | 参数 `keyword`，返回比价报告 |
| 合规校验 | POST | `/api/compliance/check` | `multipart`：`file` 或 `text` 二选一，返回审查报告 |
| 面料识别 | POST | `/api/fabric/defect/detect` | 上传图片，两段式门禁 + 疵点检测报告 |
| 数据概览 | GET | `/api/agent/stats` | 后台统计聚合（需登录） |

问答流式帧为单行 JSON：`{"d":"增量文本"}`，前端解码后按 Markdown 渲染；超预算时后端直接下发一帧提示文本。

## ⚙️ 用量限制（Token 预算）

线上部署时，文档多模态问答消耗较大。后端 `QuotaService` 按用户统计**当日累计 token（输入+输出）**，超出预算即拒绝新的问答请求。配置项（带默认值，可不改配置文件）：

```yaml
textile:
  quota:
    daily-token-budget: 200000   # 每用户每日 token 预算，<=0 表示不限额
```

> 说明：限额依赖 `ai_business_log.user_id`，需执行迁移脚本新增该列（见部署章节）。匿名请求无法可靠归属，建议在网关/登录层约束。

## 🐳 部署

### Docker（前端静态托管 + Nginx 代理）
```bash
docker build -t textile-agent-ui .
docker run -d -p 80:80 textile-agent-ui
```
`nginx.conf` 中将 `/api` 反向代理到后端服务地址，部署前请按实际后端 host:port 调整。

### 数据库迁移
后端统计与限额依赖新增列：
```sql
ALTER TABLE ai_business_log
  ADD COLUMN user_id BIGINT NULL COMMENT '归属用户ID，供按用户聚合用量与限额',
  ADD INDEX idx_bl_user_type_time (user_id, log_type, create_time);
```

## 🧩 与后端集成

1. 启动纺织智能体后端（默认端口 `8881`），确保支持 SSE 流式与 `/api` 前缀。
2. 开发模式下 `vite.config.js` 已代理 `/api` → `http://localhost:8881`；如需改端口，修改 `server.proxy['/api'].target`。
3. 生产构建后由 Nginx 同域代理 `/api`。
4. 浏览器访问前端页面即可登录使用。

## 🌐 浏览器支持

Chrome / Edge / Firefox / Safari 最新版（需支持 `EventSource` 或 `fetch` 流式读取）。

## 📄 许可证

[MIT](LICENSE)
