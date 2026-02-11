# Budget-Aware Agentic Runtime – Design Notes

---

## 1. Build vs. Extend: Architectural Decision

### Problem
The first major decision was whether to:
- Build an agentic runtime completely from scratch, or  
- Extend an existing framework (e.g., LangChain) to support budget constraints.

### Decision
Extend LangChain rather than building from scratch.

### Rationale
- We require full-fledged agentic tooling (tools, middleware, model routing, etc.).
- LangChain already provides agent abstractions and middleware capabilities.
- Extending an existing ecosystem reduces engineering overhead.
- Allows us to focus specifically on budget-awareness and runtime control logic.

---

## 2. Halting Midway via Streaming

### Problem
To enforce token budgets strictly, we need a way to stop execution *mid-generation*.

### Solution
Use **streaming responses**.

### How It Works
- Stream the model output token-by-token.
- Continuously track token usage.
- If usage crosses a predefined budget:
  - Halt generation immediately.
  - Forward partial output to a summarization agent (preferably a local or smaller model).

### Benefits
- Enables hard-stop enforcement.
- Prevents runaway token usage.
- Allows graceful degradation via summarization.

---

## 3. Agent Creation in LangChain

### Basic Agent Setup

```python
from langchain.agents import create_agent

agent = create_agent("openai:gpt-5", tools=tools)
```

## 4. Summarization Middleware

LangChain provides built-in summarization middleware.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware

agent = create_agent(
    model="gpt-4.1",
    tools=[your_weather_tool, your_calculator_tool],
    middleware=[
        SummarizationMiddleware(
            model="gpt-4.1-mini",
            trigger=("tokens", 4000),
            keep=("messages", 20),
        ),
    ],
)

```

### Behavior
1. Triggers summarization once 4000 tokens are reached.
2. Keeps only the last 20 messages in memory.
3. Uses a smaller model (gpt-4.1-mini) for cost efficiency.

### Relevance
1. Built-in mechanism for token control.
2. Can serve as foundation for budget enforcement.

## 5. Dynamic Model selection

### Concept
- Dynamic models are selected at runtime based on:
- Current state
- Conversation complexity
- Cost considerations

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call, ModelRequest, ModelResponse

basic_model = ChatOpenAI(model="gpt-4.1-mini")
advanced_model = ChatOpenAI(model="gpt-4.1")

@wrap_model_call
def dynamic_model_selection(request: ModelRequest, handler) -> ModelResponse:
    """Choose model based on conversation complexity."""
    message_count = len(request.state["messages"])

    if message_count > 10:
        model = advanced_model
    else:
        model = basic_model

    return handler(request.override(model=model))

agent = create_agent(
    model=basic_model,
    tools=tools,
    middleware=[dynamic_model_selection]
)

```

## 5. Custom Middleware for Budget Awareness

LangChain allows building custom middleware.

### Two Types of Middleware Hooks

#### 1. Node-Style Hooks
Run sequentially at specific execution points.
Best used for:
- Logging
- Validation
- State updates
- Budget accounting

#### 2. Wrap-Style Hooks
ntercept execution.

Control when the handler is called.
Best used for:
- Retries
- Caching
- Response transformation
- Hard budget enforcement
- Model switching

### Application to Budget Enforcement
Custom middleware can:
- Track token usage
- Track tool invocation counts
- Track cost accumulation
- Halt execution when thresholds are crossed
- Route partial outputs to summarization agents
- Dynamically downgrade models when budget shrinks











