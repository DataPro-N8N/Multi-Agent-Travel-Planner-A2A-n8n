# 🤖 Autonomous Multi-Agent Travel Planner --- A2A + n8n

A low-code multi-agent AI travel planning system built with **n8n
Cloud**, **Ollama**, and four independent AI workflows.

The project demonstrates how an AI orchestrator can autonomously
delegate tasks to specialized agents through HTTP-based A2A-style
communication.

## 🚀 Project Overview

The system contains four independent n8n workflows:

1.  **Research Agent** --- destination research, attractions,
    sightseeing, activities, and itinerary information.
2.  **Hotel Agent** --- hotel and accommodation recommendations.
3.  **Restaurant Agent** --- restaurant, food, and cuisine
    recommendations.
4.  **Autonomous Travel Orchestrator** --- the main AI agent that
    decides which specialist agents are required and delegates tasks to
    them.

### Architecture

``` text
                         👤 USER
                           │
                           ▼
                ┌──────────────────────┐
                │  Autonomous AI       │
                │  Travel Orchestrator │
                └──────────┬───────────┘
                           │
                    AI decides which
                    agents are needed
                           │
             ┌─────────────┼─────────────┐
             │             │             │
             ▼             ▼             ▼
      ┌────────────┐ ┌────────────┐ ┌──────────────┐
      │  Research  │ │   Hotel    │ │ Restaurant   │
      │   Agent    │ │   Agent    │ │    Agent     │
      └─────┬──────┘ └─────┬──────┘ └──────┬───────┘
            │              │               │
            ▼              ▼               ▼
        AI Agent        AI Agent        AI Agent
            │              │               │
            └──────────────┼───────────────┘
                           ▼
                 Final AI Travel Plan
```

## 🧩 Workflows

### 1. A2A - AI Research Agent

**Purpose:** Handles travel destination research.

**Flow:**

``` text
A2A Webhook
    ↓
Research AI Agent
    ↓
Ollama Chat Model
    ↓
A2A Response
```

Example requests:

-   What should I visit in Hyderabad?
-   Give me attractions for a 3-day trip.
-   Research the best areas to visit.

------------------------------------------------------------------------

### 2. A2A - AI Hotel Agent

**Purpose:** Handles accommodation-related requests.

**Flow:**

``` text
A2A Webhook
    ↓
Hotel AI Agent
    ↓
Ollama Chat Model
    ↓
A2A Response
```

Example requests:

-   Find hotels in Hyderabad.
-   Recommend hotels under ₹5,000.
-   Find highly rated accommodation.

------------------------------------------------------------------------

### 3. A2A - AI Restaurant Agent

**Purpose:** Handles restaurant and food recommendations.

**Flow:**

``` text
A2A Webhook
    ↓
Restaurant AI Agent
    ↓
Ollama Chat Model
    ↓
A2A Response
```

Example requests:

-   Find restaurants in Hyderabad.
-   Recommend Hyderabadi food.
-   Find restaurants for dinner.

------------------------------------------------------------------------

### 4. A2A - Autonomous AI Travel Orchestrator

This is the main workflow.

**Flow:**

``` text
Chat Trigger
    ↓
Autonomous AI Orchestrator
    │
    ├── research_agent
    │
    ├── hotel_agent
    │
    └── restaurant_agent
    ↓
Final AI Response
```

The orchestrator does **not** blindly call all three agents. It decides
which specialist agents are relevant to the user's request.

For example:

``` text
User:
"Give me hotels in Hyderabad under ₹5,000."

AI decision:
→ Call Hotel Agent
→ Do not call Research Agent
→ Do not call Restaurant Agent
```

For a complete request:

``` text
User:
"Plan a 3-day Hyderabad trip under ₹20,000 with
sightseeing, hotels and food."

AI decision:
→ Call Research Agent
→ Call Hotel Agent
→ Call Restaurant Agent
→ Combine the results
→ Generate final travel plan
```

## 🔄 Agent Communication

Each specialist agent exposes a production webhook endpoint.

The orchestrator uses HTTP Request tools connected to its AI Agent tool
port.

Conceptually:

``` text
Orchestrator AI
      │
      │ POST
      ▼
Research Production Webhook
      │
      ▼
Research AI Agent
      │
      ▼
Research Response
      │
      ▼
Orchestrator
```

The same pattern is used for the Hotel and Restaurant agents.

The communication payload follows a JSON-RPC/A2A-style message
structure:

``` json
{
  "jsonrpc": "2.0",
  "id": "task-001",
  "method": "message/send",
  "message": {
    "role": "user",
    "parts": [
      {
        "text": "Find hotels in Hyderabad under ₹5000"
      }
    ]
  }
}
```

The specialist workflow returns a structured response containing the
agent name, status, and generated result.

> **Note:** This project demonstrates the A2A architectural pattern
> using n8n webhooks, HTTP tool calls, and structured JSON-RPC-style
> messages. It is intentionally designed as a low-code learning/demo
> project. It should not be described as a complete implementation of
> every requirement of the official A2A specification.

## 🛠️ Technology Stack

  Technology                Purpose
  ------------------------- ------------------------------
  n8n Cloud                 Workflow orchestration
  n8n AI Agent              Autonomous decision making
  Ollama                    LLM provider
  Webhooks                  Agent endpoints
  HTTP Request Tools        Agent-to-agent communication
  JSON-RPC-style messages   Structured communication
  GitHub                    Version control

## 📁 Project Structure

``` text
A2A-n8n-Autonomous-Travel-Planner/
│
├── README.md
│
├── workflows/
│   ├── A2A-AI-Research-Agent.json
│   ├── A2A-AI-Hotel-Agent.json
│   ├── A2A-AI-Restaurant-Agent.json
│   └── A2A-Autonomous-AI-Travel-Orchestrator.json
│
└── screenshots/
    ├── research-agent.png
    ├── hotel-agent.png
    ├── restaurant-agent.png
    └── orchestrator.png
```

## ⚙️ Setup

### 1. Create the four workflows

Create four workflows in n8n Cloud:

``` text
A2A - AI Research Agent
A2A - AI Hotel Agent
A2A - AI Restaurant Agent
A2A - Autonomous AI Travel Orchestrator
```

Import the corresponding workflow JSON files from the `workflows/`
directory.

### 2. Configure the Ollama model

Connect an Ollama Chat Model to each AI Agent.

Make sure the model is accessible from your n8n environment.

Example:

``` text
Ollama Chat Model
        ↓
AI Agent
```

### 3. Activate the three specialist agents

Activate:

``` text
Research Agent
Hotel Agent
Restaurant Agent
```

Each workflow must have an active **production webhook**.

Use the production webhook URL, not the test webhook URL.

### 4. Configure the Orchestrator tools

Inside the Autonomous AI Travel Orchestrator, configure three HTTP
Request Tools:

``` text
research_agent
hotel_agent
restaurant_agent
```

Each tool should point to the corresponding production webhook.

``` text
research_agent
      ↓
Research Production Webhook

hotel_agent
      ↓
Hotel Production Webhook

restaurant_agent
      ↓
Restaurant Production Webhook
```

Connect all three tools to the AI Agent's **Tool** input.

### 5. Configure the Orchestrator prompt

The orchestrator should understand the capabilities of each agent.

Example:

``` text
You are the Autonomous Travel Orchestrator.

Use research_agent for destination research,
sightseeing and attractions.

Use hotel_agent for accommodation and hotel
recommendations.

Use restaurant_agent for restaurants, food and
cuisine recommendations.

Decide autonomously which agents are required.
Do not call agents that are not necessary.

After receiving the specialist responses,
combine them into a useful final answer.
```

## 🧪 Testing

### Test 1 --- Hotel only

``` text
Give me 5 good hotels in Hyderabad under ₹5,000.
```

Expected:

``` text
Orchestrator
     ↓
Hotel Agent
     ↓
Final Answer
```

The Research and Restaurant agents should not be called.

### Test 2 --- Research only

``` text
What are the best places to visit in Hyderabad?
```

Expected:

``` text
Orchestrator
     ↓
Research Agent
     ↓
Final Answer
```

### Test 3 --- Multi-agent request

``` text
Plan a 3-day Hyderabad trip under ₹20,000
including sightseeing, hotels and food.
```

Expected:

``` text
                 Orchestrator
                /      |      \
               ↓       ↓       ↓
          Research   Hotel   Restaurant
               \       |       /
                \      |      /
                 ↓     ↓     ↓
                  Final AI Plan
```

## 🧠 What This Demonstrates

This project demonstrates several important agentic AI concepts:

-   Independent specialized AI agents
-   Agent capability separation
-   Autonomous task delegation
-   Tool-based AI agent execution
-   Agent-to-agent HTTP communication
-   Webhook-based agent endpoints
-   Structured agent messages
-   Multi-agent orchestration
-   Low-code AI development
-   Local LLM integration with Ollama

## 🎯 Example Final Interaction

### User

``` text
Plan a 3-day Hyderabad trip under ₹20,000
with sightseeing, hotels and food.
```

### Orchestrator

``` text
I need destination research.
→ Research Agent

I need accommodation recommendations.
→ Hotel Agent

The user requested food recommendations.
→ Restaurant Agent
```

### Specialist Agents

``` text
Research Agent
→ Hyderabad attractions and itinerary information

Hotel Agent
→ Suitable hotels within the budget

Restaurant Agent
→ Food and restaurant recommendations
```

### Orchestrator

Combines the specialist responses and generates:

``` text
3-Day Hyderabad Travel Plan

Day 1
- Charminar
- Chowmahalla Palace
- Local food

Day 2
- Golconda Fort
- Qutb Shahi Tombs
- Restaurant recommendation

Day 3
- Hussain Sagar
- Necklace Road
- Shopping / local attractions

Hotel:
- Recommended accommodation within budget

Estimated Budget:
- Stay
- Food
- Local transportation
- Activities
```

## ⚠️ Troubleshooting

### Error: Webhook is not registered

Example:

``` text
The requested webhook "a2a/ai-hotel-agent"
is not registered.
```

Check:

1.  The specialist workflow is published/active.
2.  The HTTP method is `POST`.
3.  The webhook path is correct.
4.  The Orchestrator uses the **Production URL**.
5.  You are not using `/webhook-test/`.
6.  The URL was copied from the current webhook node.

Correct:

``` text
https://YOUR-N8N-DOMAIN/webhook/a2a/ai-hotel-agent
```

Not:

``` text
https://YOUR-N8N-DOMAIN/webhook-test/a2a/ai-hotel-agent
```

### Agent is not being selected

Check the tool description.

The AI uses the tool name and description to determine when the tool
should be called.

Make descriptions specific:

``` text
Use this agent for hotel recommendations,
accommodation, hotel prices and hotel ratings.
```

## 🔐 Security

Do not commit:

-   API keys
-   LLM credentials
-   n8n credentials
-   private webhook URLs
-   authentication tokens
-   environment variables containing secrets

Use n8n credentials and environment variables where appropriate.

## 🚧 Future Improvements

Possible extensions:

-   Proper A2A Agent Cards
-   Agent discovery/registry
-   Real travel APIs
-   Hotel booking APIs
-   Restaurant APIs
-   Weather Agent
-   Flight Agent
-   Budget Agent
-   Maps/route Agent
-   Persistent agent memory
-   Human approval before booking
-   AG-UI frontend
-   A2UI-generated travel UI
-   Evaluation and tracing
-   Error handling and retries
-   Authentication between agents

## 📚 Learning Path

This project is designed as part of a broader agentic AI learning
sequence:

``` text
CrewAI
   ↓
A2A
   ↓
AG-UI
   ↓
A2UI
   ↓
UCP
   ↓
AP2
```

The current project focuses specifically on:

``` text
A2A + n8n + Autonomous Multi-Agent Orchestration
```

## 👨‍💻 Project Goal

The goal is to demonstrate that multiple independent AI agents can
specialize in different tasks while a central AI orchestrator
dynamically decides which agents are needed.

Instead of building one large AI workflow:

``` text
One AI
  ↓
Everything
```

the system uses:

``` text
Orchestrator
    ↓
Specialized Agents
    ├── Research
    ├── Hotels
    └── Restaurants
```

This provides a practical low-code demonstration of **multi-agent AI
architecture and agent-to-agent communication**.
