# sync-render

A module and visual state engine designed for high-fidelity layout generation, asynchronous process orchestration, and rigorous visual system testing using SVG.

`sync-render` is an advanced system focused on managing complex visual states and layout calculations. It acts as a module engine that orchestrates deferred routes and evaluates the synchronization between generated layout data and visual specifications (based on SVG), enabling sophisticated automated visual system testing.

## Features

*   **High-Fidelity Layout Generation:** Engine designed to manage complex visual states and generate detailed layouts asynchronously.
*   **SVG Visual Testing:** Integrated framework for defining, generating, and testing layout integrity using Scalable Vector Graphics (SVG).
*   **Asynchronous Orchestration:** Supports complex workflow management for coordinating various layout and processing modules.
*   **Visual System Testing:** Comprehensive testing suite allowing for rigorous validation against defined visual system constraints.
*   **Module Engine:** A modular architecture enabling the composition of complex visual features through linked modules.
*   **File and Data Evaluation:** Tools for processing and evaluating internal configuration, pattern properties, and file structures related to rendering contexts.

## Setup

To run, test, or contribute to the `sync-render` module engine, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev8/sync-render.git
    cd sync-render
    ```

2.  **Install Dependencies:**
    (Specific build or runtime dependencies will be detailed upon package setup, likely via `npm` or `yarn` based on the tests.)

3.  **Run Tests:**
    Automated tests are provided to validate the module logic, asynchronous handling, pattern evaluations, and visual system integrity.

    ```bash
    npx playwright test tests/playwright_test.js
    # Execute specific testing subsets:
    npx playwright test tests/snapshot-test-output.js
    npx playwright test tests/async_hooks_test.js
    ```

4.  **Examine Visualization:**
    Use the provided templates and sample scripts to understand the module functionality.
    *   Refer to `svg_testcase.svg` for visual system definitions.
    *   Examine example visual generation via scripts in `src/svg_script.js` and example modules like `src/visual_evolution.js`.

## Architecture

The engine is structured around visual and system logic executed through modular steps:

*   **Core Logic (`src/`):** Contains the core modules for calculation, state management, pattern evaluation, asynchronous routing, and SVG instruction generation (e.g., `module_runner.js`, `deferred_route.js`, `svg_script.js`).
*   **System Evaluation (`src/core/`):** Functions specifically dealing with property evaluation and filesystem/data assessments (e.g., `patternProperties.js`, `file_cap_evaluator.js`).
*   **Testing Suite (`tests/`):** Contains dedicated test cases to ensure the reliability, consistency, and correctness of the visual simulation against various constraints and interactions (e.g., `install_mcp_shared_test.js`, `fs_stat_test.js`).