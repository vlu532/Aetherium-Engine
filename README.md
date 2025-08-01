# Aetherium-Engine

A powerful simulation framework designed for coordinating complex multi-agent systems, dynamic physics modeling, and sophisticated contextual data flow within an interconnected environment. Aetherium-Engine provides the foundational architecture for building realistic and complex system simulations.

## Overview

Aetherium-Engine integrates several distinct modules to manage the state and interaction of autonomous entities. The framework centers around the coordination of agents, dynamic physical forces, context-aware decision-making supported by vector-based knowledge retrieval, and robust identity management.

### Key Features

*   **Multi-Agent Coordination:** Facilitates the synchronization and coordination of multiple autonomous agents using defined systems and mock integration points.
*   **Dynamic Physics Modeling:** Implements a system to model changes in the environment and physical interactions across the simulation space.
*   **Contextual Data Flow:** Manages the input, storage, and retrieval of context-specific data, leveraging vector stores for effective knowledge base management.
*   **Advanced Identity & Authentication:** Includes services for user authentication (Cognito OAuth) and credential resolution, ensuring secure system access and accountability.
*   **Custom Extensibility (Mixins):** Uses mixin structures to allow developers to define custom behaviors and features (e.g., game modes, object behaviors) that extend core simulation logic.
*   **Modular Utility:** Provides utility functions for data handling (JSON, vectors), graph management, and system configuration.
*   **Integrated Testing Suite:** Features a dedicated set of tests to ensure the stability and correctness of agent behavior, physics systems, and integration points.

## Architecture

The engine is structured into several core subsystems:

*   **Agents System:** Manages agent coordination, definition, and mock agents for testing simulation workflows.
*   **Physics System:** Core module responsible for simulating dynamic physical relationships within the environment.
*   **Data & Knowledge Layer:** Utilizes mechanisms like vector stores and optimized data management structures to store and retrieve contextual information efficiently.
*   **Identity & Auth Layer:** Handles user management, credentials, and access control via OAuth and Cognito integration.
*   **Utility & Mixin Layer:** Contains reusable tools and behavioral extensions for building complex entity interactions.

## Setup and Installation

The Aetherium-Engine project is designed to be run via a modular configuration, supporting setup for multi-agent simulations requiring specific data sources or authentication definitions.

### Prerequisites

Ensure you have a suitable development environment configured, including:

*   A working Java Development Kit (JDK).

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/vlu532/Aetherium-Engine.git
    cd Aetherium-Engine
    ```

2.  **Compile the project:**
    Navigate to the root directory and compile the source files:
    ```bash
    javac src/**/*.java
    ```

3.  **Run Tests (Recommended):**
    Execute the embedded test suite to validate framework functionality:
    ```bash
    java src/tests/test_mem_scenarios.java
    # or
    java src/tests/apigw_sfn_tests.java
    ```

4.  **Runtime Execution:**
    Source the core directories and initialize configuration if defining simulations:
    ```bash
    # Example if needing access to specific tools or definitions:
    java -cp src src/main_class.java
    ```

## Contributing

Contributions and bug reports are welcome. Please follow standard development practices and ensure compatibility when introducing new features to the simulation core or agent mechanics.