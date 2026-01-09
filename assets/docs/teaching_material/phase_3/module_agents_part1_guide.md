# agents 模块源码导读（第一部分：注册表与工具）

## 1. 模块存在的原因

在 AI Agent 系统中，我们需要管理多个不同的 Agent。每个 Agent 有不同的功能和用途：
- 有些 Agent 可以搜索网络（research-assistant）
- 有些 Agent 可以访问数据库（rag-assistant）
- 有些 Agent 可以执行命令（command-agent）
- 有些 Agent 需要异步初始化（github-mcp-agent）

`agents` 模块的第一部分提供了：
1. **Agent 注册表**：统一管理所有 Agent，提供查询和获取功能
2. **Agent 工具**：定义 Agent 可以使用的工具（如计算器、数据库搜索）
3. **延迟加载支持**：支持需要异步初始化的 Agent

**为什么需要这个模块？**

想象一下，如果没有这个模块，会发生什么：
- 每个模块都需要自己管理 Agent，代码重复
- 无法统一查询可用的 Agent
- 无法支持需要异步初始化的 Agent
- 工具定义散落在各处，难以复用

`agents` 模块的第一部分解决了这些问题：
1. **统一注册表**：所有 Agent 都在一个地方注册，便于管理
2. **工具复用**：工具定义集中管理，多个 Agent 可以共享
3. **延迟加载**：支持需要异步初始化的 Agent（如需要连接外部服务）
4. **类型安全**：使用类型别名和枚举，提供类型检查

根据 Phase 2 的源码地图，`agents` 模块的职责是：
- Agent 注册表管理：维护所有 Agent 的注册表，提供 Agent 的查询和获取功能
- Agent 加载：支持延迟加载 Agent（如需要异步初始化的 Agent）
- Agent 工具：提供 Agent 可用的工具定义

## 2. 核心概念（最少必要）

在理解这个模块的代码之前，我们需要了解几个核心概念：

### 概念A：Agent 图（Agent Graph）

Agent 图是 LangGraph 框架中的核心概念，表示 Agent 的状态流转图。它定义了：
- **状态**：Agent 的状态数据结构
- **节点**：Agent 执行的具体步骤（如调用 LLM、调用工具）
- **边**：节点之间的流转关系

Agent 图有两种类型：
- `CompiledStateGraph`：通过 `StateGraph().compile()` 创建的图
- `Pregel`：通过 `@entrypoint` 装饰器创建的图

### 概念B：工具（Tool）

工具是 Agent 可以调用的函数，用于扩展 Agent 的能力。例如：
- **计算器工具**：Agent 可以调用它来计算数学表达式
- **搜索工具**：Agent 可以调用它来搜索网络
- **数据库工具**：Agent 可以调用它来查询数据库

工具通常使用 `@tool` 装饰器定义，LangChain 会自动生成工具的描述，供 LLM 理解和使用。

### 概念C：延迟加载（Lazy Loading）

延迟加载是一种编程模式，用于延迟对象的创建或初始化。在这个模块中，某些 Agent 需要异步初始化（如连接外部服务），使用延迟加载可以：
- **提高启动速度**：不需要在导入时就初始化所有 Agent
- **支持异步初始化**：允许 Agent 在服务启动时异步初始化
- **错误隔离**：某个 Agent 初始化失败不会影响其他 Agent

### 概念D：类型别名（TypeAlias）

类型别名是给一个复杂的类型起一个简单的名字。在这个模块中：
- `AgentGraph`：表示已加载的 Agent 图（`CompiledStateGraph | Pregel`）
- `AgentGraphLike`：表示可以存储在注册表中的 Agent（包括延迟加载的 Agent）

### 概念E：数据类（Dataclass）

`@dataclass` 是 Python 的装饰器，用于自动生成类的特殊方法（如 `__init__`、`__repr__`）。它简化了数据类的定义。

## 3. 关键类/函数逐段讲解

### 3.1 Agent 数据类和类型别名

#### 代码位置
```python
src/agents/agents.py:21-31
```

#### 完整代码
```python
# Type alias to handle LangGraph's different agent patterns
# - @entrypoint functions return Pregel
# - StateGraph().compile() returns CompiledStateGraph
AgentGraph = CompiledStateGraph | Pregel  # What get_agent() returns (always loaded)
AgentGraphLike = CompiledStateGraph | Pregel | LazyLoadingAgent  # What can be stored in registry


@dataclass
class Agent:
    description: str
    graph_like: AgentGraphLike
```

#### 逐段解释

**第 24-25 行：类型别名定义**

- `AgentGraph = CompiledStateGraph | Pregel`：表示已加载的 Agent 图
  - `CompiledStateGraph`：通过 `StateGraph().compile()` 创建的图
  - `Pregel`：通过 `@entrypoint` 装饰器创建的图
- `AgentGraphLike = CompiledStateGraph | Pregel | LazyLoadingAgent`：表示可以存储在注册表中的 Agent
  - 包括已加载的图和延迟加载的 Agent

**第 28-31 行：Agent 数据类**

- `@dataclass`：自动生成 `__init__`、`__repr__` 等方法
- `description: str`：Agent 的描述信息
- `graph_like: AgentGraphLike`：Agent 的图（可能是已加载的图或延迟加载的 Agent）

**为什么需要类型别名？**

LangGraph 有两种创建 Agent 的方式，返回不同的类型。使用类型别名可以：
1. **统一接口**：`get_agent()` 返回 `AgentGraph`，调用者不需要知道具体类型
2. **类型安全**：类型检查器可以检查类型是否正确

#### 关键点说明

- **类型别名的作用**：简化复杂的类型注解，提高代码可读性
- **数据类的优势**：自动生成常用方法，减少样板代码

### 3.2 agents 注册表

#### 代码位置
```python
src/agents/agents.py:34-64
```

#### 完整代码
```python
agents: dict[str, Agent] = {
    "chatbot": Agent(description="A simple chatbot.", graph_like=chatbot),
    "research-assistant": Agent(
        description="A research assistant with web search and calculator.",
        graph_like=research_assistant,
    ),
    "rag-assistant": Agent(
        description="A RAG assistant with access to information in a database.",
        graph_like=rag_assistant,
    ),
    "command-agent": Agent(description="A command agent.", graph_like=command_agent),
    "bg-task-agent": Agent(description="A background task agent.", graph_like=bg_task_agent),
    "langgraph-supervisor-agent": Agent(
        description="A langgraph supervisor agent", graph_like=langgraph_supervisor_agent
    ),
    "langgraph-supervisor-hierarchy-agent": Agent(
        description="A langgraph supervisor agent with a nested hierarchy of agents",
        graph_like=langgraph_supervisor_hierarchy_agent,
    ),
    "interrupt-agent": Agent(
        description="An agent the uses interrupts.", graph_like=interrupt_agent
    ),
    "knowledge-base-agent": Agent(
        description="A retrieval-augmented generation agent using Amazon Bedrock Knowledge Base",
        graph_like=kb_agent,
    ),
    "github-mcp-agent": Agent(
        description="A GitHub agent with MCP tools for repository management and development workflows.",
        graph_like=github_mcp_agent,
    ),
}
```

#### 逐段解释

**第 34-64 行：agents 注册表**

这是一个字典，键是 Agent ID（字符串），值是 `Agent` 对象。

- `"chatbot"`：简单聊天 Agent
- `"research-assistant"`：研究助手 Agent，具备网络搜索和计算器功能
- `"rag-assistant"`：RAG 助手 Agent，可以访问数据库
- `"command-agent"`：使用 Command 功能的 Agent
- `"bg-task-agent"`：后台任务 Agent
- `"langgraph-supervisor-agent"`：Supervisor Agent
- `"langgraph-supervisor-hierarchy-agent"`：层次结构的 Supervisor Agent
- `"interrupt-agent"`：使用 Interrupt 功能的 Agent
- `"knowledge-base-agent"`：使用 Amazon Bedrock Knowledge Base 的 Agent
- `"github-mcp-agent"`：GitHub MCP Agent（延迟加载）

**为什么使用字典？**

字典提供了快速的查找功能，通过 Agent ID 可以快速找到对应的 Agent。

#### 关键点说明

- **注册表的作用**：统一管理所有 Agent，提供快速查找
- **Agent ID 的命名**：使用 kebab-case（短横线分隔），便于在 URL 中使用

### 3.3 load_agent 函数

#### 代码位置
```python
src/agents/agents.py:67-71
```

#### 完整代码
```python
async def load_agent(agent_id: str) -> None:
    """Load lazy agents if needed."""
    graph_like = agents[agent_id].graph_like
    if isinstance(graph_like, LazyLoadingAgent):
        await graph_like.load()
```

#### 逐段解释

**第 67-71 行：load_agent 函数**

这个函数用于加载延迟加载的 Agent。

- `async def load_agent(agent_id: str)`：异步函数，接收 Agent ID
- `graph_like = agents[agent_id].graph_like`：从注册表中获取 Agent
- `if isinstance(graph_like, LazyLoadingAgent):`：检查是否是延迟加载的 Agent
- `await graph_like.load()`：如果是，调用 `load()` 方法异步加载

**为什么需要这个函数？**

延迟加载的 Agent 需要异步初始化（如连接外部服务），这个函数提供了统一的加载接口。

#### 关键点说明

- **异步加载**：使用 `async/await` 支持异步初始化
- **类型检查**：使用 `isinstance` 检查是否是延迟加载的 Agent

### 3.4 get_agent 函数

#### 代码位置
```python
src/agents/agents.py:74-85
```

#### 完整代码
```python
def get_agent(agent_id: str) -> AgentGraph:
    """Get an agent graph, loading lazy agents if needed."""
    agent_graph = agents[agent_id].graph_like

    # If it's a lazy loading agent, ensure it's loaded and return its graph
    if isinstance(agent_graph, LazyLoadingAgent):
        if not agent_graph._loaded:
            raise RuntimeError(f"Agent {agent_id} not loaded. Call load() first.")
        return agent_graph.get_graph()

    # Otherwise return the graph directly
    return agent_graph
```

#### 逐段解释

**第 74-85 行：get_agent 函数**

这个函数用于获取 Agent 图。

**第 76 行：获取 Agent**

- `agent_graph = agents[agent_id].graph_like`：从注册表中获取 Agent

**第 79-82 行：处理延迟加载的 Agent**

- `if isinstance(agent_graph, LazyLoadingAgent):`：检查是否是延迟加载的 Agent
- `if not agent_graph._loaded:`：检查是否已加载
  - 如果未加载，抛出异常，提示先调用 `load()`
- `return agent_graph.get_graph()`：返回已加载的图

**第 85 行：返回普通 Agent**

- 如果不是延迟加载的 Agent，直接返回图

**为什么需要检查加载状态？**

延迟加载的 Agent 必须先调用 `load()` 初始化，才能获取图。如果不检查，可能会返回未初始化的 Agent。

#### 关键点说明

- **统一接口**：无论是否是延迟加载的 Agent，都通过 `get_agent()` 获取
- **错误处理**：如果延迟加载的 Agent 未加载，抛出清晰的错误信息

### 3.5 get_all_agent_info 函数

#### 代码位置
```python
src/agents/agents.py:88-91
```

#### 完整代码
```python
def get_all_agent_info() -> list[AgentInfo]:
    return [
        AgentInfo(key=agent_id, description=agent.description) for agent_id, agent in agents.items()
    ]
```

#### 逐段解释

**第 88-91 行：get_all_agent_info 函数**

这个函数返回所有 Agent 的信息列表。

- `return [...]`：使用列表推导式生成 `AgentInfo` 列表
- `AgentInfo(key=agent_id, description=agent.description)`：为每个 Agent 创建 `AgentInfo` 对象
- `for agent_id, agent in agents.items()`：遍历注册表中的所有 Agent

**为什么需要这个函数？**

这个函数用于服务发现，客户端可以查询服务支持哪些 Agent。

#### 关键点说明

- **服务发现**：用于 `/info` 端点，返回可用的 Agent 列表
- **数据转换**：将注册表转换为 `AgentInfo` 列表

### 3.6 LazyLoadingAgent 基类

#### 代码位置
```python
src/agents/lazy_agent.py:9-43
```

#### 完整代码
```python
class LazyLoadingAgent(ABC):
    """Base class for agents that require async loading."""

    def __init__(self) -> None:
        """Initialize the agent."""
        self._loaded = False
        self._graph: CompiledStateGraph | Pregel | None = None

    @abstractmethod
    async def load(self) -> None:
        """
        Perform async loading for this agent.

        This method is called during service startup and should handle:
        - Setting up external connections (MCP clients, databases, etc.)
        - Loading tools or resources
        - Any other async setup required
        - Creating the agent's graph
        """
        raise NotImplementedError  # pragma: no cover

    def get_graph(self) -> CompiledStateGraph | Pregel:
        """
        Get the agent's graph.

        Returns the graph instance that was created during load().

        Returns:
            The agent's graph (CompiledStateGraph or Pregel)
        """
        if not self._loaded:
            raise RuntimeError("Agent not loaded. Call load() first.")
        if self._graph is None:
            raise RuntimeError("Agent graph not created during load().")
        return self._graph
```

#### 逐段解释

**第 9-15 行：类定义和初始化**

- `class LazyLoadingAgent(ABC)`：抽象基类，继承自 `ABC`
- `__init__`：初始化方法
  - `self._loaded = False`：标记是否已加载
  - `self._graph = None`：存储 Agent 图

**第 17-28 行：load 抽象方法**

- `@abstractmethod`：抽象方法，子类必须实现
- `async def load(self)`：异步加载方法
- 文档字符串说明了 `load()` 应该做什么：
  - 设置外部连接（MCP 客户端、数据库等）
  - 加载工具或资源
  - 执行其他异步设置
  - 创建 Agent 图

**第 30-43 行：get_graph 方法**

- `def get_graph(self)`：获取 Agent 图
- `if not self._loaded:`：检查是否已加载
- `if self._graph is None:`：检查图是否已创建
- `return self._graph`：返回图

**为什么需要抽象基类？**

抽象基类定义了延迟加载 Agent 的接口，确保所有延迟加载的 Agent 都实现 `load()` 方法。

#### 关键点说明

- **抽象基类的作用**：定义接口，确保子类实现必要的方法
- **状态管理**：使用 `_loaded` 标记是否已加载，防止重复加载

### 3.7 calculator 工具

#### 代码位置
```python
src/agents/tools.py:10-42
```

#### 完整代码
```python
def calculator_func(expression: str) -> str:
    """Calculates a math expression using numexpr.

    Useful for when you need to answer questions about math using numexpr.
    This tool is only for math questions and nothing else. Only input
    math expressions.

    Args:
        expression (str): A valid numexpr formatted math expression.

    Returns:
        str: The result of the math expression.
    """

    try:
        local_dict = {"pi": math.pi, "e": math.e}
        output = str(
            numexpr.evaluate(
                expression.strip(),
                global_dict={},  # restrict access to globals
                local_dict=local_dict,  # add common mathematical functions
            )
        )
        return re.sub(r"^\[|\]$", "", output)
    except Exception as e:
        raise ValueError(
            f'calculator("{expression}") raised error: {e}.'
            " Please try again with a valid numerical expression"
        )


calculator: BaseTool = tool(calculator_func)
calculator.name = "Calculator"
```

#### 逐段解释

**第 10-22 行：calculator_func 函数**

这个函数实现计算器的功能。

- `def calculator_func(expression: str) -> str`：接收数学表达式字符串，返回结果字符串
- 文档字符串：描述工具的功能和使用场景
  - LLM 会根据这个描述决定是否使用这个工具
  - `Args` 和 `Returns` 说明了参数和返回值

**第 24-33 行：计算逻辑**

- `local_dict = {"pi": math.pi, "e": math.e}`：定义局部变量，提供数学常数
- `numexpr.evaluate(...)`：使用 `numexpr` 库计算表达式
  - `global_dict={}`：限制全局变量访问，提高安全性
  - `local_dict=local_dict`：提供数学常数
- `re.sub(r"^\[|\]$", "", output)`：移除输出中的方括号（`numexpr` 有时会返回带方括号的结果）

**第 34-38 行：错误处理**

- `except Exception as e:`：捕获所有异常
- `raise ValueError(...)`：抛出更友好的错误信息

**第 41-42 行：创建工具**

- `calculator: BaseTool = tool(calculator_func)`：使用 `@tool` 装饰器创建工具
- `calculator.name = "Calculator"`：设置工具名称

**为什么使用 numexpr？**

`numexpr` 是一个安全的数学表达式求值库，它：
1. **安全性**：限制可访问的变量和函数，防止代码注入
2. **性能**：比 `eval()` 更快
3. **功能**：支持常见的数学运算

#### 关键点说明

- **工具描述的重要性**：LLM 根据描述决定是否使用工具，描述要清晰准确
- **安全性**：使用 `numexpr` 而不是 `eval()`，防止代码注入
- **错误处理**：提供友好的错误信息，帮助调试

### 3.8 database_search 工具

#### 代码位置
```python
src/agents/tools.py:45-80
```

#### 完整代码
```python
# Format retrieved documents
def format_contexts(docs):
    return "\n\n".join(doc.page_content for doc in docs)


def load_chroma_db():
    # Create the embedding function for our project description database
    try:
        embeddings = OpenAIEmbeddings()
    except Exception as e:
        raise RuntimeError(
            "Failed to initialize OpenAIEmbeddings. Ensure the OpenAI API key is set."
        ) from e

    # Load the stored vector database
    chroma_db = Chroma(persist_directory="./chroma_db", embedding_function=embeddings)
    retriever = chroma_db.as_retriever(search_kwargs={"k": 5})
    return retriever


def database_search_func(query: str) -> str:
    """Searches chroma_db for information in the company's handbook."""
    # Get the chroma retriever
    retriever = load_chroma_db()

    # Search the database for relevant documents
    documents = retriever.invoke(query)

    # Format the documents into a string
    context_str = format_contexts(documents)

    return context_str


database_search: BaseTool = tool(database_search_func)
database_search.name = "Database_Search"  # Update name with the purpose of your database
```

#### 逐段解释

**第 46-47 行：format_contexts 函数**

格式化检索到的文档。

- `"\n\n".join(...)`：用两个换行符连接文档内容

**第 50-62 行：load_chroma_db 函数**

加载 ChromaDB 向量数据库。

- `OpenAIEmbeddings()`：创建嵌入模型（用于将文本转换为向量）
- `Chroma(persist_directory="./chroma_db", ...)`：加载持久化的向量数据库
- `as_retriever(search_kwargs={"k": 5})`：创建检索器，返回最相关的 5 个文档

**第 65-76 行：database_search_func 函数**

实现数据库搜索功能。

- `retriever = load_chroma_db()`：加载检索器
- `documents = retriever.invoke(query)`：搜索相关文档
- `context_str = format_contexts(documents)`：格式化文档
- `return context_str`：返回格式化的文档字符串

**第 79-80 行：创建工具**

- `database_search: BaseTool = tool(database_search_func)`：创建工具
- `database_search.name = "Database_Search"`：设置工具名称

**为什么需要向量数据库？**

向量数据库用于语义搜索，可以根据查询的语义（而不是关键词）找到相关文档。这对于 RAG（检索增强生成）非常重要。

#### 关键点说明

- **向量数据库**：使用 ChromaDB 存储和检索文档
- **语义搜索**：根据查询的语义找到相关文档
- **文档格式化**：将检索到的文档格式化为字符串，供 LLM 使用

### 3.9 CustomData 类

#### 代码位置
```python
src/agents/utils.py:8-17
```

#### 完整代码
```python
class CustomData(BaseModel):
    "Custom data being sent by an agent"

    data: dict[str, Any] = Field(description="The custom data")

    def to_langchain(self) -> ChatMessage:
        return ChatMessage(content=[self.data], role="custom")

    def dispatch(self, writer: StreamWriter) -> None:
        writer(self.to_langchain())
```

#### 逐段解释

**第 8-12 行：CustomData 类定义**

- `class CustomData(BaseModel)`：使用 Pydantic 定义数据模型
- `data: dict[str, Any]`：自定义数据字典

**第 13-14 行：to_langchain 方法**

将 `CustomData` 转换为 LangChain 的 `ChatMessage`。

- `ChatMessage(content=[self.data], role="custom")`：创建自定义消息
- `role="custom"`：标记为自定义消息

**第 16-17 行：dispatch 方法**

通过 `StreamWriter` 发送自定义数据。

- `writer(self.to_langchain())`：将数据写入流

**为什么需要 CustomData？**

某些 Agent 需要发送自定义数据（如任务状态更新），`CustomData` 提供了统一的数据格式。

#### 关键点说明

- **自定义消息**：允许 Agent 发送自定义数据，扩展 Agent 的能力
- **流式输出**：通过 `StreamWriter` 支持流式输出

## 4. 一次典型调用流程

### 4.1 调用场景

最常见的调用场景是：服务启动时加载所有 Agent，然后根据请求获取对应的 Agent。

### 4.2 调用流程图

```mermaid
sequenceDiagram
    participant Service as service 模块
    participant Agents as agents 模块
    participant Registry as agents 注册表
    participant LazyAgent as LazyLoadingAgent
    participant Tools as tools 模块

    Note over Service: 服务启动时
    Service->>Agents: get_all_agent_info()
    Agents->>Registry: 遍历 agents 字典
    Registry-->>Agents: 返回 Agent 列表
    Agents-->>Service: 返回 AgentInfo 列表
    
    loop 每个 Agent
        Service->>Agents: load_agent(agent_id)
        Agents->>Registry: 获取 Agent
        Registry-->>Agents: 返回 graph_like
        alt 延迟加载的 Agent
            Agents->>LazyAgent: graph_like.load()
            LazyAgent->>LazyAgent: 异步初始化
            LazyAgent->>LazyAgent: 创建 Agent 图
            LazyAgent-->>Agents: 加载完成
        end
    end
    
    Note over Service: 处理请求时
    Service->>Agents: get_agent(agent_id)
    Agents->>Registry: 获取 Agent
    alt 延迟加载的 Agent
        Agents->>LazyAgent: 检查 _loaded
        LazyAgent-->>Agents: 返回图
    else 普通 Agent
        Agents->>Registry: 直接返回图
    end
    Agents-->>Service: 返回 AgentGraph
    
    Note over Agents: Agent 执行时
    Agents->>Tools: 调用工具（如 calculator）
    Tools-->>Agents: 返回结果
```

### 4.3 代码示例

**服务启动时加载 Agent：**

```python
from agents import get_all_agent_info, load_agent, get_agent

# 获取所有 Agent 信息
agents = get_all_agent_info()
for agent_info in agents:
    # 加载 Agent（如果是延迟加载的）
    await load_agent(agent_info.key)
    
    # 获取 Agent 图
    agent = get_agent(agent_info.key)
    
    # 附加 Checkpointer 和 Store
    agent.checkpointer = checkpointer
    agent.store = store
```

**使用工具：**

```python
from agents.tools import calculator

# Agent 会自动调用工具
# 例如，当用户问 "What is 2 + 2?" 时
# Agent 会调用 calculator("2 + 2")
result = calculator.invoke("2 + 2")
print(result)  # 输出: "4"
```

### 4.4 执行过程说明

1. **服务启动阶段**：
   - 调用 `get_all_agent_info()` 获取所有 Agent 信息
   - 遍历所有 Agent，调用 `load_agent()` 加载延迟加载的 Agent
   - 调用 `get_agent()` 获取 Agent 图
   - 将 Checkpointer 和 Store 附加到 Agent

2. **处理请求时**：
   - 根据 Agent ID 调用 `get_agent()` 获取 Agent
   - 如果是延迟加载的 Agent，检查是否已加载
   - 返回 Agent 图供执行

3. **Agent 执行时**：
   - Agent 根据用户输入决定是否调用工具
   - 如果需要，调用工具（如 `calculator`、`database_search`）
   - 工具返回结果，Agent 继续处理

## 5. 新手常见误解

### 误解1：所有 Agent 都需要延迟加载

**错误理解**：所有 Agent 都必须继承 `LazyLoadingAgent` 并实现 `load()` 方法。

**正确理解**：只有需要异步初始化的 Agent 才需要延迟加载。大多数 Agent 可以直接在模块导入时创建，不需要延迟加载。

**为什么会误解**：看到 `LazyLoadingAgent` 基类，可能以为所有 Agent 都需要它。

**正确理解**：
```python
# ✅ 普通 Agent：直接创建
def research_assistant():
    # 创建 Agent 图
    graph = StateGraph(...)
    return graph.compile()

# ✅ 延迟加载的 Agent：需要异步初始化
class GitHubMCPAgent(LazyLoadingAgent):
    async def load(self):
        # 连接外部服务
        self.client = await connect_mcp()
        # 创建 Agent 图
        self._graph = create_graph(self.client)
        self._loaded = True
```

### 误解2：工具可以直接被 Agent 使用

**错误理解**：定义了工具后，Agent 会自动使用它。

**正确理解**：工具需要绑定到 LLM 模型，Agent 才能使用。通常使用 `model.bind_tools(tools)` 将工具绑定到模型。

**为什么会误解**：工具定义看起来很简单，可能以为会自动生效。

**正确用法**：
```python
from agents.tools import calculator
from langchain_core.language_models import BaseChatModel

# ✅ 正确：绑定工具到模型
tools = [calculator]
model = get_model(...)
bound_model = model.bind_tools(tools)

# 现在 Agent 可以使用 calculator 工具了
```

### 误解3：get_agent 会自动加载延迟加载的 Agent

**错误理解**：调用 `get_agent()` 时，如果 Agent 未加载，会自动加载。

**正确理解**：`get_agent()` 不会自动加载，如果延迟加载的 Agent 未加载，会抛出异常。必须先调用 `load_agent()` 加载。

**为什么会误解**：函数名 `get_agent` 可能让人以为会自动处理加载。

**正确用法**：
```python
# ✅ 正确：先加载，再获取
await load_agent("github-mcp-agent")
agent = get_agent("github-mcp-agent")

# ❌ 错误：直接获取未加载的 Agent
agent = get_agent("github-mcp-agent")  # 会抛出 RuntimeError
```

### 误解4：工具函数就是工具

**错误理解**：定义了工具函数（如 `calculator_func`），Agent 就可以直接使用。

**正确理解**：工具函数需要包装成 `BaseTool` 对象，Agent 才能使用。使用 `@tool` 装饰器可以自动包装。

**为什么会误解**：工具函数和工具对象容易混淆。

**正确理解**：
```python
# 工具函数
def calculator_func(expression: str) -> str:
    # 实现计算逻辑
    pass

# 工具对象（Agent 实际使用的是这个）
calculator: BaseTool = tool(calculator_func)

# Agent 使用工具对象，不是工具函数
tools = [calculator]  # ✅ 正确
tools = [calculator_func]  # ❌ 错误
```

## 6. 小结

### 本模块的核心价值

`agents` 模块的第一部分提供了 Agent 注册表管理和工具定义的基础功能。它统一管理所有 Agent，支持延迟加载，并提供可复用的工具定义。

### 关键要点回顾

- **统一注册表**：所有 Agent 都在 `agents` 字典中注册，便于管理和查找
- **延迟加载支持**：通过 `LazyLoadingAgent` 基类支持需要异步初始化的 Agent
- **工具复用**：工具定义集中管理，多个 Agent 可以共享
- **类型安全**：使用类型别名提供类型检查
- **服务发现**：通过 `get_all_agent_info()` 支持服务发现

### 下一步学习建议

建议接下来学习 `agents` 模块的第二部分：具体的 Agent 实现。了解不同 Agent 的实现方式，包括：
- 简单 Agent（如 `chatbot`）
- 带工具的 Agent（如 `research_assistant`）
- 使用高级功能的 Agent（如 `interrupt_agent`、`command_agent`）

这将帮助你理解如何构建不同类型的 Agent。

