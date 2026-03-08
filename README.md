# 🔍 Web Research Agent using the ReAct Pattern

A fully autonomous AI research agent built from scratch using the **ReAct (Reasoning + Acting)** pattern. Given any research topic, the agent plans its research, searches the web, and compiles a structured report — all without human intervention.

> **Live RAG App:** [ndpawar81-contextual-rag-app.streamlit.app](https://ndpawar81-contextual-rag-app.streamlit.app/)  
> **GitHub Portfolio:** [github.com/ndpawar81](https://github.com/ndpawar81)

---

## 🤖 What It Does

Give the agent a topic like *"Climate Change"* and it will autonomously:

1. **Plan** — use GPT-4o to generate 5 well-structured research questions
2. **Act** — search the web for each question using the Tavily search API
3. **Synthesize** — compile all findings into a structured research report with Introduction, Findings, and Conclusion

No manual prompting between steps. The agent reasons, acts, observes, and loops until the report is complete.

---

## 🏗️ Architecture

```
User Topic
    ↓
┌─────────────────────────────────────────┐
│           ResearchReactAgent            │
│                                         │
│  <thought>  reason about next step      │
│      ↓                                  │
│  <tool_call>  call the right tool       │
│      ↓                                  │
│  <observation>  receive tool result     │
│      ↓                                  │
│  repeat until <response> produced       │
└─────────────────────────────────────────┘
    ↓
Final Research Report
```

### Design Patterns Used

| Pattern | Implementation |
|---|---|
| **Planning Pattern** | LLM generates research questions before any searching begins |
| **Tool Use Pattern** | Tools defined with `@tool` decorator, signatures injected into system prompt |
| **ReAct Loop** | Thought → Tool Call → Observation → repeat |

---

## 🛠️ Tools

| Tool | Purpose |
|---|---|
| `generate_questions(topic)` | GPT-4o generates 5 research questions covering different aspects of the topic |
| `search_web(question)` | Tavily API searches the web and returns clean title + content for each result |
| `compile_report(topic, research_data)` | GPT-4o synthesizes all search results into a structured research report |

---

## 🔄 How the ReAct Loop Works

The agent operates entirely through XML-tagged responses:

```
<thought> I need to generate research questions first </thought>
<tool_call> {"name": "generate_questions", "arguments": {"topic": "..."}, "id": 1} </tool_call>
<observation> {1: {"Question1": "...", "Question2": "...", ...}} </observation>

<thought> Now I need to search the web for each question </thought>
<tool_call> {"name": "search_web", "arguments": {"question": "..."}, "id": 2} </tool_call>
<observation> {2: [{"title": "...", "content": "..."}]} </observation>

... repeats for each question ...

<thought> I have all results. Time to compile the report. </thought>
<tool_call> {"name": "compile_report", "arguments": {"topic": "...", "research_data": [...]}, "id": 7} </tool_call>

<response> Final research report here </response>
```

The LLM never directly calls Python functions — it returns structured JSON describing which tool to call. The agent parses that JSON, validates arguments, executes the tool, and feeds the result back into the conversation.

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install openai tavily-python colorama
```

### API Keys

You will need:
- **OpenAI API key** — [platform.openai.com](https://platform.openai.com)
- **Tavily API key** — [tavily.com](https://tavily.com) (free tier: 1000 searches/month)

### Setup

In Cell 1 of the notebook, replace the placeholders with your keys:

```python
os.environ['OPEN_AI_KEYS']    = "your-openai-api-key-here"
os.environ['TAVILY_API_KEYS'] = "your-tavily-api-key-here"
```

### Run

Open `ResearchAgent_Documented.ipynb` in Jupyter and run all cells. Then in the final cell:

```python
agent = ResearchReactAgent(tools=[generate_questions, search_web, compile_report])
result = agent.run(user_msg="I would like to know about climate change.")
print(result)
```

---

## 📁 Project Structure

```
react-research-agent/
│
├── ResearchAgent_Documented.ipynb   ← Main notebook with full documentation
└── README.md                        ← This file
```

---

## 🧠 Key Concepts Demonstrated

- **ReAct Pattern** — agent reasons before every action, not just reactive
- **Tool Decorator** — `@tool` automatically extracts function signatures for the system prompt
- **Prompt Engineering** — system prompt with example session teaches LLM the exact output format
- **Chat History Management** — fixed-length history prevents context window overflow
- **Defensive JSON Parsing** — handles LLM markdown code fences gracefully
- **Argument Validation** — type-checks LLM-returned arguments before execution
- **Monotonic Tool IDs** — links each tool call to its observation result

---

## 🔧 Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Core language |
| OpenAI GPT-4o | LLM for planning, reasoning, and report compilation |
| Tavily | Web search API built for AI agents |
| colorama | Colored console output for agent loop debugging |

---

## 📊 Sample Output

**Input:** `"I would like to know about climate change."`

**Agent flow:**
```
🟣 Thought: I need to generate research questions about climate change
🟢 Using Tool: generate_questions
🟣 Thought: I have 5 questions. Searching web for each one.
🟢 Using Tool: search_web  (× 5)
🟣 Thought: I have all results. Compiling the final report.
🟢 Using Tool: compile_report
```

**Output:** Structured report with Topic, Introduction, Research Findings per source, and Conclusion.

---

## 🔗 Related Projects

- **Contextual RAG Assistant** — [Live App](https://ndpawar81-contextual-rag-app.streamlit.app/) | [GitHub](https://github.com/ndpawar81/contextual-rag-app)  
  Production RAG application with contextual chunking, three response modes, and Pydantic citations.

- **TennCare Agentic RAG** *(in development)*  
  Multi-tool agentic RAG system over Tennessee Medicaid policy manuals using LangGraph.

---

## 👤 Author

**Nitin Pawar**  
AI Engineer | 20+ Years Healthcare & FinTech Systems  
[LinkedIn](https://linkedin.com/in/nitin-pawar-ds) | [GitHub](https://github.com/ndpawar81)
