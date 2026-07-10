# Agentic AI From Zero

## Volume 1 -- Lesson 1: Building My First AI Agent

> NotebookLM Companion Notes

------------------------------------------------------------------------

# Table of Contents

1.  Welcome
2.  Big Picture
3.  Meet Your AI Robot
4.  Understanding the Code
5.  ChatOllama
6.  @tool
7.  Calculator Tool
8.  Toolbox
9.  create_agent()
10. invoke()
11. Message Flow
12. End-to-End Execution
13. Flowcharts
14. Remember
15. Quiz
16. Practice

------------------------------------------------------------------------

# 1. Welcome

👩 **Student:** I'm completely new. Can I really understand Agentic AI?

👨 **Mentor:** Yes. Imagine we're building a smart robot friend.

The robot has:

-   🧠 Brain (LLM)
-   🧰 Toolbox (Tools)
-   🤖 Agent (Manager connecting them)

------------------------------------------------------------------------

# 2. Big Picture

``` text
        YOU
         │
         ▼
      AGENT
         │
         ▼
    LLM (Brain)
         │
Need Calculator?
         │
      Yes ▼
 Calculator Tool
         │
        220
         │
         ▼
LLM writes answer
         │
         ▼
       YOU
```

------------------------------------------------------------------------

# 3. Meet Your AI Robot

``` text
          🤖

     ┌───────────────┐
     │   🧠 Brain     │
     │   Llama 3.2    │
     └──────┬────────┘
            │
      Uses Tools
            │
     ┌──────▼────────┐
     │ 🔢 Calculator │
     └───────────────┘
```

Remember:

-   Brain thinks.
-   Tool performs work.
-   Agent decides when to use the tool.

------------------------------------------------------------------------

# 4. Your Code

``` python
from langchain_ollama import ChatOllama
from langchain_core.tools import tool
from langchain.agents import create_agent
```

Mentor:

Every import gives our robot a new ability.

  Import         Purpose
  -------------- ---------------------------------------------
  ChatOllama     Creates the brain
  tool           Marks a Python function as usable by the AI
  create_agent   Connects brain + tools

------------------------------------------------------------------------

# 5. ChatOllama

``` python
llm = ChatOllama(
    model="llama3.2:3b",
    temperature=0
)
```

Conversation:

Student: What happened?

Mentor: We created the robot's brain.

Nothing is thinking yet.

We only built the brain.

------------------------------------------------------------------------

# 6. @tool

``` python
@tool
def calculator(...):
```

Without @tool

Robot cannot see the function.

With @tool

Robot says:

"I can use this!"

------------------------------------------------------------------------

# 7. Calculator Tool

``` python
result = eval(expression)
return str(result)
```

Flow

``` text
"15*14+10"

↓

Python eval()

↓

220

↓

"220"
```

------------------------------------------------------------------------

# 8. Toolbox

``` python
tools=[calculator]
```

``` text
Toolbox

📦

├── Calculator
```

Later we could add

-   Weather
-   Search
-   Database

------------------------------------------------------------------------

# 9. create_agent()

``` python
agent=create_agent(
    model=llm,
    tools=tools
)
```

Before

``` text
🧠

🔢
```

After

``` text
🤖

🧠 + 🔢
```

The robot now knows about its calculator.

------------------------------------------------------------------------

# 10. invoke()

``` python
response=agent.invoke(...)
```

invoke means:

"Start working."

------------------------------------------------------------------------

# 11. Message Flow

``` text
HumanMessage

↓

AI decides

↓

Tool Call

↓

Tool Result

↓

Final AI Answer
```

------------------------------------------------------------------------

# 12. Complete Execution

Question

``` text
15*14+10
```

Step 1

LLM reads the question.

↓

Step 2

LLM decides

"I need calculator."

↓

Step 3

Calculator executes.

↓

220

↓

Step 4

LLM writes

"The result of the calculation is 220."

------------------------------------------------------------------------

# 13. Mermaid Flowchart

``` mermaid
flowchart TD
A[User Question] --> B[Agent]
B --> C[LLM]
C --> D{Need Tool?}
D -->|Yes| E[Calculator Tool]
E --> F[220]
F --> G[LLM Formats Answer]
G --> H[Final Response]
```

------------------------------------------------------------------------

# 14. Cheat Sheet

  Concept    Meaning
  ---------- ----------------------
  LLM        Brain
  Tool       Worker
  Agent      Manager
  invoke()   Start
  response   Conversation history

------------------------------------------------------------------------

# 15. Quiz

1.  What is the brain?
2.  Why do we use tools?
3.  What does @tool do?
4.  What does create_agent do?
5.  What does invoke do?

Answers

1.  LLM
2.  To perform actions.
3.  Makes a function visible to the agent.
4.  Connects the LLM and tools.
5.  Starts execution.

------------------------------------------------------------------------

# 16. Practice

Try changing

``` text
15*14+10
```

to

``` text
125/5
```

Observe the tool call and the final answer.

------------------------------------------------------------------------

# Lesson Summary

You learned:

-   What an LLM is
-   What Ollama does
-   What LangChain does
-   What a Tool is
-   What an Agent is
-   How create_agent works
-   How invoke works
-   How tool calling works
-   How messages flow
-   How the final answer is produced

Congratulations! 🎉 You built your first AI agent.
