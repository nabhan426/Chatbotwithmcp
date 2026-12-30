
# MCP-Powered AI Weather Chatbot

An AI-powered conversational chatbot built using the **Model Context Protocol (MCP)**, integrating an MCP server with an LLM to retrieve real-time weather forecasts and weather alerts through external tools.

The project demonstrates how LLMs can interact with external services using MCP, enabling dynamic tool execution and context-aware conversations.

## Features

- **MCP Server:** Built using FastMCP to expose weather-related tools.
- **Weather Forecasts:** Retrieves weather forecasts using geographical coordinates.
- **Weather Alerts:** Fetches active weather alerts for US states.
- **LLM Integration:** Uses Groq API with the Qwen3-32B model.
- **MCP Client:** Connects the LLM to external tools through MCP.
- **Conversational Memory:** Maintains conversation history across interactions.
- **Interactive Chat:** Supports continuous conversations and clearing chat history.

## Architecture

The application follows an MCP-based client-server architecture.

1. The user submits a query through the interactive chatbot.
2. The MCP client connects to the MCP server.
3. The LLM (Qwen3-32B via Groq) processes the query and determines whether a tool is required.
4. The MCP server executes the requested weather tool.
5. The tool retrieves information from the National Weather Service (NWS) API.
6. The result is returned through MCP to the LLM.
7. The LLM generates a response for the user.

### Architecture Diagram

```mermaid
flowchart TD
    A[User Query] --> B[MCP Client]
    B --> C[LLM - Qwen3-32B via Groq]
    C --> D[MCP Tool Selection]
    D --> E[MCP Server - FastMCP]
    E --> F[Weather Tools]
    F --> G[National Weather Service API]
    G --> F
    F --> E
    E --> B
    B --> C
    C --> H[AI Generated Response]
    H --> I[User]
```

## Available MCP Tools

### 1. get_weather

- Accepts latitude and longitude as inputs.
- Retrieves the forecast endpoint using the NWS points API.
- Fetches forecast information for the specified location.
- Returns the next five forecast periods, including temperature, wind, and detailed forecasts.

### 2. get_alerts

- Accepts a two-letter US state code.
- Retrieves active weather alerts from the NWS API.
- Returns information such as event, affected area, severity, description, and instructions.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python 3.12+ |
| MCP Framework | Model Context Protocol, FastMCP |
| MCP Client | MCP-Use |
| LLM | Qwen3-32B |
| LLM Provider | Groq |
| LLM Integration | LangChain |
| HTTP Requests | HTTPX |
| API | National Weather Service API |
| Environment Management | UV |

## Project Structure

```text
Chatbotwithmcp/
│
├── main.py           # MCP server and weather tools
├── client.py         # MCP client and AI chatbot
├── weather.json      # MCP server configuration
├── pyproject.toml    # Project dependencies
├── uv.lock           # Dependency lock file
├── .python-version   # Python version specification
├── .gitignore        # Git ignore rules
└── README.md         # Project documentation
```

## Installation and Setup

### Prerequisites

- Python 3.12 or later
- UV package manager
- Groq API key

### 1. Clone the Repository

```bash
git clone https://github.com/nabhan426/Chatbotwithmcp.git

cd Chatbotwithmcp
```

### 2. Install Dependencies

```bash
uv sync
```

The client also uses `python-dotenv` to load environment variables. If it is not already installed in your environment, add it:

```bash
uv add python-dotenv
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace the placeholder with your actual Groq API key.

### 4. Configure the MCP Server

Open `weather.json` and update the server command and file paths according to your local environment.

Make sure the configuration points to the correct Python environment and `main.py` file.

The existing configuration uses absolute Windows paths, so it must be adjusted when running on another machine.

### 5. Run the Chatbot

```bash
uv run python client.py
```

The client initializes the MCP connection, loads the LLM, and starts the interactive chatbot.

## Example Interaction

```text
===== Interactive MCP Chat =====

Type 'exit' or 'quit' to end the conversation
Type 'clear' to clear conversation history

You: What is the weather in New York?

Assistant: [The AI uses the weather tool to retrieve
the forecast and generates a response.]

You: exit

Ending conversation...
```

*Note: The actual response depends on the live API data and the LLM output.*

## Learning Outcomes

- Understanding MCP architecture and client-server communication.
- Building MCP servers using FastMCP.
- Developing MCP clients using MCP-Use.
- Integrating LLMs with external tools and APIs.
- Implementing tool execution through an LLM.
- Working with conversational memory.
- Integrating external REST APIs into AI applications.

## Acknowledgements

Developed as part of my AI Internship at Tata Consultancy Services (TCS), exploring Model Context Protocol, LLM integration, and AI-powered tool execution.

---

**Author:** [Mohamed Nabhan](https://github.com/nabhan426)

**Repository:** https://github.com/nabhan426/Chatbotwithmcp
