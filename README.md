# LangGraph Workflow Architectures

A repository exploring advanced agentic workflow patterns using [LangGraph](https://langchain-ai.github.io/langgraph/) and [Google Gemini](https://deepmind.google/technologies/gemini/).

## Overview

This project demonstrates how to build intelligent, adaptive workflows. The current implementation features a **Router Workflow** that dynamically assesses the difficulty of a user's question and routes it to the most appropriate processing node.

## Key Features

- **Router Pattern**: Automatically classifies input questions as "Easy", "Medium", or "Hard".
- **Dynamic Routing**: Uses LangGraph's `Command` object to route execution flow based on the classification.
- **Gemini Powered**: All components are powered by Google's `gemini-2.5-flash` model, ensuring high performance and efficiency.
- **Structured Output**: Utilizes Pydantic models for reliable classification and structured responses.

## Workflow Structure

1. **`assess_difficulty`**: The entry point. Analyzes the question and determines its complexity.
2. **Routing**:
    - **Easy** -> `dumb_node` (Simulated GPT-3.5 level)
    - **Medium** -> `average_node` (Simulated GPT-4o level)
    - **Hard** -> `smart_node` (Simulated GPT-o3 level)
3. **Execution**: The selected node generates the final answer.

## Setup

### Prerequisites

- Python 3.10 or higher
- `uv` (recommended for package management)

### Installation

1. Clone the repository.
2. Install dependencies:
    ```bash
    uv sync
    # or
    pip install -r requirements.txt
    ```

### Configuration

Create a `.env` file in the root directory and add your Gemini API key:

```env
GEMINI_API_KEY=your_api_key_here
```

## Usage

Run the Jupyter Notebook to see the workflow in action:

```bash
jupyter notebook main.ipynb
```
