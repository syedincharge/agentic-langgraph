# Agentic LangGraph

Hands-on notebooks working through [LangGraph](https://langchain-ai.github.io/langgraph/)
fundamentals: building a chatbot graph, binding tools, persisting conversation
state with a checkpointer, streaming, and human-in-the-loop interrupts.

Built on LangGraph 1.x + LangChain 1.x, with Groq as the model provider and
Tavily for web search.

## Contents

| Notebook | Topics |
| --- | --- |
| `1-BasicChatbot/1-basicchatbot.ipynb` | `StateGraph` and `add_messages` state, tool binding with `ToolNode` / `tools_condition`, memory via `InMemorySaver`, `stream()` / `astream()` / `astream_events()`, human-in-the-loop with `interrupt()` and `Command(resume=...)` |

## Setup

This project uses [uv](https://docs.astral.sh/uv/) and requires Python 3.14+.

```bash
git clone https://github.com/syedincharge/agentic-langgraph.git
cd agentic-langgraph
uv sync
```

### API keys

Copy the example env file and fill in your own keys:

```bash
cp .env.example 1-BasicChatbot/.env
```

| Variable | Where to get it |
| --- | --- |
| `GROQ_API_KEY` | https://console.groq.com/keys |
| `TAVILY_API_KEY` | https://app.tavily.com |

`.env` files are gitignored — never commit real keys.

### Running

```bash
uv run jupyter lab
```

Then open the notebook and select the project's virtual environment as the kernel.

## Notes

- A checkpointer is required for both conversation memory and `interrupt()`.
  Every `invoke` / `stream` call then needs a `thread_id`:
  `config = {"configurable": {"thread_id": "1"}}`.
- `InMemorySaver` only persists for the life of the process. For durable state,
  use `SqliteSaver` (`langgraph-checkpoint-sqlite`) or a Postgres checkpointer.
