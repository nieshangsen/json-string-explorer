# JSON String Explorer

A Vue 3 application for inspecting JSON and expanding embedded JSON strings as an interactive tree.

## Features

- **Split View Interface**: Left panel for input, right panel for visualization
- **Real-time Parsing**: Automatically parses and visualizes JSON as you type
- **Interactive Tree View**: Explore JSON as a draggable graph
- **Nested JSON Support**: Expand embedded JSON strings directly in the graph
- **Subtree Copying**: Copy any node subtree as formatted JSON
- **Ellipsized Values**: Long values stay readable in the tree layout

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

The application will start at http://localhost:5173/

### Build for Production

```bash
npm run build
```

## Deploy to GitHub Pages

This repository includes a GitHub Actions workflow that deploys JSON String Explorer to GitHub Pages.

1. Push this project to a GitHub repository.
2. Keep the default branch as `main`, or update `.github/workflows/deploy-pages.yml` if you use another branch.
3. In GitHub, open `Settings > Pages`.
4. Set **Build and deployment** to **GitHub Actions**.
5. Push to `main` or run the workflow manually from the `Actions` tab.

The Vite config uses a relative `base`, so the app can be served from a project Pages URL such as `https://<user>.github.io/<repo>/`.

## Usage

1. **Paste JSON**: Enter or paste your JSON object in the left panel
2. **View Visualization**: The right panel will automatically display the JSON tree
3. **Expand Embedded JSON**: When a field contains a JSON string, click **Expand JSON** on that node
4. **Copy a Subtree**: Click **Copy JSON** on any node to copy that subtree as formatted JSON

### Example

Try pasting this JSON to see the JSON string parsing feature:

```json
{
  "name": "John Doe",
  "age": 30,
  "config": "{\"theme\": \"dark\", \"language\": \"en\"}",
  "metadata": {
    "tags": ["user", "active"],
    "settings": "{\"notifications\": true, \"privacy\": \"public\"}"
  }
}
```

The `config` and `settings` fields contain JSON strings. Expand those nodes to inspect the parsed content.

## Technology Stack

- Vue 3 (Composition API)
- Vite
- JavaScript

## Project Structure

```
json-string-explorer/
├── src/
│   ├── components/
│   │   └── JsonTree.vue       # Draggable tree visualization for JSON data
│   ├── App.vue                # Main application component
│   ├── main.js                # Application entry point
│   └── style.css              # Global styles
├── .github/
│   └── workflows/
│       └── deploy-pages.yml   # GitHub Pages deployment workflow
├── index.html
├── package.json
└── vite.config.js
```
