# schema 模块源码导读

## 1. 模块存在的原因

在构建一个 Web API 服务时，我们需要定义清晰的数据结构。这些数据结构用于：
1. **接收用户请求**：定义客户端发送给服务端的数据格式
2. **返回服务响应**：定义服务端返回给客户端的数据格式
3. **类型安全**：在代码中使用类型注解，让 IDE 和类型检查器帮助我们避免错误

在这个 AI Agent 项目中，`schema` 模块就承担了定义所有数据结构的职责。

**为什么需要这个模块？**

想象一下，如果没有这个模块，会发生什么：
- 每个模块都自己定义数据结构，导致重复和不一致
- API 请求和响应的格式不明确，容易出现错误
- 无法利用类型检查器的帮助，容易传入错误类型的数据
- 当需要修改数据结构时，需要在多个地方修改

`schema` 模块解决了这些问题：
1. **统一数据定义**：所有数据结构都在一个地方定义，便于维护
2. **自动验证**：使用 Pydantic 自动验证数据格式，不符合要求的数据会被拒绝
3. **类型安全**：使用类型注解，IDE 可以提供自动补全和类型检查
4. **文档生成**：Pydantic 模型可以自动生成 API 文档（如 OpenAPI/Swagger）

根据 Phase 2 的源码地图，`schema` 模块的职责是：
- 定义 API 数据模型：定义 HTTP API 请求和响应的数据结构（如 `UserInput`、`ChatMessage`、`ServiceMetadata` 等）
- 定义业务数据模型：定义 LLM 模型名称枚举、提供商枚举等业务概念
- 数据验证：使用 Pydantic 对数据进行验证和序列化
- 类型定义：提供类型别名（如 `AllModelEnum`）用于类型检查

## 2. 核心概念（最少必要）

在理解这个模块的代码之前，我们需要了解几个核心概念：

### 概念A：Pydantic BaseModel

`BaseModel` 是 Pydantic 提供的基类，用于定义数据模型。它的特点是：
- 自动验证数据：当创建模型实例时，会自动验证字段的类型和值
- 自动序列化：可以将模型实例转换为字典或 JSON
- 类型注解：使用 Python 的类型注解定义字段类型

### 概念B：枚举类型（Enum）

枚举类型用于定义一组固定的常量值。在这个模块中，我们使用枚举来定义：
- LLM 模型名称（如 `OpenAIModelName.GPT_5_NANO`）
- 提供商名称（如 `Provider.OPENAI`）

使用枚举的好处是避免拼写错误，并且 IDE 可以提供自动补全。

### 概念C：类型别名（TypeAlias）

类型别名是给一个复杂的类型起一个简单的名字。例如 `AllModelEnum` 是多个模型枚举的联合类型，使用类型别名可以让代码更易读。

### 概念D：TypedDict

`TypedDict` 是 Python 3.8+ 引入的特殊类型，用于定义字典的结构。它提供了类型检查，但运行时仍然是普通的字典。与 `BaseModel` 的区别是：
- `BaseModel`：运行时是对象，有验证功能
- `TypedDict`：运行时是字典，只有类型检查功能

### 概念E：Literal 类型

`Literal` 类型用于限制值只能是几个特定的字面量。例如 `type: Literal["human", "ai", "tool"]` 表示 `type` 字段只能是这三个字符串之一。

### 概念F：Field 函数

`Field` 是 Pydantic 提供的函数，用于定义字段的元数据，如：
- `description`：字段的描述（用于生成文档）
- `default`：默认值
- `examples`：示例值（用于生成文档）

## 3. 关键类/函数逐段讲解

### 3.1 Provider 枚举

#### 代码位置
```python
src/schema/models.py:5-18
```

#### 完整代码
```python
class Provider(StrEnum):
    OPENAI = auto()
    OPENAI_COMPATIBLE = auto()
    AZURE_OPENAI = auto()
    DEEPSEEK = auto()
    ANTHROPIC = auto()
    GOOGLE = auto()
    VERTEXAI = auto()
    GROQ = auto()
    AWS = auto()
    OLLAMA = auto()
    OPENROUTER = auto()
    FAKE = auto()
```

#### 逐段解释

**第 5-18 行：Provider 枚举定义**

`Provider` 枚举定义了所有支持的 LLM 提供商。

- `class Provider(StrEnum)`：继承自 `StrEnum`，表示枚举值既是枚举成员，也是字符串
- `OPENAI = auto()`：`auto()` 会自动生成值，对于 `StrEnum`，值就是成员名的小写形式（如 `"openai"`）

这个枚举在 `core` 模块的 `Settings` 类中使用，用于标识配置了哪些提供商。

#### 关键点说明

- **StrEnum 的优势**：可以直接与字符串比较，使用更方便
- **auto() 的作用**：自动生成枚举值，避免手动指定

### 3.2 模型名称枚举

#### 代码位置
```python
src/schema/models.py:20-123
```

#### 完整代码
```python
class OpenAIModelName(StrEnum):
    """https://platform.openai.com/docs/models/gpt-4o"""

    GPT_5_NANO = "gpt-5-nano"
    GPT_5_MINI = "gpt-5-mini"
    GPT_5_1 = "gpt-5.1"


class AzureOpenAIModelName(StrEnum):
    """Azure OpenAI model names"""

    AZURE_GPT_4O = "azure-gpt-4o"
    AZURE_GPT_4O_MINI = "azure-gpt-4o-mini"


class DeepseekModelName(StrEnum):
    """https://api-docs.deepseek.com/quick_start/pricing"""

    DEEPSEEK_CHAT = "deepseek-chat"


class AnthropicModelName(StrEnum):
    """https://docs.anthropic.com/en/docs/about-claude/models#model-names"""

    HAIKU_45 = "claude-haiku-4-5"
    SONNET_45 = "claude-sonnet-4-5"


class GoogleModelName(StrEnum):
    """https://ai.google.dev/gemini-api/docs/models/gemini"""

    GEMINI_15_PRO = "gemini-1.5-pro"
    GEMINI_20_FLASH = "gemini-2.0-flash"
    GEMINI_20_FLASH_LITE = "gemini-2.0-flash-lite"
    GEMINI_25_FLASH = "gemini-2.5-flash"
    GEMINI_25_PRO = "gemini-2.5-pro"
    GEMINI_30_PRO = "gemini-3-pro-preview"


class VertexAIModelName(StrEnum):
    """https://cloud.google.com/vertex-ai/generative-ai/docs/models"""

    GEMINI_15_PRO = "gemini-1.5-pro"
    GEMINI_20_FLASH = "gemini-2.0-flash"
    GEMINI_20_FLASH_LITE = "models/gemini-2.0-flash-lite"
    GEMINI_25_FLASH = "models/gemini-2.5-flash"
    GEMINI_25_PRO = "gemini-2.5-pro"
    GEMINI_30_PRO = "gemini-3-pro-preview"


class GroqModelName(StrEnum):
    """https://console.groq.com/docs/models"""

    LLAMA_31_8B = "llama-3.1-8b"
    LLAMA_33_70B = "llama-3.3-70b"

    LLAMA_GUARD_4_12B = "meta-llama/llama-guard-4-12b"


class AWSModelName(StrEnum):
    """https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html"""

    BEDROCK_HAIKU = "bedrock-3.5-haiku"
    BEDROCK_SONNET = "bedrock-3.5-sonnet"


class OllamaModelName(StrEnum):
    """https://ollama.com/search"""

    OLLAMA_GENERIC = "ollama"


class OpenRouterModelName(StrEnum):
    """https://openrouter.ai/models"""

    GEMINI_25_FLASH = "google/gemini-2.5-flash"


class OpenAICompatibleName(StrEnum):
    """https://platform.openai.com/docs/guides/text-generation"""

    OPENAI_COMPATIBLE = "openai-compatible"


class FakeModelName(StrEnum):
    """Fake model for testing."""

    FAKE = "fake"
```

#### 逐段解释

这些枚举定义了各个提供商支持的模型名称。每个枚举都：
- 继承自 `StrEnum`：值既是枚举成员，也是字符串
- 包含文档字符串：指向官方文档链接
- 定义具体的模型名称：枚举成员名（如 `GPT_5_NANO`）对应实际的模型名称字符串（如 `"gpt-5-nano"`）

**为什么需要这么多枚举？**

不同的提供商有不同的模型名称格式，使用枚举可以：
1. **类型安全**：确保只能使用支持的模型名称
2. **IDE 支持**：提供自动补全
3. **文档清晰**：每个枚举都有文档字符串，说明支持的模型

#### 关键点说明

- **枚举值的作用**：枚举值（如 `"gpt-5-nano"`）是实际传递给 LLM API 的模型名称
- **枚举成员名的作用**：枚举成员名（如 `GPT_5_NANO`）是代码中使用的标识符

### 3.3 AllModelEnum 类型别名

#### 代码位置
```python
src/schema/models.py:110-123
```

#### 完整代码
```python
AllModelEnum: TypeAlias = (
    OpenAIModelName
    | OpenAICompatibleName
    | AzureOpenAIModelName
    | DeepseekModelName
    | AnthropicModelName
    | GoogleModelName
    | VertexAIModelName
    | GroqModelName
    | AWSModelName
    | OllamaModelName
    | OpenRouterModelName
    | FakeModelName
)
```

#### 逐段解释

**第 110-123 行：AllModelEnum 类型别名**

`AllModelEnum` 是一个类型别名，表示所有模型枚举的联合类型。

- `TypeAlias`：表示这是一个类型别名
- `|`：表示联合类型（Union），意思是 `AllModelEnum` 可以是任意一个模型枚举类型

**为什么需要这个类型别名？**

在代码中，我们经常需要表示"任意一个模型名称"，而不是特定提供商的模型名称。使用 `AllModelEnum` 可以：
1. **简化类型注解**：不需要写很长的联合类型
2. **统一接口**：`get_model()` 函数接受 `AllModelEnum` 类型，可以接受任何提供商的模型

#### 关键点说明

- **类型别名 vs 枚举**：`AllModelEnum` 是类型别名，不是枚举，不能直接使用 `AllModelEnum.GPT_5_NANO`，需要使用 `OpenAIModelName.GPT_5_NANO`
- **联合类型的作用**：表示可以是多个类型中的任意一个

### 3.4 UserInput 类

#### 代码位置
```python
src/schema/schema.py:40-67
```

#### 完整代码
```python
class UserInput(BaseModel):
    """Basic user input for the agent."""

    message: str = Field(
        description="User input to the agent.",
        examples=["What is the weather in Tokyo?"],
    )
    model: SerializeAsAny[AllModelEnum] | None = Field(
        title="Model",
        description="LLM Model to use for the agent. Defaults to the default model set in the settings of the service.",
        default=None,
        examples=[OpenAIModelName.GPT_5_NANO, AnthropicModelName.HAIKU_45],
    )
    thread_id: str | None = Field(
        description="Thread ID to persist and continue a multi-turn conversation.",
        default=None,
        examples=["847c6285-8fc9-4560-a83f-4e6285809254"],
    )
    user_id: str | None = Field(
        description="User ID to persist and continue a conversation across multiple threads.",
        default=None,
        examples=["847c6285-8fc9-4560-a83f-4e6285809254"],
    )
    agent_config: dict[str, Any] = Field(
        description="Additional configuration to pass through to the agent",
        default={},
        examples=[{"spicy_level": 0.8}],
    )
```

#### 逐段解释

**第 40-67 行：UserInput 类定义**

`UserInput` 是用户发送给服务端的请求数据模型。

- `class UserInput(BaseModel)`：继承自 `BaseModel`，使用 Pydantic 的验证功能

**第 43-46 行：message 字段**

- `message: str`：用户输入的消息内容，必填字段
- `Field(description=..., examples=...)`：定义字段的描述和示例，用于生成 API 文档

**第 47-52 行：model 字段**

- `model: SerializeAsAny[AllModelEnum] | None`：可选的模型名称
  - `SerializeAsAny`：Pydantic 的特殊类型，用于序列化时保留原始类型信息
  - `AllModelEnum | None`：可以是任意模型枚举，也可以是 `None`（使用默认模型）
- `default=None`：默认值是 `None`，表示如果不指定，使用服务端的默认模型

**第 53-57 行：thread_id 字段**

- `thread_id: str | None`：线程 ID，用于多轮对话
- 如果提供 `thread_id`，Agent 会继续之前的对话；如果不提供，会创建新的对话

**第 58-62 行：user_id 字段**

- `user_id: str | None`：用户 ID，用于跨线程的记忆
- 同一个 `user_id` 的不同 `thread_id` 可以共享某些记忆（如长期记忆）

**第 63-67 行：agent_config 字段**

- `agent_config: dict[str, Any]`：额外的 Agent 配置
- 可以传递自定义的配置项给 Agent，例如 `{"spicy_level": 0.8}`

#### 关键点说明

- **必填 vs 可选**：没有 `default` 的字段是必填的（如 `message`），有 `default` 的字段是可选的
- **类型注解的作用**：Pydantic 会根据类型注解自动验证数据

### 3.5 StreamInput 类

#### 代码位置
```python
src/schema/schema.py:70-76
```

#### 完整代码
```python
class StreamInput(UserInput):
    """User input for streaming the agent's response."""

    stream_tokens: bool = Field(
        description="Whether to stream LLM tokens to the client.",
        default=True,
    )
```

#### 逐段解释

**第 70-76 行：StreamInput 类定义**

`StreamInput` 继承自 `UserInput`，用于流式请求。

- `class StreamInput(UserInput)`：继承自 `UserInput`，拥有 `UserInput` 的所有字段
- `stream_tokens: bool`：是否流式返回 Token（逐字返回）
  - `True`：返回每个 Token，实现打字机效果
  - `False`：只返回完整的消息，不返回中间 Token

**为什么需要继承？**

流式请求和普通请求的大部分字段是相同的，只有 `stream_tokens` 字段不同。使用继承可以：
1. **代码复用**：不需要重复定义相同的字段
2. **类型兼容**：`StreamInput` 可以当作 `UserInput` 使用

#### 关键点说明

- **继承的优势**：避免重复代码，保持数据结构的一致性

### 3.6 ChatMessage 类

#### 代码位置
```python
src/schema/schema.py:91-136
```

#### 完整代码
```python
class ChatMessage(BaseModel):
    """Message in a chat."""

    type: Literal["human", "ai", "tool", "custom"] = Field(
        description="Role of the message.",
        examples=["human", "ai", "tool", "custom"],
    )
    content: str = Field(
        description="Content of the message.",
        examples=["Hello, world!"],
    )
    tool_calls: list[ToolCall] = Field(
        description="Tool calls in the message.",
        default=[],
    )
    tool_call_id: str | None = Field(
        description="Tool call that this message is responding to.",
        default=None,
        examples=["call_Jja7J89XsjrOLA5r!MEOW!SL"],
    )
    run_id: str | None = Field(
        description="Run ID of the message.",
        default=None,
        examples=["847c6285-8fc9-4560-a83f-4e6285809254"],
    )
    response_metadata: dict[str, Any] = Field(
        description="Response metadata. For example: response headers, logprobs, token counts.",
        default={},
    )
    custom_data: dict[str, Any] = Field(
        description="Custom message data.",
        default={},
    )

    def pretty_repr(self) -> str:
        """Get a pretty representation of the message."""
        base_title = self.type.title() + " Message"
        padded = " " + base_title + " "
        sep_len = (80 - len(padded)) // 2
        sep = "=" * sep_len
        second_sep = sep + "=" if len(padded) % 2 else sep
        title = f"{sep}{padded}{second_sep}"
        return f"{title}\n\n{self.content}"

    def pretty_print(self) -> None:
        print(self.pretty_repr())  # noqa: T201
```

#### 逐段解释

**第 91-123 行：ChatMessage 类定义**

`ChatMessage` 是服务端返回给客户端的消息数据模型。

**第 94-97 行：type 字段**

- `type: Literal["human", "ai", "tool", "custom"]`：消息类型
  - `"human"`：用户消息
  - `"ai"`：AI 回复
  - `"tool"`：工具调用结果
  - `"custom"`：自定义消息
- `Literal` 类型限制值只能是这几个字符串之一

**第 98-101 行：content 字段**

- `content: str`：消息内容

**第 102-105 行：tool_calls 字段**

- `tool_calls: list[ToolCall]`：工具调用列表
- 当 AI 需要调用工具时，会在这里列出要调用的工具

**第 106-110 行：tool_call_id 字段**

- `tool_call_id: str | None`：关联的工具调用 ID
- 当消息类型是 `"tool"` 时，这个字段指向对应的工具调用

**第 111-115 行：run_id 字段**

- `run_id: str | None`：运行 ID
- 用于追踪和反馈，同一个对话的所有消息共享同一个 `run_id`

**第 116-119 行：response_metadata 字段**

- `response_metadata: dict[str, Any]`：响应元数据
- 包含额外的信息，如 Token 数量、日志概率等

**第 120-123 行：custom_data 字段**

- `custom_data: dict[str, Any]`：自定义数据
- 用于存储自定义的消息数据

**第 125-133 行：pretty_repr 方法**

这个方法生成一个格式化的字符串表示，用于美化输出。

- `base_title`：生成标题（如 `"Human Message"`）
- `sep`：生成分隔线
- 返回格式化的字符串

**第 135-136 行：pretty_print 方法**

直接打印格式化的消息。

#### 关键点说明

- **Literal 类型的作用**：限制值只能是几个特定的字符串，提供类型安全
- **可选字段的默认值**：大部分字段都有默认值，只有 `type` 和 `content` 是必填的

### 3.7 ToolCall TypedDict

#### 代码位置
```python
src/schema/schema.py:79-88
```

#### 完整代码
```python
class ToolCall(TypedDict):
    """Represents a request to call a tool."""

    name: str
    """The name of the tool to be called."""
    args: dict[str, Any]
    """The arguments to the tool call."""
    id: str | None
    """An identifier associated with the tool call."""
    type: NotRequired[Literal["tool_call"]]
```

#### 逐段解释

**第 79-88 行：ToolCall TypedDict 定义**

`ToolCall` 是一个 `TypedDict`，用于定义工具调用的数据结构。

- `class ToolCall(TypedDict)`：使用 `TypedDict` 定义字典结构
- `name: str`：工具名称（必填）
- `args: dict[str, Any]`：工具参数（必填）
- `id: str | None`：工具调用 ID（可选）
- `type: NotRequired[Literal["tool_call"]]`：类型标识（可选）
  - `NotRequired`：表示这个字段是可选的
  - `Literal["tool_call"]`：值只能是 `"tool_call"`

**为什么使用 TypedDict 而不是 BaseModel？**

`ToolCall` 通常是从 LangChain 的消息中提取的，LangChain 返回的是字典格式。使用 `TypedDict` 可以：
1. **保持字典格式**：不需要转换为对象
2. **类型检查**：仍然可以获得类型检查的好处

#### 关键点说明

- **TypedDict vs BaseModel**：`TypedDict` 运行时是字典，`BaseModel` 运行时是对象
- **NotRequired 的作用**：标记可选字段

### 3.8 ServiceMetadata 类

#### 代码位置
```python
src/schema/schema.py:22-37
```

#### 完整代码
```python
class ServiceMetadata(BaseModel):
    """Metadata about the service including available agents and models."""

    agents: list[AgentInfo] = Field(
        description="List of available agents.",
    )
    models: list[AllModelEnum] = Field(
        description="List of available LLMs.",
    )
    default_agent: str = Field(
        description="Default agent used when none is specified.",
        examples=["research-assistant"],
    )
    default_model: AllModelEnum = Field(
        description="Default model used when none is specified.",
    )
```

#### 逐段解释

**第 22-37 行：ServiceMetadata 类定义**

`ServiceMetadata` 是服务元数据，用于 `/info` 端点返回服务信息。

- `agents: list[AgentInfo]`：可用的 Agent 列表
- `models: list[AllModelEnum]`：可用的模型列表
- `default_agent: str`：默认 Agent ID
- `default_model: AllModelEnum`：默认模型

这个类用于客户端查询服务支持哪些 Agent 和模型。

#### 关键点说明

- **服务发现**：客户端可以通过 `/info` 端点获取这些信息，动态选择可用的 Agent 和模型

### 3.9 TaskData 类

#### 代码位置
```python
src/schema/task_data.py:6-35
```

#### 完整代码
```python
class TaskData(BaseModel):
    name: str | None = Field(
        description="Name of the task.", default=None, examples=["Check input safety"]
    )
    run_id: str = Field(
        description="ID of the task run to pair state updates to.",
        default="",
        examples=["847c6285-8fc9-4560-a83f-4e6285809254"],
    )
    state: Literal["new", "running", "complete"] | None = Field(
        description="Current state of given task instance.",
        default=None,
        examples=["running"],
    )
    result: Literal["success", "error"] | None = Field(
        description="Result of given task instance.",
        default=None,
        examples=["running"],
    )
    data: dict[str, Any] = Field(
        description="Additional data generated by the task.",
        default={},
    )

    def completed(self) -> bool:
        return self.state == "complete"

    def completed_with_error(self) -> bool:
        return self.state == "complete" and self.result == "error"
```

#### 逐段解释

**第 6-28 行：TaskData 类定义**

`TaskData` 用于表示任务的状态和数据。

- `name: str | None`：任务名称
- `run_id: str`：任务运行 ID
- `state: Literal["new", "running", "complete"] | None`：任务状态
  - `"new"`：新任务
  - `"running"`：运行中
  - `"complete"`：已完成
- `result: Literal["success", "error"] | None`：任务结果
  - `"success"`：成功
  - `"error"`：错误
- `data: dict[str, Any]`：任务产生的数据

**第 30-34 行：辅助方法**

- `completed()`：检查任务是否完成
- `completed_with_error()`：检查任务是否以错误完成

#### 关键点说明

- **状态机**：`state` 和 `result` 字段组合表示任务的状态
- **辅助方法的作用**：提供便捷的状态检查方法

## 4. 一次典型调用流程

### 4.1 调用场景

最常见的调用场景是：客户端发送 HTTP 请求到服务端，服务端接收 `UserInput`，处理后返回 `ChatMessage`。

### 4.2 调用流程图

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Service as service 模块
    participant Schema as schema 模块
    participant Agent as Agent 模块

    Client->>Service: HTTP POST /invoke<br/>{message: "Hello"}
    Service->>Schema: 接收 JSON 数据
    Schema->>Schema: UserInput 验证
    alt 验证失败
        Schema-->>Service: 抛出验证错误
        Service-->>Client: 返回 422 错误
    else 验证成功
        Schema-->>Service: 返回 UserInput 实例
        Service->>Agent: 调用 Agent
        Agent-->>Service: 返回 LangChain 消息
        Service->>Schema: 转换为 ChatMessage
        Schema-->>Service: 返回 ChatMessage 实例
        Service->>Service: 序列化为 JSON
        Service-->>Client: 返回 JSON 响应
    end
```

### 4.3 代码示例

**客户端发送请求：**

```python
import httpx
from schema import UserInput, ChatMessage
from schema.models import OpenAIModelName

# 创建请求数据
user_input = UserInput(
    message="What is the weather in Tokyo?",
    model=OpenAIModelName.GPT_5_NANO,
    thread_id="847c6285-8fc9-4560-a83f-4e6285809254"
)

# 发送 HTTP 请求
response = httpx.post(
    "http://localhost:8080/invoke",
    json=user_input.model_dump()  # 转换为字典
)

# 解析响应
chat_message = ChatMessage(**response.json())
print(chat_message.content)
```

**服务端接收请求：**

```python
from fastapi import FastAPI
from schema import UserInput, ChatMessage

app = FastAPI()

@app.post("/invoke")
async def invoke(user_input: UserInput) -> ChatMessage:
    # user_input 已经自动验证
    # 如果数据不符合要求，FastAPI 会自动返回 422 错误
    
    # 处理请求...
    # ...
    
    # 返回响应
    return ChatMessage(
        type="ai",
        content="The weather in Tokyo is sunny, 25°C."
    )
```

### 4.4 执行过程说明

1. **客户端发送请求**：
   - 客户端创建 `UserInput` 对象
   - 调用 `model_dump()` 转换为字典
   - 发送 HTTP POST 请求，JSON 格式

2. **服务端接收请求**：
   - FastAPI 自动解析 JSON 数据
   - 使用 `UserInput` 模型验证数据
   - 如果验证失败，自动返回 422 错误
   - 如果验证成功，创建 `UserInput` 实例

3. **服务端处理请求**：
   - 使用 `UserInput` 实例调用 Agent
   - Agent 返回 LangChain 消息对象

4. **服务端返回响应**：
   - 将 LangChain 消息转换为 `ChatMessage` 实例
   - FastAPI 自动将 `ChatMessage` 序列化为 JSON
   - 返回 HTTP 响应

## 5. 新手常见误解

### 误解1：BaseModel 和 TypedDict 可以互换使用

**错误理解**：`BaseModel` 和 `TypedDict` 功能相同，可以随意选择使用哪个。

**正确理解**：`BaseModel` 和 `TypedDict` 有不同的用途：
- `BaseModel`：运行时是对象，有验证功能，适合 API 数据模型
- `TypedDict`：运行时是字典，只有类型检查，适合与外部库交互（如 LangChain）

**为什么会误解**：两者都提供类型注解，看起来功能相似。

**正确用法**：
```python
# ✅ 正确：API 数据模型使用 BaseModel
class UserInput(BaseModel):
    message: str

# ✅ 正确：与外部库交互使用 TypedDict
class ToolCall(TypedDict):
    name: str
    args: dict[str, Any]

# ❌ 错误：不要混用
class BadExample(TypedDict):
    message: str
# 这样无法使用 Pydantic 的验证功能
```

### 误解2：枚举值可以直接作为字符串使用

**错误理解**：枚举值（如 `OpenAIModelName.GPT_5_NANO`）可以直接当作字符串使用。

**正确理解**：虽然 `StrEnum` 的值可以当作字符串使用（因为 `StrEnum` 继承自 `str`），但在类型检查时，枚举和字符串是不同的类型。应该使用枚举值，而不是字符串。

**为什么会误解**：`StrEnum` 的值可以比较和转换，让人以为可以直接使用字符串。

**正确用法**：
```python
from schema.models import OpenAIModelName

# ✅ 正确：使用枚举值
model = OpenAIModelName.GPT_5_NANO

# ⚠️ 可以但不推荐：直接使用字符串
model = "gpt-5-nano"  # 类型检查器会警告

# ✅ 正确：枚举值可以当作字符串使用
model_str = str(OpenAIModelName.GPT_5_NANO)  # "gpt-5-nano"
```

### 误解3：Field 函数只是用于文档

**错误理解**：`Field` 函数只是用于生成 API 文档，对代码功能没有影响。

**正确理解**：`Field` 函数除了用于文档，还可以：
- 设置默认值：`Field(default=...)`
- 设置验证规则：`Field(gt=0)`（大于 0）
- 设置序列化选项：`Field(exclude=True)`（序列化时排除）

**为什么会误解**：在这个模块中，`Field` 主要用于文档，但它的功能不止于此。

**正确用法**：
```python
from pydantic import Field, BaseModel

class Example(BaseModel):
    # 用于文档
    name: str = Field(description="Name", examples=["John"])
    
    # 用于默认值
    age: int = Field(default=18)
    
    # 用于验证
    score: float = Field(gt=0, le=100)  # 大于 0，小于等于 100
```

### 误解4：AllModelEnum 可以直接使用

**错误理解**：`AllModelEnum` 是一个枚举，可以直接使用 `AllModelEnum.GPT_5_NANO`。

**正确理解**：`AllModelEnum` 是类型别名，不是枚举。不能直接使用 `AllModelEnum.GPT_5_NANO`，需要使用具体的枚举类型，如 `OpenAIModelName.GPT_5_NANO`。

**为什么会误解**：名字看起来像枚举，但实际上只是类型别名。

**正确用法**：
```python
from schema.models import AllModelEnum, OpenAIModelName

# ❌ 错误：AllModelEnum 不是枚举
# model = AllModelEnum.GPT_5_NANO  # 会报错

# ✅ 正确：使用具体的枚举类型
model: AllModelEnum = OpenAIModelName.GPT_5_NANO

# ✅ 正确：类型注解可以使用 AllModelEnum
def get_model(model_name: AllModelEnum) -> ModelT:
    pass
```

## 6. 小结

### 本模块的核心价值

`schema` 模块定义了整个应用的数据结构，包括 API 请求/响应模型和业务数据模型。它使用 Pydantic 提供自动验证和序列化功能，确保数据的类型安全和格式正确。

### 关键要点回顾

- **统一数据定义**：所有数据结构都在一个地方定义，便于维护
- **自动验证**：Pydantic 自动验证数据格式，不符合要求的数据会被拒绝
- **类型安全**：使用类型注解和枚举，提供类型检查
- **文档生成**：Pydantic 模型可以自动生成 API 文档
- **枚举的作用**：使用枚举定义固定的常量值，避免拼写错误
- **类型别名**：使用类型别名简化复杂的类型注解

### 下一步学习建议

建议接下来学习 `memory` 模块。`memory` 模块使用 `core` 模块的配置（如 `DATABASE_TYPE`），并且它的数据模型可能会用到 `schema` 模块中定义的类型。同时，`memory` 模块是 Agent 系统的基础设施，理解它有助于理解 Agent 如何存储和读取记忆。

