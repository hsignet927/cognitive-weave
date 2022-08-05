# cognitive-weave

A repository providing comprehensive algorithmic services for agent observation, LLM prompting, data routing, and geo-linked execution of strategic tasks.

cognitive-weave addresses the complexity of strategic planning and agentic workflows by providing a coherent, modular foundation built around core geometric, probabilistic, and linguistic processing algorithms. It enables the orchestration of multi-step tasks, integrating data observation, intelligent prompting, and geographically referenced execution.

## Features

- **Algorithmic Core:** Implementation of fusion algorithms and geometric utilities for complex data manipulation and routing (`fm_fusion_algorithm`, `geometry_utils`).
- **Agent Framework:** Core services for agent observation, configuration, and execution logic (`agent_config`, `action_classes`, `observation_service`).
- **LLM Integration:** Utilities and engines for intelligent task prompting using layered configuration (`llm_settings_loader`, `prompt_graph_engine`).
- **Data & Network Management:** Services for handling data uploads, order processing, and secure gatekeeping (`file_upload_handler`, `order_service`, `sha_gate`).
- **Geo-linked Execution:** Utilities designed for timezone management and location-aware data handling (`timezone_mixins`, `hiljaisuus_ir`).
- **Testing Suite:** Comprehensive testing covering asynchronous lifecycle, CLI logic, visual renderers, and regression checks.

## Setup

This project is built in Python and utilizes containerization for reliable deployment.

### Prerequisites

*   Python 3.x

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/hsignet927/cognitive-weave.git
    cd cognitive-weave
    ```

2.  **Configure Dependencies:**
    Due to the algorithmic complexity, a virtual environment is recommended:
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install Dependencies:**
    Install project dependencies.

    *(Note: Project-specific dependency management should be outlined in a requirements file, assuming a standard setup.)*

### Running Agents and Services

Instructions for deploying the application typically involve building the container image and executing the core services defined in `dockerfile` and `src/`.

**(Specific operational commands are governed by the internal architecture detailed in the source files.)**

## Core Concepts

### Propagation Engine (`src/core/propagation.py`)
Manages the flow and execution linkage between various system states and agent actions.

### Prompt Graph Engine (`src/core/prompt_graph_engine.py`)
Defines the structure for complex, multi-step reasoning and LLM task decomposition, crucial for orchestrating agent instructions.

### Fusion Algorithm (`src/core/fm_fusion_algorithm.py`)
A specialized module for fusing disparate data streams (observation metrics, task results, geometric constraints) into actionable strategies, forming the basis of strategic pathfinding.

## Testing

The repository includes extensive test suites to ensure the reliability and correctness of the core services:

- **Unit & Functional Tests:** Covers asynchronous lifecycle management and core logic functionality (e.g., `tests/test_async_lifecycle.py`).
- **CLI Validation:** Tests ensure the Command Line Interface logic is correct (e.g., `tests/test_cli_logic.py`, `tests/test_cli_renderers.py`).
- **Regression Analysis:** A defined suite for maintaining algorithmic integrity (e.g., `tests/regression_tests.py`).

## Getting Started Guides

For detailed information on agent design and operational flow, please consult the agent guide:

[Agents Guide](agents_guide.md)