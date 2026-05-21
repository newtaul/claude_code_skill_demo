# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

This repository currently contains a single static HTML page: `import.html`.

There is no detected package manager manifest, build configuration, test setup, backend source, or framework-specific project structure in the current repository snapshot. Treat this repository as a standalone frontend prototype unless more files are added later.

## Development commands

Because the repository only contains a static HTML file, there are no project-specific build, lint, or test commands defined in-repo.

Common ways to work with the current code:

- Open `import.html` directly in a browser.
- Or serve the directory with a simple static file server, for example:
  - `python -m http.server 8080`
  - then open `http://127.0.0.1:8080/import.html`

## Architecture

The codebase is a single-file frontend for a knowledge-base file import flow.

### Main responsibilities in `import.html`

- **Presentation layer**: HTML structure and all page styling are embedded directly in the file.
- **Upload interaction layer**: drag-and-drop and file input handlers collect PDF/MD files from the user.
- **Upload workflow client**: the page uploads a selected file to a local backend endpoint using `fetch` and `FormData`.
- **Task polling client**: after upload, the page polls a task-status endpoint until processing completes or fails.
- **Progress and log rendering**: progress bars and execution logs are derived from backend status payloads and rendered directly in the DOM.

### External dependency boundary

The page is coupled to a backend service at `http://127.0.0.1:8000` via two HTTP interfaces:

- `POST /upload` returns a JSON payload containing `task_id`
- `GET /status/{taskId}` returns task status plus progress/log data

The frontend assumes the status response includes fields such as:

- `status`
- `done_list`
- `running_list`
- `durations`

### Important implementation notes

- Progress is not based on byte upload progress; it is inferred from workflow node completion.
- The total workflow step count differs by file type:
  - PDF: 8 steps
  - Markdown: 7 steps
- The UI is optimistic about backend contract stability; there is no abstraction layer between DOM logic and API payloads.
- Since all logic lives in one file, changes to UI, state flow, and API integration are tightly coupled and should be reviewed together.

## Working guidance for future edits

- If adding real development tooling, update this file with the canonical commands from the repository itself rather than generic suggestions.
- If backend code is later added to this repository, document the actual upload pipeline and task-state contract here, since that architecture is currently inferred only from the frontend.
- Python is recommend as backend language because it is popular in agent development.
