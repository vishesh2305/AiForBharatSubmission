# Technical Design: AI SRE (AutoSRE)

## System Architecture

The system follows a "Local Agentic" architecture where the inference engine, orchestration, and frontend all reside on the user's machine to guarantee privacy.


### High-Level Components

1.  **Frontend (The Interface)**
    * **Technology:** Streamlit (Python).
    * **Responsibility:** Renders the chat UI, displays dashboard alerts, and captures user natural language queries (e.g., "System is down!").

2.  **Agent Runtime (The Brain & Orchestrator)**
    * **Technology:** Python, LangGraph, LangChain.
    * **Responsibility:** Manages the "ReAct Loop" (Reason + Act). It maintains state/memory of the investigation and decides which tool to call next.
    * **Logic Flow:**
        * *Reasoning Step:* Asks LLM "What next?" based on current observation.
        * *Action Step:* Executes the selected tool (fetch logs, check metrics).
        * *Observation Step:* Feeds tool output back into context.

3.  **Intelligence Layer (Model Server)**
    * **Technology:** Ollama.
    * **Models:** Llama 3.2 or Mistral (Open Source).
    * **Responsibility:** Provides the reasoning capabilities. It runs as a local server that the Agent Runtime queries via API.

4.  **Data & Tools Layer (The Evidence)**
    * **Technology:** Custom Python Scripts, CSV/JSON storage.
    * **Simulated Data:**
        * `logs.txt`: Contains error logs and system events.
        * `metrics.csv`: Time-series data for CPU/Memory usage.
        * `source_code.py`: The mock application code being debugged.
    * **Tools:**
        * `fetch_logs`: Reads from `logs.txt`.
        * `check_metrics`: Queries `metrics.csv` for anomalies.
        * `read_code`: Reads `source_code.py` for context.

## Data Flow (The Detective Loop)

The system operates on a cyclic dependency graph managed by LangGraph:

```mermaid
graph TD
    User[User Input] --> Frontend[Streamlit UI]
    Frontend --> Orchestrator[LangGraph Agent]
    
    subgraph "ReAct Loop"
        Orchestrator -->|State + History| Model[Ollama / Llama 3.2]
        Model -->|Decision: Call Tool| Tools[Tool Execution]
        Tools -->|Observation Data| Orchestrator
    end
    
    Tools -->|Read| Files[Local Files: Logs/Metrics/Code]
    Orchestrator -->|Final Conclusion| Frontend