# OtelFlow

> A high-performance, client-side log viewer for OpenTelemetry data.

OtelFlow is a browser-based tool designed to help developers visualize, filter, and debug OpenTelemetry (OTLP) logs without needing a complex backend infrastructure. Simply drag and drop your JSON log exports or generate mock traffic to analyze distributed system behavior.

## Tech Stack

*   **Framework:** React + Vite
*   **Styling:** Tailwind CSS
*   **UI Components:** shadcn/ui
*   **State Management:** React Context / Hooks
*   **Icons:** Lucide React

## Features

*   **Zero-Config Ingestion:** Drag & drop OTLP JSON files directly into the browser.
*   **Live Simulation:** Built-in mock generator to simulate real-time log traffic.
*   **Deep Inspection:** View full Resource and Scope attributes for every log record.
*   **Smart Filtering:** Filter by Service, Severity, or free-text search.
*   **Trace Correlation:** Click any Trace ID to instantly isolate logs from that specific transaction.
*   **Local Persistence:** Your session is saved locally, so you don't lose context on refresh.

## Getting Started

1.  **Clone the repository**
    ```bash
    git clone https://github.com/your-username/otelflow.git
    cd otelflow
    ```

2.  **Install dependencies**
    ```bash
    npm install
    ```

3.  **Start the development server**
    ```bash
    npm run dev
    ```

4.  **Open your browser**
    Navigate to `http://localhost:5173`.

## Documentation

*   [Task List](./TASKLIST.md) - Tracking development progress.
*   [Learnings](./LEARNINGS.md) - Technical decisions and notes.
*   [Dev Rules](./.dev0/RULES.md) - Coding standards and guidelines.