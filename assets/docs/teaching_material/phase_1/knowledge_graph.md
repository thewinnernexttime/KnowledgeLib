# 教材知识体系蓝图

## 一、知识点清单

### 1. Python 基础语法（难度：基础）
- **定义**：Python 语言的基本语法，包括变量、函数、类、模块导入等
- **在项目中的体现**：所有 Python 源文件
- **前置依赖**：无（读者已知）

### 2. Python 面向对象编程（难度：基础）
- **定义**：类、对象、继承、封装等面向对象编程概念
- **在项目中的体现**：`Agent` 类（`src/agents/agents.py`）、`AgentClient` 类（`src/client/client.py`）、各种 Pydantic 模型类
- **前置依赖**：Python 基础语法

### 3. Python 函数式编程基础（难度：基础）
- **定义**：函数作为一等公民、高阶函数、lambda 表达式
- **在项目中的体现**：`RunnableLambda` 的使用（如 `src/agents/research_assistant.py` 中的 `wrap_model`）
- **前置依赖**：Python 基础语法

### 4. Python 类型注解（难度：基础）
- **定义**：类型提示（Type Hints）、`TypedDict`、类型别名（TypeAlias）
- **在项目中的体现**：所有函数和类的类型注解，如 `AgentState`（`TypedDict`）、`ModelT`（类型别名）
- **前置依赖**：Python 基础语法

### 5. Python 异步编程基础（难度：中级）
- **定义**：`async/await` 关键字、协程、异步上下文管理器
- **在项目中的体现**：所有 Agent 节点函数（如 `acall_model`）、FastAPI 路由处理函数、`AgentClient.astream()` 方法
- **前置依赖**：Python 基础语法

### 6. Python 异步生成器（难度：中级）
- **定义**：`AsyncGenerator`、`yield` 在异步函数中的使用
- **在项目中的体现**：`message_generator` 函数（`src/service/service.py`）、`AgentClient.astream()` 方法
- **前置依赖**：Python 异步编程基础

### 7. HTTP 协议基础（难度：基础）
- **定义**：HTTP 请求/响应、RESTful API、状态码
- **在项目中的体现**：FastAPI 路由定义、HTTP 客户端请求（`httpx`）
- **前置依赖**：无（读者已知）

### 8. JSON 数据格式（难度：基础）
- **定义**：JSON 的序列化和反序列化
- **在项目中的体现**：API 请求/响应的数据格式、`json.loads()` 和 `json.dumps()` 的使用
- **前置依赖**：无（读者已知）

### 9. Pydantic 基础（难度：基础）
- **定义**：数据验证库，用于定义数据模型和验证输入
- **在项目中的体现**：`schema/schema.py` 中的所有模型类（`UserInput`、`ChatMessage`、`ServiceMetadata` 等）
- **前置依赖**：Python 面向对象编程、Python 类型注解

### 10. Pydantic 高级特性（难度：中级）
- **定义**：`BaseSettings`、`SecretStr`、`Field` 验证器、`model_dump()` 方法
- **在项目中的体现**：`Settings` 类（`src/core/settings.py`）、环境变量配置
- **前置依赖**：Pydantic 基础

### 11. FastAPI 基础（难度：中级）
- **定义**：现代 Python Web 框架，用于构建 API
- **在项目中的体现**：`src/service/service.py` 中的路由定义、依赖注入（`Depends`）
- **前置依赖**：Python 异步编程基础、HTTP 协议基础

### 12. FastAPI 依赖注入（难度：中级）
- **定义**：使用 `Depends` 进行依赖注入、生命周期管理（`lifespan`）
- **在项目中的体现**：`verify_bearer` 函数、`lifespan` 上下文管理器
- **前置依赖**：FastAPI 基础

### 13. FastAPI 流式响应（难度：中级）
- **定义**：使用 `StreamingResponse` 返回流式数据、Server-Sent Events (SSE)
- **在项目中的体现**：`/stream` 端点、`message_generator` 函数
- **前置依赖**：FastAPI 基础、Python 异步生成器

### 14. LangChain 消息类型（难度：基础）
- **定义**：`HumanMessage`、`AIMessage`、`ToolMessage`、`SystemMessage` 等消息类型
- **在项目中的体现**：所有 Agent 的状态管理、消息传递
- **前置依赖**：Python 基础语法

### 15. LangChain Runnable 接口（难度：中级）
- **定义**：`Runnable`、`RunnableSerializable`、`RunnableLambda`、`RunnableConfig`
- **在项目中的体现**：模型包装器（`wrap_model`）、工具绑定（`bind_tools`）
- **前置依赖**：LangChain 消息类型、Python 函数式编程基础

### 16. LangChain 工具系统（难度：中级）
- **定义**：工具定义、工具调用、`ToolNode`、工具绑定到模型
- **在项目中的体现**：`tools.py` 中的工具定义、`ToolNode` 的使用（`src/agents/research_assistant.py`）
- **前置依赖**：LangChain Runnable 接口

### 17. LangGraph StateGraph 基础（难度：中级）
- **定义**：状态图（StateGraph）的概念、节点（Node）、边（Edge）、状态（State）
- **在项目中的体现**：所有 Agent 的定义，如 `StateGraph(AgentState)`、`agent.add_node()`、`agent.add_edge()`
- **前置依赖**：LangChain 消息类型、Python 类型注解

### 18. LangGraph 状态管理（难度：中级）
- **定义**：`MessagesState`、自定义状态（`AgentState`）、状态更新、`TypedDict` 与状态
- **在项目中的体现**：所有 Agent 的 `AgentState` 定义、节点函数返回状态更新
- **前置依赖**：LangGraph StateGraph 基础、Python 类型注解

### 19. LangGraph 条件边（难度：中级）
- **定义**：`add_conditional_edges`、条件函数、路由决策
- **在项目中的体现**：`pending_tool_calls` 函数（`src/agents/research_assistant.py`）、`check_safety` 函数
- **前置依赖**：LangGraph StateGraph 基础

### 20. LangGraph 编译和执行（难度：中级）
- **定义**：`compile()` 方法、`ainvoke()` 方法、`astream()` 方法
- **在项目中的体现**：`agent.compile()`、`agent.ainvoke()`、`agent.astream()` 的调用
- **前置依赖**：LangGraph StateGraph 基础、Python 异步编程基础

### 21. LangGraph Interrupt（难度：高级）
- **定义**：`interrupt()` 函数、人机交互循环、中断恢复
- **在项目中的体现**：`interrupt_agent.py` 中的 `determine_birthdate` 函数、`Command(resume=...)` 的使用
- **前置依赖**：LangGraph 编译和执行、LangGraph 状态管理

### 22. LangGraph Command（难度：高级）
- **定义**：`Command` 类型、状态更新与路由的合并、动态路由
- **在项目中的体现**：`command_agent.py` 中的 `node_a` 函数、`Command(goto=..., update=...)`
- **前置依赖**：LangGraph 编译和执行、LangGraph 条件边

### 23. LangGraph Store（难度：高级）
- **定义**：长期存储（Store）、命名空间（namespace）、键值存储、跨会话记忆
- **在项目中的体现**：`interrupt_agent.py` 中的 `store.aget()` 和 `store.aput()`、`initialize_store()` 函数
- **前置依赖**：LangGraph 编译和执行、Python 异步编程基础

### 24. LangGraph Checkpointer（难度：高级）
- **定义**：检查点（Checkpointer）、线程级记忆、会话历史、状态持久化
- **在项目中的体现**：`agent.checkpointer = saver`（`src/service/service.py`）、数据库初始化
- **前置依赖**：LangGraph 编译和执行、数据库基础

### 25. LangGraph Supervisor（难度：高级）
- **定义**：监督者模式、多 Agent 协调、任务分发
- **在项目中的体现**：`langgraph_supervisor_agent.py`、`langgraph_supervisor_hierarchy_agent.py`
- **前置依赖**：LangGraph 编译和执行、LangGraph 条件边

### 26. LangGraph 流式处理（难度：高级）
- **定义**：`stream_mode`、`updates`、`messages`、`custom` 模式、子图流式
- **在项目中的体现**：`agent.astream(stream_mode=["updates", "messages", "custom"], subgraphs=True)`
- **前置依赖**：LangGraph 编译和执行、Python 异步生成器

### 27. AI Agent 基础概念（难度：基础）
- **定义**：什么是 AI Agent、Agent 与普通程序的区别、Agent 的基本组成
- **在项目中的体现**：整个项目的架构、Agent 的定义和使用
- **前置依赖**：无（需要从零解释）

### 28. AI Agent 工具使用（难度：中级）
- **定义**：Agent 如何调用工具、工具调用的流程、工具响应的处理
- **在项目中的体现**：`research_assistant.py` 中的工具调用流程、`ToolNode` 的使用
- **前置依赖**：AI Agent 基础概念、LangChain 工具系统

### 29. RAG 基础概念（难度：中级）
- **定义**：检索增强生成（Retrieval-Augmented Generation）、向量数据库、文档检索
- **在项目中的体现**：`rag_assistant.py`、`knowledge_base_agent.py`、ChromaDB 集成
- **前置依赖**：AI Agent 基础概念、数据库基础

### 30. ChromaDB 基础（难度：中级）
- **定义**：向量数据库、嵌入（Embedding）、相似度搜索
- **在项目中的体现**：`scripts/create_chroma_db.py`、RAG Agent 的文档检索
- **前置依赖**：RAG 基础概念、数据库基础

### 31. 数据库基础（难度：基础）
- **定义**：数据库的基本概念、SQL 基础、连接池
- **在项目中的体现**：PostgreSQL、MongoDB、SQLite 的配置和使用
- **前置依赖**：无（读者已知基础概念）

### 32. 异步数据库操作（难度：中级）
- **定义**：异步数据库连接、异步查询、连接池管理
- **在项目中的体现**：`src/memory/postgres.py`、`src/memory/mongodb.py`、`src/memory/sqlite.py`
- **前置依赖**：数据库基础、Python 异步编程基础

### 33. 环境变量和配置管理（难度：基础）
- **定义**：环境变量的使用、配置文件的组织、敏感信息管理
- **在项目中的体现**：`.env` 文件、`Settings` 类、`SecretStr` 的使用
- **前置依赖**：Pydantic 基础

### 34. HTTP 客户端（难度：基础）
- **定义**：HTTP 客户端库的使用、请求/响应处理、错误处理
- **在项目中的体现**：`httpx` 库的使用（`src/client/client.py`）
- **前置依赖**：HTTP 协议基础、Python 异步编程基础

### 35. 流式 HTTP 请求（难度：中级）
- **定义**：流式 HTTP 请求、SSE 解析、增量数据处理
- **在项目中的体现**：`AgentClient.stream()` 和 `AgentClient.astream()` 方法、`_parse_stream_line()` 函数
- **前置依赖**：HTTP 客户端、Python 异步生成器

### 36. 内容安全审核（难度：中级）
- **定义**：内容审核、安全评估、LlamaGuard
- **在项目中的体现**：`llama_guard.py`、`research_assistant.py` 中的安全检查节点
- **前置依赖**：AI Agent 基础概念、LangGraph 条件边

### 37. 多模型支持（难度：中级）
- **定义**：多 LLM 提供商的抽象、模型切换、统一接口
- **在项目中的体现**：`get_model()` 函数（`src/core/llm.py`）、`AllModelEnum`、各种模型提供商的集成
- **前置依赖**：LangChain Runnable 接口、环境变量和配置管理

### 38. 延迟加载模式（难度：高级）
- **定义**：延迟初始化、异步加载、资源管理
- **在项目中的体现**：`LazyLoadingAgent` 类（`src/agents/lazy_agent.py`）、`load_agent()` 函数
- **前置依赖**：Python 异步编程基础、Python 面向对象编程

### 39. 多 Agent 注册和管理（难度：中级）
- **定义**：Agent 注册表、Agent 选择、动态 Agent 加载
- **在项目中的体现**：`agents` 字典（`src/agents/agents.py`）、`get_agent()` 函数、`get_all_agent_info()` 函数
- **前置依赖**：AI Agent 基础概念、Python 面向对象编程

### 40. Streamlit 基础（难度：中级）
- **定义**：Streamlit 框架、交互式 Web 应用、状态管理
- **在项目中的体现**：`src/streamlit_app.py`、聊天界面实现
- **前置依赖**：Python 基础语法、HTTP 客户端

### 41. 语音输入输出（难度：高级）
- **定义**：语音转文本（STT）、文本转语音（TTS）、音频处理
- **在项目中的体现**：`src/voice/` 目录、OpenAI STT/TTS 集成
- **前置依赖**：Streamlit 基础、HTTP 客户端

### 42. 错误处理和日志（难度：基础）
- **定义**：异常处理、日志记录、错误恢复
- **在项目中的体现**：`try/except` 块、`logging` 模块的使用
- **前置依赖**：Python 基础语法

### 43. 测试基础（难度：中级）
- **定义**：单元测试、集成测试、测试框架（pytest）
- **在项目中的体现**：`tests/` 目录、各种测试文件
- **前置依赖**：Python 基础语法

### 44. Docker 基础（难度：中级）
- **定义**：容器化、Docker Compose、服务编排
- **在项目中的体现**：`docker/` 目录、`compose.yaml` 文件
- **前置依赖**：无（可选内容）

### 45. 架构设计模式识别点（难度：高级）
- **定义**：设计模式在代码中的体现位置（不展开讲解，仅标记）
- **在项目中的体现**：工厂模式（`get_model()`）、策略模式（多模型支持）、适配器模式（多数据库支持）、观察者模式（流式处理）等
- **前置依赖**：所有基础知识点（将在 Phase 4 详细讲解）

## 二、知识依赖图

```text
Python 基础语法
  ├─> Python 面向对象编程
  │     ├─> Pydantic 基础
  │     │     ├─> Pydantic 高级特性
  │     │     │     └─> 环境变量和配置管理
  │     │     └─> FastAPI 基础
  │     │           ├─> FastAPI 依赖注入
  │     │           │     └─> FastAPI 流式响应
  │     │           └─> 多 Agent 注册和管理
  │     ├─> 延迟加载模式
  │     └─> 错误处理和日志
  ├─> Python 函数式编程基础
  │     └─> LangChain Runnable 接口
  │           ├─> LangChain 工具系统
  │           │     └─> AI Agent 工具使用
  │           └─> 多模型支持
  ├─> Python 类型注解
  │     ├─> LangGraph StateGraph 基础
  │     │     ├─> LangGraph 状态管理
  │     │     │     ├─> LangGraph 编译和执行
  │     │     │     │     ├─> LangGraph Interrupt
  │     │     │     │     ├─> LangGraph Command
  │     │     │     │     ├─> LangGraph Store
  │     │     │     │     ├─> LangGraph Checkpointer
  │     │     │     │     ├─> LangGraph Supervisor
  │     │     │     │     └─> LangGraph 流式处理
  │     │     │     └─> LangGraph 条件边
  │     │     └─> Pydantic 基础
  └─> Python 异步编程基础
        ├─> Python 异步生成器
        │     ├─> FastAPI 流式响应
        │     ├─> LangGraph 流式处理
        │     └─> 流式 HTTP 请求
        ├─> 异步数据库操作
        │     ├─> LangGraph Checkpointer
        │     └─> LangGraph Store
        ├─> HTTP 客户端
        │     ├─> 流式 HTTP 请求
        │     └─> Streamlit 基础
        │           └─> 语音输入输出
        └─> FastAPI 基础

HTTP 协议基础
  ├─> FastAPI 基础
  └─> HTTP 客户端

JSON 数据格式
  └─> HTTP 客户端

LangChain 消息类型
  ├─> LangChain Runnable 接口
  └─> LangGraph StateGraph 基础

AI Agent 基础概念
  ├─> AI Agent 工具使用
  ├─> 内容安全审核
  └─> 多 Agent 注册和管理

数据库基础
  ├─> 异步数据库操作
  └─> ChromaDB 基础
        └─> RAG 基础概念
              └─> AI Agent 工具使用

测试基础
  └─> (所有模块的验证)

Docker 基础
  └─> (部署相关，可选)

架构设计模式识别点
  └─> (需要所有基础知识点，Phase 4 展开)
```

## 三、知识点分类统计

### 按难度分类
- **基础**：15 个知识点
- **中级**：20 个知识点
- **高级**：10 个知识点

### 按技术领域分类
- **Python 语言特性**：6 个知识点
- **LangGraph 框架**：12 个知识点
- **LangChain 生态**：4 个知识点
- **Web 框架**：5 个知识点
- **数据库**：4 个知识点
- **AI Agent 概念**：4 个知识点
- **其他**：10 个知识点

### 核心路径（最简学习路径）
```
Python 基础语法
  → Python 类型注解
  → Python 异步编程基础
  → LangChain 消息类型
  → LangGraph StateGraph 基础
  → LangGraph 状态管理
  → LangGraph 编译和执行
  → AI Agent 基础概念
```

### 完整路径（系统学习路径）
按照依赖图的拓扑顺序，从基础到高级逐步学习所有知识点。

