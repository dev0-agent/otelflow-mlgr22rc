# Task List

This file shows the current progress of all tasks in this project.
It is automatically updated by dev0 as tasks are completed.

---

## Phase 1

- [x] ✅ **Project Layout & Shell**
  Create the main application shell using a Sidebar layout. Include a header for global controls (Theme toggle, Clear logs) and a main content area. Remove any default Vite/React starter boilerplate.

- [ ] ⏳ **Define OTLP Data Model & Store**
  Create TypeScript interfaces reflecting the OTLP Log Data Model (ResourceLogs, ScopeLogs, LogRecords). Implement a global store (using Zustand or React Context) to hold the log entries. Include actions to 'addLogs' and 'clearLogs'.

- [ ] ⏳ **Mock Log Generator**
  Implement a utility to generate realistic mock OTLP log data. It should create random logs with varying severities (INFO, WARN, ERROR), service names, and trace IDs. Add a button in the UI to 'Simulate Traffic' which adds a new log every 500ms.

## Phase 2

- [ ] ⏳ **Log List Component**
  Build the main log feed component. It should display a table or list of logs showing Timestamp, Severity (colored badge), Service Name, and the Body/Message. Connect it to the store to display data.

- [ ] ⏳ **Log Detail Inspector**
  Create a slide-over or modal component that triggers when a log row is clicked. It must display the full JSON structure of the log, including Resource Attributes, Scope Attributes, and Body. Use a syntax highlighter or a clean key-value pair display.

## Phase 3

- [ ] ⏳ **JSON File Ingestion**
  Implement a drag-and-drop zone or file input button. It should accept `.json` files containing OTLP exported data, parse them, and append them to the global store. Handle basic parsing errors gracefully.

- [ ] ⏳ **Filtering Logic**
  Implement filtering logic in the store or a selector. Allow filtering by Severity Level (e.g., show only ERROR), Service Name, and a free-text search on the log body.

- [ ] ⏳ **Filter UI Controls**
  Build the UI for the filters defined in task-7. Create a toolbar above the log list with a Search Input, Severity Dropdown, and Service Name Dropdown (populated dynamically based on available logs).

## Phase 4

- [ ] ⏳ **Trace ID Correlation**
  Enhance the Log List and Detail view. If a log has a `traceId`, make it clickable. Clicking it should automatically set a filter to show only logs with that specific `traceId`, allowing users to see the full request lifecycle.

- [ ] ⏳ **LocalStorage Persistence**
  Implement a mechanism to save the current logs and active filters to LocalStorage. On app reload, rehydrate the state so the user doesn't lose their current analysis session.

## Phase 5

- [ ] ⏳ **UI Polish & Empty States**
  Add empty states for when no logs are loaded. Improve the visual hierarchy of the log rows (e.g., monospace font for IDs, distinct colors for Error vs Info). Ensure responsive design for smaller screens.

---

_Last updated by dev0 automation_
