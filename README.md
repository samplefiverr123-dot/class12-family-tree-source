# CLASS-12 :: FAMILY TREE // HACKNET

An interactive, hacker-style relationship map for **Class 12** — visualize who is connected to whom, edit everything live, and keep it saved right in your browser.

## Features

- Matrix rain background, terminal UI, CRT scanlines and boot sequence
- Force-directed graph of **50 students** with **56 relationships** pre-loaded
- 8 relationship types: `FRIEND`, `BEST_FRIEND`, `COUPLE`, `CRUSH`, `RIVAL`, `SIBLING`, `COUSIN`, `STUDY_BUDDY` — each with its own color
- Fully editable: add / rename / delete students, add / change / delete relationships
- Drag nodes into place, pan the map, zoom with the mouse wheel
- Hover any node to highlight its whole connection cluster
- Search any student by name or alias (hacker handle)
- Auto-saves to `localStorage` — your layout and edits survive refreshes
- `EXPORT` / `IMPORT` your map as JSON, or `RESET` to the default dataset
- Terminal-style action log at the bottom

## Run it

Just open `index.html` in any modern browser. No server, no build step, no dependencies.

## Publish it live (GitHub Pages)

1. Repo **Settings** → **Pages**
2. Source: branch `main`, folder `/ (root)` → **Save**
3. Your map goes live at `https://samplefiverr123-dot.github.io/class12-family-tree-source/`

## Data & privacy

All data lives in **your browser only** (`localStorage` key: `class12_family_tree_v1`). Nothing is sent to any server. Use **EXPORT** to back up or share the class map as a JSON file.

## Customizing

The default student list is sample data — make it your real class in two ways:

1. **In the app (recommended):** click any node to rename it, or use `+ NODE` / `+ LINK` to build your real class map, then **EXPORT** the JSON.
2. **In code:** edit the `RAW_NODES` and `RAW_LINKS` arrays at the top of the `<script>` in `index.html`.
