# SuperBizAgent 项目文件结构详解

## 项目概述

Spring Boot 3.2.0 + Java 17 企业级 AI Agent 系统，用于智能问答和 AIOps（智能运维）。

---

## 根目录

```
SuperBizAgent-release-2026-01-02/
├── pom.xml
├── Makefile
├── vector-database.yml
├── README.md
├── LICENSE
├── .gitignore
├── aiops-docs/
├── src/
├── uploads/
├── volumes/
└── target/
```

| 文件 | 作用 |
|---|---|
| `pom.xml` | Maven 构建文件，定义所有依赖（Spring Boot、Spring AI Alibaba Agent Framework、Milvus SDK、DashScope SDK 等）、插件和 Java 17 编译配置 |
| `Makefile` | 运维自动化脚本，包含 `make init`（启动 Milvus Docker）、`make start/stop`（启停应用）、`make upload`（上传文档）等 |
| `vector-database.yml` | Docker Compose 编排文件，一键启动 Milvus 集群（etcd + MinIO + Milvus Standalone + Attu Web UI 共 4 个容器） |
| `README.md` | 项目说明文档 |
| `LICENSE` | MIT 开源协议 |
| `.gitignore` | Git 忽略规则（排除 target/、uploads/、volumes/、*.log、.idea/ 等） |

---

## `aiops-docs/` —— AIOps 知识库文档

上传到 Milvus 后供 RAG 检索使用，5 个 Markdown 文件各覆盖一个运维场景：

| 文件 | 内容 |
|---|---|
| `cpu_high_usage.md` | CPU 使用率过高的排查流程、根因分析、处理方案 |
| `memory_high_usage.md` | 内存使用率过高的排查流程 |
| `disk_high_usage.md` | 磁盘使用率过高的排查流程 |
| `service_unavailable.md` | 服务不可用的排查流程 |
| `slow_response.md` | 响应时间过长的排查流程 |

---

## `src/main/java/org/example/` —— Java 源码

### `Main.java`

Spring Boot 入口类，`@SpringBootApplication`，调用 `SpringApplication.run()` 启动应用。

---

### `agent/tool/` —— Agent 工具集

Agent 可调用的"手"，每个类标注 `@Component` 和 `@Tool`，LLM 根据 description 决定何时调用。

| 文件 | 工具名 | 功能 |
|---|---|---|
| `DateTimeTools.java` | `getCurrentDateTime` | 获取当前日期时间，最简单的工具 |
| `InternalDocsTools.java` | `queryInternalDocs` | RAG 检索内部文档，调 `VectorSearchService` 在 Milvus 中做向量相似度搜索 |
| `QueryMetricsTools.java` | `queryPrometheusAlerts` | 查询 Prometheus 活动告警，支持真实模式和 Mock 模式（3 个假告警） |
| `QueryLogsTools.java` | `queryLogs`、`getAvailableLogTopics` | 查询腾讯云 CLS 日志，支持 Mock 模式（4 个日志主题共数十条假日志），真实 CLS API 待实现 |

---

### `client/` —— 外部客户端

| 文件 | 作用 |
|---|---|
| `MilvusClientFactory.java` | 创建 `MilvusServiceClient`，启动时自动检查并创建 `biz` 集合（Schema：id 主键 + vector 向量 1024 维 + content 文本 + metadata JSON），索引类型 IVF_FLAT，L2 距离 |

---

### `config/` —— Spring 配置类

| 文件 | 作用 |
|---|---|
| `DashScopeConfig.java` | 配置 `RestClient.Builder`，使用 OkHttp3 客户端，超时 180 秒，用于 DashScope API 调用 |
| `MilvusConfig.java` | 创建 `MilvusServiceClient` Bean（调 `MilvusClientFactory`），注册 `@PreDestroy` 优雅关闭 |
| `MilvusProperties.java` | `@ConfigurationProperties(prefix="milvus")`，映射 application.yml 中 host/port/username/password/database/timeout |
| `DocumentChunkConfig.java` | `@ConfigurationProperties(prefix="document.chunk")`，文档分片参数：maxSize=800，overlap=100 |
| `FileUploadConfig.java` | `@ConfigurationProperties(prefix="file.upload")`，文件上传路径和允许的扩展名 |
| `WebConfig.java` | 配置 UTF-8 消息转换器和 ObjectMapper |
| `WebMvcConfig.java` | 配置 CORS（允许所有来源）+ 静态资源映射到 `classpath:/static/` |

---

### `constant/` —— 常量

| 文件 | 作用 |
|---|---|
| `MilvusConstants.java` | Milvus 相关常量：数据库名 `default`、集合名 `biz`、向量维度 1024、分片数 2、字段长度等 |

---

### `controller/` —— REST API 层

| 文件 | 端点 | 方法 | 说明 |
|---|---|---|---|
| `ChatController.java` | `/api/chat` | POST | 非流式对话，ReactAgent 单次返回 |
| | `/api/chat_stream` | POST | **SSE 流式对话**，ReactAgent 逐 token 推送 |
| | `/api/chat/clear` | POST | 清空会话历史 |
| | `/api/chat/session/{id}` | GET | 查询会话信息 |
| | `/api/ai_ops` | POST | **AIOps 多 Agent 分析**（Supervisor + Planner + Executor），SSE 输出报告 |
| `FileUploadController.java` | `/api/upload` | POST | 文件上传（.txt/.md），上传后自动向量化入库 |
| `MilvusCheckController.java` | `/milvus/health` | GET | Milvus 健康检查，返回现有集合列表 |

**ChatController 内部类：**

| 内部类 | 作用 |
|---|---|
| `ChatRequest` | 请求体：`Id`（会话 ID）+ `Question`（用户问题） |
| `ClearRequest` | 请求体：`Id`（会话 ID） |
| `ChatResponse` | 响应体：`success` + `answer` + `errorMessage` |
| `SseMessage` | SSE 事件：`type`（content/error/done）+ `data` |
| `ApiResponse<T>` | 统一响应包裹：`code` + `message` + `data` |
| `SessionInfo` | 会话管理器，`ConcurrentHashMap` + `ReentrantLock` 保证线程安全，滑动窗口最多 6 对消息 |
| `SessionInfoResponse` | 会话查询响应：`sessionId` + `messagePairCount` + `createTime` |

---

### `dto/` —— 数据传输对象

| 文件 | 作用 |
|---|---|
| `AIOpsRequest.java` | AIOps 请求 DTO，包含 `userRequest` 字段 |
| `DocumentChunk.java` | 文档分片 DTO：content、startIndex、endIndex、chunkIndex、title |
| `FileUploadRes.java` | 文件上传响应 DTO：fileName、filePath、fileSize |

---

### `service/` —— 业务逻辑层

| 文件 | 核心职责 |
|---|---|
| **`ChatService.java`** | 对话服务核心。创建 DashScope API/ChatModel（temperature=0.7, maxToken=2000, topP=0.9）、构建 System Prompt（含历史消息拼接）、动态组装工具数组、创建 ReactAgent、执行对话 |
| **`AiOpsService.java`** | AIOps 多 Agent 编排。构建 Planner Agent + Executor Agent → SupervisorAgent 调度 → Plan-Execute-Replan 循环 → 从共享状态提取最终 Markdown 报告 |
| **`RagService.java`** | RAG 服务。VectorSearchService 检索 → 文档片段嵌入 Prompt → 调 DashScope Generation API（模型 qwen3-max）生成答案，支持流式 |
| **`VectorEmbeddingService.java`** | 向量嵌入服务。调 DashScope TextEmbedding API（模型 text-embedding-v4），提供单文本/批量嵌入、余弦相似度计算 |
| **`VectorSearchService.java`** | 向量搜索服务。查询文本 → 嵌入 → Milvus L2 距离检索 top-K 文档 |
| **`VectorIndexService.java`** | 向量索引服务。文件读取 → DocumentChunkService 分片 → 嵌入 → 写入 Milvus，含去重逻辑 |
| **`DocumentChunkService.java`** | 文档分片服务。Markdown 标题切分 → 段落切分，chunk 800 字符 + overlap 100 字符 |

---

### `tool/` —— 独立工具

| 文件 | 作用 |
|---|---|
| `DropCollection.java` | 独立 `main` 方法工具类，连接 Milvus 并删除 `biz` 集合，用于手动重建索引 |

---

## `src/main/resources/` —— 资源文件

| 文件 | 作用 |
|---|---|
| `application.yml` | Spring Boot 全局配置：端口 9900、Milvus 连接、DashScope API Key、MCP 客户端、Embedding/RAG 参数、Prometheus 地址、Mock 开关 |

---

### `static/` —— 前端 SPA

| 文件 | 大小 | 作用 |
|---|---|---|
| `index.html` | — | 单页应用入口，左侧会话栏、消息输入区、模式选择器、Markdown 渲染、代码高亮 |
| `app.js` | 62KB | 前端全部逻辑：SSE 流式接收、REST API 调用、会话管理、文件上传、消息渲染 |
| `styles.css` | 21KB | 聊天 UI 完整样式 |

---

## 其他运行时目录

| 目录 | 作用 |
|---|---|
| `uploads/` | 用户上传的文件存储（.gitignore 已排除） |
| `volumes/` | Docker Compose 数据持久化卷（etcd/milvus/minio）（.gitignore 已排除） |
| `target/` | Maven 构建输出（.gitignore 已排除） |
| `.idea/` | IntelliJ IDEA 项目配置（.gitignore 已排除） |
