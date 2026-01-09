# service 模块源码导读

## 1. 模块存在的原因

在 AI Agent 系统中，我们需要一个服务层来：
1. **接收用户请求**：通过 HTTP API 接收用户的请求
2. **调用 Agent**：将请求转发给对应的 Agent 处理
3. **返回响应**：将 Agent 的处理结果返回给用户
4. **管理生命周期**：在服务启动时初始化 Agent 和数据库，在关闭时清理资源

`service` 模块就承担了这个职责，它是连接用户和 Agent 的桥梁。

**为什么需要这个模块？**

想象一下，如果没有这个模块，会发生什么：
- 用户无法通过 HTTP 请求与 Agent 交互
- 每个 Agent 都需要自己处理 HTTP 协议，代码重复
- 无法统一管理服务的启动和关闭
- 无法提供流式响应、身份验证等高级功能

`service` 模块解决了这些问题：
1. **统一接口**：提供统一的 HTTP API，所有 Agent 都通过相同的接口调用
2. **请求处理**：统一处理请求解析、参数验证、错误处理
3. **响应格式化**：将 Agent 的响应转换为标准的 HTTP 响应格式
4. **流式支持**：支持流式响应，提供更好的用户体验
5. **生命周期管理**：统一管理服务的启动和关闭

根据 Phase 2 的源码地图，`service` 模块的职责是：
- HTTP API 服务：提供 FastAPI 路由，处理 HTTP 请求和响应
- 请求处理：解析用户输入，准备 Agent 执行所需的配置
- 响应生成：将 Agent 执行结果转换为 HTTP 响应格式
- 流式响应：处理流式请求，将 Agent 的流式输出转换为 SSE 格式
- 身份验证：验证 HTTP Bearer Token
- 生命周期管理：管理服务的启动和关闭，初始化数据库和 Agent

## 2. 核心概念（最少必要）

在理解这个模块的代码之前，我们需要了解几个核心概念：

### 概念A：FastAPI

FastAPI 是 Python 的 Web 框架，用于构建 HTTP API。它的特点是：
- **类型注解**：使用 Python 的类型注解自动生成 API 文档
- **自动验证**：使用 Pydantic 自动验证请求和响应数据
- **异步支持**：原生支持异步函数

### 概念B：路由（Route）

路由定义了 URL 路径和处理函数的映射关系。例如：
- `POST /invoke`：调用 Agent 的同步端点
- `POST /stream`：调用 Agent 的流式端点
- `GET /info`：获取服务信息

### 概念C：依赖注入（Dependency Injection）

FastAPI 的依赖注入机制允许在路由处理函数执行前执行某些逻辑。例如：
- **身份验证**：在路由处理前验证 Token
- **数据库连接**：在路由处理前获取数据库连接

### 概念D：SSE（Server-Sent Events）

SSE 是一种 HTTP 协议，允许服务器向客户端推送数据。它的特点是：
- **单向通信**：只能服务器向客户端推送
- **文本格式**：数据以文本格式传输
- **自动重连**：客户端自动处理连接断开和重连

### 概念E：异步生成器（Async Generator）

异步生成器是 Python 的异步编程特性，用于生成异步数据流。它的特点是：
- **逐步生成**：可以逐步生成数据，而不是一次性生成所有数据
- **内存友好**：不需要在内存中存储所有数据
- **适合流式**：非常适合流式响应

### 概念F：生命周期（Lifespan）

生命周期是 FastAPI 提供的机制，用于在服务启动和关闭时执行代码。它的作用是：
- **启动时**：初始化数据库、加载 Agent 等
- **关闭时**：清理资源、关闭连接等

## 3. 关键类/函数逐段讲解

### 3.1 verify_bearer 函数（身份验证）

#### 代码位置
```python
src/service/service.py:52-62
```

#### 完整代码
```python
def verify_bearer(
    http_auth: Annotated[
        HTTPAuthorizationCredentials | None,
        Depends(HTTPBearer(description="Please provide AUTH_SECRET api key.", auto_error=False)),
    ],
) -> None:
    if not settings.AUTH_SECRET:
        return
    auth_secret = settings.AUTH_SECRET.get_secret_value()
    if not http_auth or http_auth.credentials != auth_secret:
        raise HTTPException(status_code=status.HTTP_401_UNAUTHORIZED)
```

#### 逐段解释

**第 52-57 行：函数签名**

- `def verify_bearer(...)`：验证 Bearer Token 的函数
- `Annotated[..., Depends(...)]`：FastAPI 的依赖注入语法
  - `HTTPAuthorizationCredentials | None`：HTTP 认证凭证，可能为 `None`
  - `Depends(HTTPBearer(...))`：FastAPI 自动从请求头提取 Bearer Token
  - `auto_error=False`：如果 Token 不存在，不自动返回错误（由函数内部处理）

**第 58-59 行：检查是否配置了 AUTH_SECRET**

- `if not settings.AUTH_SECRET:`：如果没有配置 `AUTH_SECRET`
- `return`：直接返回，不进行验证（允许所有请求）

**第 60-62 行：验证 Token**

- `auth_secret = settings.AUTH_SECRET.get_secret_value()`：获取配置的密钥
- `if not http_auth or http_auth.credentials != auth_secret:`：如果 Token 不存在或不匹配
- `raise HTTPException(...)`：抛出 401 未授权错误

**为什么需要身份验证？**

在生产环境中，API 通常需要身份验证，防止未授权的访问。

#### 关键点说明

- **可选验证**：如果没有配置 `AUTH_SECRET`，不进行验证（适合开发环境）
- **依赖注入**：使用 FastAPI 的依赖注入机制，自动提取 Token
- **错误处理**：Token 不匹配时返回 401 错误

### 3.2 lifespan 函数（生命周期管理）

#### 代码位置
```python
src/service/service.py:65-99
```

#### 完整代码
```python
@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncGenerator[None, None]:
    """
    Configurable lifespan that initializes the appropriate database checkpointer, store,
    and agents with async loading - for example for starting up MCP clients.
    """
    try:
        # Initialize both checkpointer (for short-term memory) and store (for long-term memory)
        async with initialize_database() as saver, initialize_store() as store:
            # Set up both components
            if hasattr(saver, "setup"):
                await saver.setup()
            # Only setup store for Postgres as InMemoryStore doesn't need setup
            if hasattr(store, "setup"):
                await store.setup()

            # Configure agents with both memory components and async loading
            agents = get_all_agent_info()
            for a in agents:
                try:
                    await load_agent(a.key)
                    logger.info(f"Agent loaded: {a.key}")
                except Exception as e:
                    logger.error(f"Failed to load agent {a.key}: {e}")
                    # Continue with other agents rather than failing startup

                agent = get_agent(a.key)
                # Set checkpointer for thread-scoped memory (conversation history)
                agent.checkpointer = saver
                # Set store for long-term memory (cross-conversation knowledge)
                agent.store = store
            yield
    except Exception as e:
        logger.error(f"Error during database/store/agents initialization: {e}")
        raise
```

#### 逐段解释

**第 65-66 行：函数定义**

- `@asynccontextmanager`：异步上下文管理器装饰器
- `async def lifespan(app: FastAPI)`：生命周期函数，接收 FastAPI 应用实例

**第 73 行：初始化记忆系统**

- `async with initialize_database() as saver, initialize_store() as store:`：同时初始化 Checkpointer 和 Store
- 使用 `async with` 确保资源被正确释放

**第 75-79 行：设置记忆系统**

- `if hasattr(saver, "setup"):`：检查是否有 `setup` 方法
- `await saver.setup()`：初始化 Checkpointer（创建表等）
- `if hasattr(store, "setup"):`：检查 Store 是否有 `setup` 方法
- `await store.setup()`：初始化 Store

**第 82-95 行：加载和配置 Agent**

- `agents = get_all_agent_info()`：获取所有 Agent 信息
- `for a in agents:`：遍历所有 Agent
- `await load_agent(a.key)`：加载延迟加载的 Agent
- `agent = get_agent(a.key)`：获取 Agent 实例
- `agent.checkpointer = saver`：设置 Checkpointer
- `agent.store = store`：设置 Store

**第 96 行：yield**

- `yield`：服务运行期间，代码会停在这里
- 当服务关闭时，会继续执行后面的清理代码

**为什么需要生命周期管理？**

服务启动时需要初始化数据库和 Agent，关闭时需要清理资源。生命周期函数提供了统一的入口。

#### 关键点说明

- **资源管理**：使用 `async with` 确保资源被正确释放
- **错误隔离**：某个 Agent 加载失败不会影响其他 Agent
- **统一配置**：所有 Agent 共享同一个 Checkpointer 和 Store

### 3.3 _handle_input 函数（请求处理）

#### 代码位置
```python
src/service/service.py:118-172
```

#### 完整代码
```python
async def _handle_input(user_input: UserInput, agent: AgentGraph) -> tuple[dict[str, Any], UUID]:
    """
    Parse user input and handle any required interrupt resumption.
    Returns kwargs for agent invocation and the run_id.
    """
    run_id = uuid4()
    thread_id = user_input.thread_id or str(uuid4())
    user_id = user_input.user_id or str(uuid4())

    configurable = {"thread_id": thread_id, "user_id": user_id}
    if user_input.model is not None:
        configurable["model"] = user_input.model

    callbacks: list[Any] = []
    if settings.LANGFUSE_TRACING:
        # Initialize Langfuse CallbackHandler for Langchain (tracing)
        langfuse_handler = CallbackHandler()

        callbacks.append(langfuse_handler)

    if user_input.agent_config:
        # Check for reserved keys (including 'model' even if not in configurable)
        reserved_keys = {"thread_id", "user_id", "model"}
        if overlap := reserved_keys & user_input.agent_config.keys():
            raise HTTPException(
                status_code=422,
                detail=f"agent_config contains reserved keys: {overlap}",
            )
        configurable.update(user_input.agent_config)

    config = RunnableConfig(
        configurable=configurable,
        run_id=run_id,
        callbacks=callbacks,
    )

    # Check for interrupts that need to be resumed
    state = await agent.aget_state(config=config)
    interrupted_tasks = [
        task for task in state.tasks if hasattr(task, "interrupts") and task.interrupts
    ]

    input: Command | dict[str, Any]
    if interrupted_tasks:
        # assume user input is response to resume agent execution from interrupt
        input = Command(resume=user_input.message)
    else:
        input = {"messages": [HumanMessage(content=user_input.message)]}

    kwargs = {
        "input": input,
        "config": config,
    }

    return kwargs, run_id
```

#### 逐段解释

**第 118-122 行：函数签名**

- `async def _handle_input(...)`：处理用户输入的异步函数
- `user_input: UserInput`：用户输入数据
- `agent: AgentGraph`：Agent 实例
- `-> tuple[dict[str, Any], UUID]`：返回 Agent 调用参数和 run_id

**第 123-125 行：生成 ID**

- `run_id = uuid4()`：生成运行 ID（每次请求唯一）
- `thread_id = user_input.thread_id or str(uuid4())`：使用提供的 thread_id 或生成新的
- `user_id = user_input.user_id or str(uuid4())`：使用提供的 user_id 或生成新的

**第 127-129 行：构建配置**

- `configurable = {"thread_id": thread_id, "user_id": user_id}`：基础配置
- `if user_input.model is not None:`：如果指定了模型
- `configurable["model"] = user_input.model`：添加到配置

**第 131-136 行：添加回调**

- `if settings.LANGFUSE_TRACING:`：如果启用了 Langfuse 追踪
- `langfuse_handler = CallbackHandler()`：创建回调处理器
- `callbacks.append(langfuse_handler)`：添加到回调列表

**第 138-146 行：处理 agent_config**

- `if user_input.agent_config:`：如果有额外的 Agent 配置
- `reserved_keys = {"thread_id", "user_id", "model"}`：保留的配置键
- `if overlap := reserved_keys & user_input.agent_config.keys():`：检查是否有冲突
- `raise HTTPException(...)`：如果有冲突，抛出 422 错误
- `configurable.update(user_input.agent_config)`：合并配置

**第 148-152 行：创建 RunnableConfig**

- `RunnableConfig(...)`：创建 LangGraph 的配置对象
  - `configurable`：可配置的参数
  - `run_id`：运行 ID
  - `callbacks`：回调列表

**第 154-158 行：检查中断**

- `state = await agent.aget_state(config=config)`：获取 Agent 的当前状态
- `interrupted_tasks = [...]`：找出所有中断的任务

**第 160-165 行：构建输入**

- `if interrupted_tasks:`：如果有中断的任务
- `input = Command(resume=user_input.message)`：使用 Command 恢复中断
- `else:`：如果没有中断
- `input = {"messages": [HumanMessage(content=user_input.message)]}`：创建新的消息

**第 167-171 行：返回参数**

- `kwargs = {"input": input, "config": config}`：构建调用参数
- `return kwargs, run_id`：返回参数和 run_id

**为什么需要这个函数？**

这个函数统一处理请求解析、配置构建、中断检查等逻辑，避免在每个路由处理函数中重复代码。

#### 关键点说明

- **ID 生成**：自动生成 run_id、thread_id、user_id
- **中断处理**：自动检测并处理中断恢复
- **配置合并**：合并用户配置和系统配置
- **错误检查**：检查配置冲突

### 3.4 invoke 端点（同步调用）

#### 代码位置
```python
src/service/service.py:175-213
```

#### 完整代码
```python
@router.post("/{agent_id}/invoke", operation_id="invoke_with_agent_id")
@router.post("/invoke")
async def invoke(user_input: UserInput, agent_id: str = DEFAULT_AGENT) -> ChatMessage:
    """
    Invoke an agent with user input to retrieve a final response.

    If agent_id is not provided, the default agent will be used.
    Use thread_id to persist and continue a multi-turn conversation. run_id kwarg
    is also attached to messages for recording feedback.
    Use user_id to persist and continue a conversation across multiple threads.
    """
    # NOTE: Currently this only returns the last message or interrupt.
    # In the case of an agent outputting multiple AIMessages (such as the background step
    # in interrupt-agent, or a tool step in research-assistant), it's omitted. Arguably,
    # you'd want to include it. You could update the API to return a list of ChatMessages
    # in that case.
    agent: AgentGraph = get_agent(agent_id)
    kwargs, run_id = await _handle_input(user_input, agent)

    try:
        response_events: list[tuple[str, Any]] = await agent.ainvoke(**kwargs, stream_mode=["updates", "values"])  # type: ignore # fmt: skip
        response_type, response = response_events[-1]
        if response_type == "values":
            # Normal response, the agent completed successfully
            output = langchain_to_chat_message(response["messages"][-1])
        elif response_type == "updates" and "__interrupt__" in response:
            # The last thing to occur was an interrupt
            # Return the value of the first interrupt as an AIMessage
            output = langchain_to_chat_message(
                AIMessage(content=response["__interrupt__"][0].value)
            )
        else:
            raise ValueError(f"Unexpected response type: {response_type}")

        output.run_id = str(run_id)
        return output
    except Exception as e:
        logger.error(f"An exception occurred: {e}")
        raise HTTPException(status_code=500, detail="Unexpected error")
```

#### 逐段解释

**第 175-177 行：路由定义**

- `@router.post("/{agent_id}/invoke", ...)`：支持指定 Agent ID 的路由
- `@router.post("/invoke")`：默认路由（使用默认 Agent）
- `async def invoke(...)`：异步处理函数
- `agent_id: str = DEFAULT_AGENT`：Agent ID 参数，默认为默认 Agent

**第 191-192 行：获取 Agent 和处理输入**

- `agent = get_agent(agent_id)`：获取 Agent 实例
- `kwargs, run_id = await _handle_input(user_input, agent)`：处理输入，获取调用参数

**第 195 行：调用 Agent**

- `await agent.ainvoke(**kwargs, stream_mode=["updates", "values"])`：调用 Agent
  - `stream_mode=["updates", "values"]`：同时获取更新和最终值
  - 返回事件列表，最后一个事件是最终结果

**第 196-207 行：处理响应**

- `response_type, response = response_events[-1]`：获取最后一个事件
- `if response_type == "values":`：如果是正常完成
  - `output = langchain_to_chat_message(response["messages"][-1])`：转换最后一条消息
- `elif response_type == "updates" and "__interrupt__" in response:`：如果是中断
  - `output = langchain_to_chat_message(AIMessage(content=response["__interrupt__"][0].value))`：转换中断消息

**第 209-210 行：返回响应**

- `output.run_id = str(run_id)`：设置 run_id
- `return output`：返回响应

**第 211-213 行：错误处理**

- `except Exception as e:`：捕获所有异常
- `logger.error(...)`：记录错误
- `raise HTTPException(...)`：返回 500 错误

**为什么需要两个路由？**

- `/{agent_id}/invoke`：允许指定 Agent ID
- `/invoke`：使用默认 Agent，简化调用

#### 关键点说明

- **同步调用**：等待 Agent 执行完成后返回结果
- **中断处理**：自动检测并处理中断
- **错误处理**：捕获异常并返回友好的错误信息

### 3.5 message_generator 函数（流式响应生成器）

#### 代码位置
```python
src/service/service.py:216-326
```

#### 完整代码
```python
async def message_generator(
    user_input: StreamInput, agent_id: str = DEFAULT_AGENT
) -> AsyncGenerator[str, None]:
    """
    Generate a stream of messages from the agent.

    This is the workhorse method for the /stream endpoint.
    """
    agent: AgentGraph = get_agent(agent_id)
    kwargs, run_id = await _handle_input(user_input, agent)

    try:
        # Process streamed events from the graph and yield messages over the SSE stream.
        async for stream_event in agent.astream(
            **kwargs, stream_mode=["updates", "messages", "custom"], subgraphs=True
        ):
            if not isinstance(stream_event, tuple):
                continue
            # Handle different stream event structures based on subgraphs
            if len(stream_event) == 3:
                # With subgraphs=True: (node_path, stream_mode, event)
                _, stream_mode, event = stream_event
            else:
                # Without subgraphs: (stream_mode, event)
                stream_mode, event = stream_event
            new_messages = []
            if stream_mode == "updates":
                for node, updates in event.items():
                    # A simple approach to handle agent interrupts.
                    # In a more sophisticated implementation, we could add
                    # some structured ChatMessage type to return the interrupt value.
                    if node == "__interrupt__":
                        interrupt: Interrupt
                        for interrupt in updates:
                            new_messages.append(AIMessage(content=interrupt.value))
                        continue
                    updates = updates or {}
                    update_messages = updates.get("messages", [])
                    # special cases for using langgraph-supervisor library
                    if "supervisor" in node or "sub-agent" in node:
                        # the only tools that come from the actual agent are the handoff and handback tools
                        if isinstance(update_messages[-1], ToolMessage):
                            if "sub-agent" in node and len(update_messages) > 1:
                                # If this is a sub-agent, we want to keep the last 2 messages - the handback tool, and it's result
                                update_messages = update_messages[-2:]
                            else:
                                # If this is a supervisor, we want to keep the last message only - the handoff result. The tool comes from the 'agent' node.
                                update_messages = [update_messages[-1]]
                        else:
                            update_messages = []
                    new_messages.extend(update_messages)

            if stream_mode == "custom":
                new_messages = [event]

            # LangGraph streaming may emit tuples: (field_name, field_value)
            # e.g. ('content', <str>), ('tool_calls', [ToolCall,...]), ('additional_kwargs', {...}), etc.
            # We accumulate only supported fields into `parts` and skip unsupported metadata.
            # More info at: https://langchain-ai.github.io/langgraph/cloud/how-tos/stream_messages/
            processed_messages = []
            current_message: dict[str, Any] = {}
            for message in new_messages:
                if isinstance(message, tuple):
                    key, value = message
                    # Store parts in temporary dict
                    current_message[key] = value
                else:
                    # Add complete message if we have one in progress
                    if current_message:
                        processed_messages.append(_create_ai_message(current_message))
                        current_message = {}
                    processed_messages.append(message)

            # Add any remaining message parts
            if current_message:
                processed_messages.append(_create_ai_message(current_message))

            for message in processed_messages:
                try:
                    chat_message = langchain_to_chat_message(message)
                    chat_message.run_id = str(run_id)
                except Exception as e:
                    logger.error(f"Error parsing message: {e}")
                    yield f"data: {json.dumps({'type': 'error', 'content': 'Unexpected error'})}\n\n"
                    continue
                # LangGraph re-sends the input message, which feels weird, so drop it
                if chat_message.type == "human" and chat_message.content == user_input.message:
                    continue
                yield f"data: {json.dumps({'type': 'message', 'content': chat_message.model_dump()})}\n\n"

            if stream_mode == "messages":
                if not user_input.stream_tokens:
                    continue
                msg, metadata = event
                if "skip_stream" in metadata.get("tags", []):
                    continue
                # For some reason, astream("messages") causes non-LLM nodes to send extra messages.
                # Drop them.
                if not isinstance(msg, AIMessageChunk):
                    continue
                content = remove_tool_calls(msg.content)
                if content:
                    # Empty content in the context of OpenAI usually means
                    # that the model is asking for a tool to be invoked.
                    # So we only print non-empty content.
                    yield f"data: {json.dumps({'type': 'token', 'content': convert_message_content_to_string(content)})}\n\n"
    except Exception as e:
        logger.error(f"Error in message generator: {e}")
        yield f"data: {json.dumps({'type': 'error', 'content': 'Internal server error'})}\n\n"
    finally:
        yield "data: [DONE]\n\n"
```

#### 逐段解释

**第 216-223 行：函数定义**

- `async def message_generator(...)`：异步生成器函数
- `-> AsyncGenerator[str, None]`：返回异步生成器，生成字符串（SSE 格式）

**第 224-225 行：获取 Agent 和处理输入**

- `agent = get_agent(agent_id)`：获取 Agent
- `kwargs, run_id = await _handle_input(user_input, agent)`：处理输入

**第 229-240 行：流式处理**

- `async for stream_event in agent.astream(...)`：遍历流式事件
  - `stream_mode=["updates", "messages", "custom"]`：监听三种事件类型
  - `subgraphs=True`：支持子图
- `if len(stream_event) == 3:`：处理子图事件格式
- `stream_mode, event = stream_event`：提取事件类型和数据

**第 241-266 行：处理 updates 事件**

- `if stream_mode == "updates":`：处理更新事件
- `if node == "__interrupt__":`：处理中断事件
- `update_messages = updates.get("messages", [])`：提取消息更新
- 特殊处理 supervisor 和 sub-agent 的消息

**第 268-269 行：处理 custom 事件**

- `if stream_mode == "custom":`：处理自定义事件

**第 271-291 行：处理消息部分**

- LangGraph 可能发送消息的部分（如 `('content', '...')`）
- 需要将这些部分组合成完整的消息

**第 293-304 行：转换和发送消息**

- `chat_message = langchain_to_chat_message(message)`：转换为 ChatMessage
- `yield f"data: {json.dumps(...)}\n\n"`：发送 SSE 格式的数据

**第 306-321 行：处理 Token 流**

- `if stream_mode == "messages":`：处理消息流（Token 级别）
- `if not user_input.stream_tokens:`：如果不需要 Token 流，跳过
- `if not isinstance(msg, AIMessageChunk):`：只处理 AI 消息块
- `yield f"data: {json.dumps({'type': 'token', 'content': ...})}\n\n"`：发送 Token

**第 322-326 行：错误处理和结束标记**

- `except Exception as e:`：捕获异常
- `yield f"data: {json.dumps({'type': 'error', ...})}\n\n"`：发送错误
- `finally: yield "data: [DONE]\n\n"`：发送结束标记

**为什么需要流式响应？**

流式响应可以提供更好的用户体验：
1. **实时反馈**：用户可以立即看到 Agent 的回复
2. **打字机效果**：逐字显示，更像真人对话
3. **降低延迟**：不需要等待完整回复

#### 关键点说明

- **异步生成器**：使用 `async for` 和 `yield` 实现流式输出
- **SSE 格式**：数据格式为 `data: {json}\n\n`
- **多种事件类型**：处理 updates、messages、custom 三种事件
- **错误处理**：捕获异常并发送错误消息

### 3.6 stream 端点（流式调用）

#### 代码位置
```python
src/service/service.py:350-371
```

#### 完整代码
```python
@router.post(
    "/{agent_id}/stream",
    response_class=StreamingResponse,
    responses=_sse_response_example(),
    operation_id="stream_with_agent_id",
)
@router.post("/stream", response_class=StreamingResponse, responses=_sse_response_example())
async def stream(user_input: StreamInput, agent_id: str = DEFAULT_AGENT) -> StreamingResponse:
    """
    Stream an agent's response to a user input, including intermediate messages and tokens.

    If agent_id is not provided, the default agent will be used.
    Use thread_id to persist and continue a multi-turn conversation. run_id kwarg
    is also attached to all messages for recording feedback.
    Use user_id to persist and continue a conversation across multiple threads.

    Set `stream_tokens=false` to return intermediate messages but not token-by-token.
    """
    return StreamingResponse(
        message_generator(user_input, agent_id),
        media_type="text/event-stream",
    )
```

#### 逐段解释

**第 350-356 行：路由定义**

- `@router.post("/{agent_id}/stream", ...)`：支持指定 Agent ID 的路由
- `@router.post("/stream", ...)`：默认路由
- `response_class=StreamingResponse`：使用流式响应类
- `responses=_sse_response_example()`：提供响应示例（用于 API 文档）

**第 357-367 行：处理函数**

- `async def stream(...)`：异步处理函数
- `user_input: StreamInput`：流式输入（包含 `stream_tokens` 参数）
- `return StreamingResponse(...)`：返回流式响应
  - `message_generator(user_input, agent_id)`：使用消息生成器
  - `media_type="text/event-stream"`：设置媒体类型为 SSE

**为什么需要流式端点？**

流式端点可以提供更好的用户体验，特别是对于需要较长时间处理的请求。

#### 关键点说明

- **StreamingResponse**：FastAPI 提供的流式响应类
- **SSE 媒体类型**：`text/event-stream` 是 SSE 的标准媒体类型

### 3.7 info 端点（服务信息）

#### 代码位置
```python
src/service/service.py:106-115
```

#### 完整代码
```python
@router.get("/info")
async def info() -> ServiceMetadata:
    models = list(settings.AVAILABLE_MODELS)
    models.sort()
    return ServiceMetadata(
        agents=get_all_agent_info(),
        models=models,
        default_agent=DEFAULT_AGENT,
        default_model=settings.DEFAULT_MODEL,
    )
```

#### 逐段解释

**第 106-115 行：info 端点**

- `@router.get("/info")`：GET 请求，获取服务信息
- `async def info() -> ServiceMetadata`：返回服务元数据
- `models = list(settings.AVAILABLE_MODELS)`：获取可用模型列表
- `models.sort()`：排序
- `return ServiceMetadata(...)`：返回服务元数据
  - `agents`：可用 Agent 列表
  - `models`：可用模型列表
  - `default_agent`：默认 Agent
  - `default_model`：默认模型

**为什么需要这个端点？**

客户端可以通过这个端点查询服务支持哪些 Agent 和模型，实现服务发现。

#### 关键点说明

- **服务发现**：允许客户端动态查询可用的 Agent 和模型
- **元数据**：提供服务的元信息

### 3.8 langchain_to_chat_message 函数（消息转换）

#### 代码位置
```python
src/service/utils.py:27-64
```

#### 完整代码
```python
def langchain_to_chat_message(message: BaseMessage) -> ChatMessage:
    """Create a ChatMessage from a LangChain message."""
    match message:
        case HumanMessage():
            human_message = ChatMessage(
                type="human",
                content=convert_message_content_to_string(message.content),
            )
            return human_message
        case AIMessage():
            ai_message = ChatMessage(
                type="ai",
                content=convert_message_content_to_string(message.content),
            )
            if message.tool_calls:
                ai_message.tool_calls = message.tool_calls
            if message.response_metadata:
                ai_message.response_metadata = message.response_metadata
            return ai_message
        case ToolMessage():
            tool_message = ChatMessage(
                type="tool",
                content=convert_message_content_to_string(message.content),
                tool_call_id=message.tool_call_id,
            )
            return tool_message
        case LangchainChatMessage():
            if message.role == "custom":
                custom_message = ChatMessage(
                    type="custom",
                    content="",
                    custom_data=message.content[0],
                )
                return custom_message
            else:
                raise ValueError(f"Unsupported chat message role: {message.role}")
        case _:
            raise ValueError(f"Unsupported message type: {message.__class__.__name__}")
```

#### 逐段解释

**第 27-64 行：langchain_to_chat_message 函数**

这个函数将 LangChain 的消息对象转换为 API 的 `ChatMessage` 格式。

**第 29-35 行：处理 HumanMessage**

- `case HumanMessage():`：匹配用户消息
- `ChatMessage(type="human", ...)`：创建 ChatMessage 对象

**第 36-45 行：处理 AIMessage**

- `case AIMessage():`：匹配 AI 消息
- `if message.tool_calls:`：如果有工具调用，添加到 ChatMessage
- `if message.response_metadata:`：如果有响应元数据，添加到 ChatMessage

**第 46-52 行：处理 ToolMessage**

- `case ToolMessage():`：匹配工具消息
- `tool_call_id=message.tool_call_id`：设置工具调用 ID

**第 53-60 行：处理自定义消息**

- `case LangchainChatMessage():`：匹配自定义消息
- `if message.role == "custom":`：如果是自定义角色
- `custom_data=message.content[0]`：提取自定义数据

**第 61-64 行：错误处理**

- `case _:`：匹配其他类型
- `raise ValueError(...)`：抛出错误

**为什么需要消息转换？**

LangChain 的消息对象和 API 的 `ChatMessage` 格式不同，需要转换。

#### 关键点说明

- **类型匹配**：使用 `match-case` 语句匹配不同的消息类型
- **数据提取**：从 LangChain 消息中提取需要的数据
- **格式统一**：转换为统一的 API 格式

## 4. 一次典型调用流程

### 4.1 调用场景

最常见的调用场景是：用户通过 HTTP 请求调用 Agent，服务处理请求并返回响应。

### 4.2 调用流程图（同步调用）

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Service as service 模块
    participant Auth as verify_bearer
    participant Handler as _handle_input
    participant Agent as Agent 模块
    participant Utils as service.utils

    Client->>Service: HTTP POST /invoke<br/>{message: "Hello"}
    Service->>Auth: 验证 Bearer Token
    alt Token 无效
        Auth-->>Client: 返回 401 错误
    else Token 有效
        Auth->>Service: 继续处理
        Service->>Handler: _handle_input(user_input, agent)
        Handler->>Handler: 生成 run_id, thread_id, user_id
        Handler->>Handler: 构建 RunnableConfig
        Handler->>Agent: 检查中断状态
        Agent-->>Handler: 返回状态
        Handler-->>Service: 返回 kwargs, run_id
        Service->>Agent: agent.ainvoke(**kwargs)
        Agent-->>Service: 返回响应事件
        Service->>Utils: langchain_to_chat_message()
        Utils-->>Service: 返回 ChatMessage
        Service-->>Client: 返回 JSON 响应
    end
```

### 4.3 代码示例

**同步调用：**

```python
import httpx
from schema import UserInput

# 创建客户端
client = httpx.AsyncClient(base_url="http://localhost:8080")

# 发送请求
response = await client.post(
    "/invoke",
    json=UserInput(
        message="What is the weather in Tokyo?",
        thread_id="user-123"
    ).model_dump()
)

# 解析响应
chat_message = response.json()
print(chat_message["content"])
```

**流式调用：**

```python
import httpx
from schema import StreamInput

# 创建客户端
client = httpx.AsyncClient(base_url="http://localhost:8080")

# 发送流式请求
async with client.stream(
    "POST",
    "/stream",
    json=StreamInput(
        message="Tell me a story",
        stream_tokens=True
    ).model_dump()
) as response:
    async for line in response.aiter_lines():
        if line.startswith("data: "):
            data = json.loads(line[6:])
            if data["type"] == "token":
                print(data["content"], end="", flush=True)
            elif data["type"] == "message":
                print(f"\n[Message] {data['content']['content']}")
            elif data == "[DONE]":
                break
```

### 4.4 执行过程说明

1. **接收请求**：
   - FastAPI 接收 HTTP 请求
   - 自动解析 JSON 数据为 `UserInput` 对象
   - 验证数据格式（Pydantic 自动验证）

2. **身份验证**：
   - 如果配置了 `AUTH_SECRET`，验证 Bearer Token
   - Token 无效则返回 401 错误

3. **处理输入**：
   - 调用 `_handle_input()` 处理输入
   - 生成 run_id、thread_id、user_id
   - 构建 RunnableConfig
   - 检查是否有中断需要恢复

4. **调用 Agent**：
   - 调用 `agent.ainvoke()` 执行 Agent
   - Agent 返回响应事件

5. **转换响应**：
   - 将 LangChain 消息转换为 `ChatMessage`
   - 设置 run_id

6. **返回响应**：
   - 将 `ChatMessage` 序列化为 JSON
   - 返回 HTTP 响应

## 5. 新手常见误解

### 误解1：invoke 和 stream 端点的功能相同

**错误理解**：`/invoke` 和 `/stream` 端点功能相同，只是返回方式不同。

**正确理解**：虽然两者都调用 Agent，但：
- `/invoke`：同步调用，等待完整结果后返回
- `/stream`：流式调用，可以返回中间消息和 Token

**为什么会误解**：两者都调用同一个 Agent，容易混淆。

**正确理解**：
```python
# /invoke：只返回最终结果
response = await client.post("/invoke", json=...)
# 需要等待 Agent 完全执行完成

# /stream：可以返回中间过程
async for event in stream("/stream", json=...):
    # 可以实时看到 Agent 的执行过程
    print(event)
```

### 误解2：thread_id 和 user_id 的作用相同

**错误理解**：`thread_id` 和 `user_id` 都是用于标识用户的，可以互换使用。

**正确理解**：
- **thread_id**：用于多轮对话，同一个 `thread_id` 的对话会共享历史
- **user_id**：用于跨线程的记忆，同一个 `user_id` 的不同 `thread_id` 可以共享长期记忆

**为什么会误解**：两者都用于标识，容易混淆。

**正确理解**：
```python
# thread_id：用于单次对话
thread_1 = "conversation-1"
# 这个对话有独立的历史

# user_id：用于跨对话记忆
user_1 = "user-123"
thread_1 = "conversation-1"  # user_1 的对话 1
thread_2 = "conversation-2"  # user_1 的对话 2
# thread_1 和 thread_2 可以共享长期记忆（通过 Store）
```

### 误解3：SSE 流式响应会阻塞服务

**错误理解**：使用流式响应时，服务会阻塞，无法处理其他请求。

**正确理解**：流式响应使用异步生成器，不会阻塞服务。服务可以同时处理多个流式请求。

**为什么会误解**：可能认为流式响应需要保持连接，会阻塞。

**正确理解**：
```python
# 流式响应使用异步生成器
async def message_generator(...):
    async for event in agent.astream(...):
        yield f"data: {event}\n\n"
    # 不会阻塞，其他请求可以正常处理
```

### 误解4：所有错误都会返回 500

**错误理解**：服务遇到任何错误都会返回 500 内部服务器错误。

**正确理解**：不同的错误应该返回不同的状态码：
- **400**：请求格式错误
- **401**：未授权
- **422**：数据验证失败
- **500**：服务器内部错误

**为什么会误解**：看到代码中有 `raise HTTPException(status_code=500, ...)`，可能以为所有错误都是 500。

**实际情况**：
- 身份验证失败：返回 401
- 数据验证失败：返回 422（Pydantic 自动处理）
- 配置冲突：返回 422
- 服务器错误：返回 500

## 6. 小结

### 本模块的核心价值

`service` 模块是连接用户和 Agent 的桥梁，它提供了统一的 HTTP API，处理请求解析、响应格式化、流式输出等功能。它隐藏了 Agent 的复杂性，为用户提供了简单易用的接口。

### 关键要点回顾

- **统一接口**：所有 Agent 都通过相同的 HTTP API 调用
- **请求处理**：统一处理请求解析、参数验证、配置构建
- **响应格式化**：将 Agent 的响应转换为标准的 HTTP 响应
- **流式支持**：支持 SSE 流式响应，提供更好的用户体验
- **生命周期管理**：统一管理服务的启动和关闭
- **身份验证**：可选的 Bearer Token 验证
- **错误处理**：统一的错误处理和响应

### 下一步学习建议

建议接下来学习 `client` 和 `voice` 模块。`client` 模块展示了如何调用 `service` 模块提供的 API，`voice` 模块提供了语音功能，它们都是服务的使用者。理解这些模块有助于理解整个系统的完整流程。

