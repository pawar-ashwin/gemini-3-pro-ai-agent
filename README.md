# Gemini 3.1 Pro Agent (Grounded Web Search)

A lightweight experimental project demonstrating how to build a fully autonomous, grounded AI agent using Google's modern Agentic Development Kit (**ADK**) and the **Gemini 3.1 Pro Preview** model. 

The primary feature of this agent is its native integration with the `google_search` tool, allowing it to autonomously search the web, fetch real-time data, and ground its responses with citations to prevent hallucination.

## Project Structure

*   `my_agent/agent.py`: The core application. It defines the root agent, sets up the `google_search` tools, initializes the `InMemorySessionService` for memory management, and handles the asynchronous event stream from the model.
*   `discussion_readme.md`: A deep dive into the theory of how AI search, web scraping, and grounding actually work behind the scenes.

## Features

*   🧠 **Model**: Uses `gemini-3.1-pro-preview` for high-end reasoning.
*   🔎 **Live Web Grounding**: Employs the native `google_search` tool to fetch current information and provide factual, cited answers.
*   ⚡ **Asynchronous Routing**: Uses ADK's `Runner` and `asyncio` to handle event-driven streams.
*   🖥️ **Web UI Support**: Fully compatible with the ADK web suite for visualizing agent thought processes and grounding chunks.

## How It Works (Behind the Scenes)

When a user asks a question requiring current facts (e.g., "Where can I learn horse riding in St. Louis?"), the agent doesn't just guess:
1.  It translates the prompt into optimal Search Engine queries.
2.  Google Search scans its massive index and returns distilled "Grounding Chunks" (highly relevant paragraphs).
3.  The Gemini 3.1 Pro model reads these chunks to synthesize a final answer, mathematically linking every generated sentence back to the source URL (Grounding Supports). 
4.  By using pre-chunked search data, the agent avoids reading messy raw HTML/CSS, perfectly protecting its context window.

## Running the Application

### 1. Standalone Python Script (CLI)
You can run the script directly to see the asynchronous event stream execute in the terminal:
```bash
python my_agent/agent.py
```

### 2. ADK Web Interface
To interact with the agent natively and see the complete visual breakdown of its thought processes, tool calls, and structured JSON grounding data, start the ADK development web server:
```bash
adk web --port 8000
```
Then navigate to `http://localhost:8000` in your browser.

## Acknowledgements

This project is modeled after and inspired by the [Gemini 3 Pro Agent Demo](https://github.com/GoogleCloudPlatform/devrel-demos/tree/main/ai-ml/agent-labs/gemini-3-pro-agent-demo) from the official Google Cloud Platform DevRel Demos.
