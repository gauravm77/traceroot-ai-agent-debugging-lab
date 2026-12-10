# AI Agent Debugging & Observability Lab

A hands-on Python project demonstrating how developers can debug and monitor AI agent behaviour using TraceRoot.

## Project Overview

This project builds a simple customer support agent that retrieves product information from a local product database.

It demonstrates three scenarios:

1. **Normal response:** The agent returns the correct product price and stock.
2. **Incorrect response:** A deliberately incorrect price is returned and detected through validation.
3. **Tool failure:** A simulated service connection error is raised and captured in TraceRoot.

## Tech Stack

- Python 3.11
- Jupyter Notebook
- Pandas
- TraceRoot Python SDK

## Key Features

- Product database using Python dictionaries and Pandas.
- Instrumented customer support agent.
- Simulated incorrect responses and tool failures.
- Response validation against product data.
- Trace inspection, error monitoring and latency visibility using TraceRoot.

## Project Structure

```text
traceroot-ai-agent-debugging-lab/
│
├── TraceRoot_AI_Agent_Debugging_Demo.ipynb
└── README.md
```

## Setup Instructions

1. Install Python 3.11 or later.
2. Install the required packages:

```bash
pip install traceroot pandas
```

3. Set your TraceRoot API key securely using an environment variable.
4. Initialize TraceRoot:

```python
import traceroot

traceroot.initialize()
```

5. Open the Jupyter notebook and run the cells in order.

A TraceRoot API key is required to export traces to the TraceRoot platform.

## Important Note

The failure scenarios in this project are deliberately simulated for testing and learning purposes. The agent uses predefined Python responses and local product data; it does not use a live LLM or real customer data.

## Project Goal

To explore practical AI agent observability and demonstrate how developers can identify incorrect outputs, investigate execution errors, and validate agent responses.

**Author:** Gaurav Mahajan
