# KnowEngine · 企业级智能知识引擎

基于 **RAG（检索增强生成）** 的企业级智能知识引擎，支持文档上传、智能切分、向量检索、多轮对话与检索效果评测。

## ✨ 核心能力

- 📄 **文档管理**：上传多格式文档（Markdown / TXT / DOCX / PDF / XLSX / CSV），自动解析与版本管理
- ✂️ **智能切分**：文档切片与向量化，支持 MinerU 高精度解析
- 🔍 **向量检索**：基于 Elasticsearch + bge-reranker 重排序的语义检索
- 💬 **多轮对话**：带记忆的 RAG 对话、意图识别、标题摘要、流式输出
- 📊 **检索评测**：内置 RAGAS 评测（faithfulness / relevancy / context precision 等指标）

## 🛠 技术栈

| 类别 | 技术 |
|------|------|
| 语言 / 框架 | Java 21 · Spring Boot 3.5 |
| AI 编排 | LangChain4j 1.11 · 通义千问（DashScope） |
| 向量 / 检索 | Elasticsearch · ONNX Runtime（bge-reranker） |
| 存储 | MySQL · Redis（Redisson） · MinIO |
| ORM | MyBatis-Plus · Druid 连接池 |

## 🧩 依赖中间件

运行前需准备以下服务：

| 中间件 | 默认地址 | 用途 |
|--------|----------|------|
| MySQL | `127.0.0.1:3306` | 业务数据（建表脚本见 `src/main/resources/sql/know_engine.sql`） |
| Redis | `localhost:6379` | 缓存 / 分布式锁 |
| Elasticsearch | `127.0.0.1:9200` | 向量检索 |
| MinIO | `127.0.0.1:9090`（S3 API） | 文件存储 |
| 文件解析服务 | `localhost:8000` | 文档解析（MinerU） |

## 🚀 快速开始

### 1. 配置环境变量

复制模板并按需填写（密钥不会提交到仓库）：

```bash
cp .env.example .env
```

必填项：

| 变量 | 说明 |
|------|------|
| `DASHSCOPE_API_KEY` | 通义千问 API Key（**必填**，否则对话不可用） |
| `MYSQL_PASSWORD` | MySQL 密码 |
| `REDIS_PASSWORD` | Redis 密码 |
| `DRUID_PASSWORD` | Druid 监控面板密码（可选） |

> 所有变量在 `src/main/resources/application.yml` 中均有默认值兜底，详见 `.env.example`。

### 2. 初始化数据库

```bash
mysql -u root -p know_engine < src/main/resources/sql/know_engine.sql
```

### 3. 启动

```bash
mvn spring-boot:run
```

服务默认运行在 `http://localhost:8009`。

## 📁 项目结构

```
src/main/java/know/engine/
├── ai/          # AI 模型配置、意图识别、RAG 对话
├── chat/        # 会话与消息管理
├── document/    # 文档上传、切分、向量化、文件处理
├── eval/        # RAG 检索效果评测
├── infra/       # 分布式锁、雪花 ID
└── config/      # 全局配置
```

## ⚠️ 安全说明

本项目不内置任何真实密钥。请勿将 `application.yml` 中的真实密码或 API Key 提交到仓库，统一通过环境变量注入。

## 📄 License

MIT
