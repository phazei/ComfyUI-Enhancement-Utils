# AGENTS.md

Guidelines for working on this project. Read this before making changes.

> **Scope of this file:** Keep `AGENTS.md` focused on what you need to know *without* opening a file — repo-wide rules, shared interfaces, cross-cutting gotchas, and a map of where things live. Feature internals belong in code comments/docstrings; rejected approaches and non-obvious "do not simplify" rationales live in `docs/design-notes.md` (read the relevant section before changing that feature).

## Git -- Hands Off

**Never run a git command that changes anything without the user's express permission for that specific action.** That includes `stash`, `add`, `restore`, `checkout`, `reset`, `commit`, `rebase`, `clean`, branch changes -- anything that touches the index, the working tree, refs or history. Read-only commands (`status`, `diff`, `log`, `show`) are fine.

The user reviews work by **staging** files once they've inspected them: anything staged is reviewed, anything unstaged on top of it is new. So:

- Files may become staged while you work. That's the user, not a problem -- don't comment on it, don't unstage, and keep editing the working tree normally.
- Never do anything that rewrites the index. `git stash` / `stash pop` in particular loses the staged/unstaged split (pop doesn't restore the index without `--index`), merging reviewed and unreviewed changes so the user has to re-review whole files.
- To compare against an older version of a file (e.g. to check a test fails on the old code), read it with `git show HEAD:path > <temp file>` and load that copy instead -- never swap files in the working tree.

## Project Goals

This is a curated collection of ComfyUI enhancement utilities. The philosophy:

- **Quality over quantity** -- take proven features from aging community packages, combine and improve them
- **Well-organized, well-documented code** -- every module, class, and function gets a docstring or JSDoc comment
- **Modern ComfyUI patterns** -- V3 schema for nodes, current best practices for JS extensions
- **Robust error handling** -- graceful degradation when optional dependencies are missing, no crashes from malformed data

This is NOT a kitchen-sink package. Features are included because they fill real gaps or meaningfully improve on existing implementations.

## Architecture

### Python (Nodes & Backend)

- **V3 schema** (`comfy_api.latest`) for all node definitions -- `io.ComfyNode`, `define_schema()`, `io.NodeOutput`
- Do NOT use V1 schema (`NODE_CLASS_MAPPINGS`, `INPUT_TYPES` dict) for new nodes, and do NOT confuse V3 with Nodes 2.0
- `NODE_CLASS_MAPPINGS` must NOT exist in `__init__.py` -- its presence triggers ComfyUI's V1 loader path and silently blocks `comfy_entrypoint()`
- `WEB_DIRECTORY = "./js"` tells ComfyUI where to find JS/CSS extensions
- Node IDs are prefixed with `EnhancementUtils_` (e.g., `EnhancementUtils_PlaySound`)
- Node categories use existing ComfyUI categories (`utils`, `image`), not a custom top-level category
- Python logging via `logging.getLogger("enhutils.module.name")`
- New nodes: add to `nodes/`, import in `nodes/__init__.py`, add to `ALL_NODES`

### JavaScript (Frontend Extensions)

- **Hybrid approach**: plain JS in `js/` for most extensions; Vite-built TypeScript in `src/` (output in `js/built/`) when bundled Vue reactivity is needed
- JS files in `js/` are auto-loaded by ComfyUI via `WEB_DIRECTORY` (recursive `**/*.js` glob), including vendored UMD libraries in `js/lib/` (`window.dagre`, `window.ELK`)
- Extensions register with `app.registerExtension({ name: "phazei.ExtensionName", ... })`
- Console warnings use prefix: `[EnhancementUtils]`
- CSS is loaded manually via `<link>` injection from JS (ComfyUI only auto-loads `.js` files)
- **Plain JS imports**: `import { app } from "../../scripts/app.js"` and `import { api } from "../../scripts/api.js"`
- **Built extension imports** (`src/`): `import { app } from "/scripts/app.js"` (externalized), `import { ref, computed } from "vue"` (bundled), `import { ... } from "../js/utils.js"` (externalized to `../utils.js`). Build with `cd src && npm run build`; built files in `js/built/` are committed -- never edit `js/built/` directly (`src/node_modules/` is gitignored)

### Shared Frontend Seams

- **`js/utils.js`**: `getUniqueIdFromNode()`, `nodeMatchesUniqueId()`, `findNodeByExecutionId()`, `findNodePath()`, `focusNode()` (centres on a node, entering subgraphs as needed)
- **`js/canvasMenu.js`**: **never** add a `getCanvasMenuItems` hook or patch `LGraphCanvas.prototype.getCanvasMenuOptions` (deprecated, and patched items scatter after other packs' hooks). Register a section via `registerCanvasMenuSection(order, build)` so all Enhancement Utils entries render as one block. Order slots: `10` Arrange, `20` Follow/Show executing node, `30` Flow visualization, `40` Go to node

### Project Map

| Area | Files | Key Interfaces / Seams | Tests |
|------|-------|------------------------|-------|
| **Nodes** | `nodes/`, `nodes/__init__.py`, `middleware.py` | `ALL_NODES`; custom-folder image routes in `nodes/image_load_routes.py` | -- |
| **Resource Monitor** | `monitor/`, `js/resourceMonitor.js`, `js/resourceMonitorGraph.js`, `js/resourceMonitor.css` | WS `enhutils.monitor`; routes `/enhutils/monitor/*`; optional `pynvml` with torch VRAM-only fallback | -- |
| **Profiler** | `profiler/`, `nodes/profiler_timing.py`, `js/nodeProfiler.js` | WS `enhutils.profiler.*`; routes `/enhutils/profiler/{results,run,settings}`; Python API in `profiler/hooks.py` | `python tests/test_profiler_hooks.py` |
| **Flow Visualizer** | `js/flowGraph.js`, `js/flowRun.js`, `js/flowVisualizer.js` | `flowGraph.js` & `flowRun.js` are pure (no DOM/`app`); exports `registerFlowStateProvider` (`flowVisualizer.js`) and `readUseEverywhereLinks` (`flowGraph.js`, also used by Arrange) | `node tests/flowGraph.test.mjs`<br>`node tests/flowRun.test.mjs`<br>`node tests/flowGraph.fixture.test.mjs` |
| **Graph Arrange** | `js/graphArrange.js`, `js/graphArrangeLayout.js`, `js/graphArrange*.js` | Layout modules are pure (no `app` import) and re-exported through barrel `graphArrangeLayout.js`; layout files import siblings directly, never the barrel | `node tests/graphArrange.test.mjs` |
| **Node Navigation & Search** | `js/nodeNavigation.js`, `js/nodeSearch.js`, `js/nodeSearchMatch.js` | `nodeSearchMatch.js` is pure; canvas menu & `EnhUtils.Navigation.SearchNodes` command registered in `nodeNavigation.js` | `node tests/nodeSearch.test.mjs` |

## Code Style

### Python

- Module-level docstring explaining what the file does and where features originated
- Docstrings on all classes and public functions
- Type hints where practical (function signatures, dataclass fields)
- `from __future__ import annotations` is not used -- keep it simple
- Imports: standard library first, then third-party, then ComfyUI/local
- Use `@classmethod` for V3 node methods (`execute`, `define_schema`, `fingerprint_inputs`, `validate_inputs`)

### JavaScript

- JSDoc comments on all functions with `@param` and `@returns`
- Section headers use `// ── Section Name ──────────` (single-line box-drawing chars); major sections use `// ═══════════════════`
- `const` by default, `let` only when reassignment is needed, never `var`
- Arrow functions for callbacks and short lambdas
- `async/await` for ELK (which returns Promises), regular functions for everything else
- Defensive checks: `node.inputs || []`, `out.links?.length > 0`, etc.

### README

The README is for users, not a changelog. Keep the first look short:

- Each section: one or two plain sentences, a picture if there is one, and at most 3-4 bullets.
- Everything else (input/output tables, settings, keys, limitations, edge cases) goes in a collapsed `<details><summary>...</summary>` block, with a blank line after `<summary>` so the markdown renders.
- Describe what the user sees and does, not how it's implemented. Implementation notes belong in code comments/docstrings.
- A small tweak gets a word or a table row, or nothing at all. Don't add a sentence for every change.

## Key Gotchas

Cross-cutting ComfyUI quirks and repo-wide traps:

### Node Position Setter vs Index Mutation
The Nodes 2.0 Vue renderer tracks positions via a `pos` setter on `LGraphNode`. Always write `node.pos = [x, y]`, never `node.pos[0] = x; node.pos[1] = y` (mutating `_pos` directly bypasses the setter and desyncs the Vue DOM). Reading `node.pos[0]` is fine.

### Subgraph & Node ID Awareness
- `app.graph` is always the root graph; `app.canvas.graph` is the currently viewed graph (root or subgraph). Use `app.canvas.graph` for operations that should work inside subgraphs.
- Subgraph IO nodes (`graph.inputNode` id `-10`, `graph.outputNode` id `-20`) are NOT in `graph._nodes` -- they live directly on the `Subgraph` instance.
- `SubgraphNode.isVirtualNode` is `true` -- always check for subgraph containers *before* checking `isVirtualNode`.
- Group membership (`group.nodes` / `group._children`) is stale until `group.recomputeInsideNodes()` is called.
- ComfyUI uses three node ID forms: local `node.id`, execution ID (`"1:2:3"`), and locator ID (`"<uuid>:<localId>"`). Use `getUniqueIdFromNode(node)` from `js/utils.js` for execution IDs.
- **`node.id` is a string** (since Frontend 1.46, e.g. `"5"`, unassigned `"-1"`). Never strict-compare it against a `Number` -- always use `String(node.id)`.

### `node.badges` Reactivity (Nodes 2.0)
The `node.badges` API cannot be made reactive from external JS (the badges array isn't intercepted like widgets, bundled Vue refs are isolated from the host Vue runtime, and `usePartitionedBadges` closes over `nodeData`). For live badge updates on Nodes 2.0, use direct DOM updates via `[data-node-id]`, and never return `null` from a badge getter (both renderers crash -- return an empty `LGraphBadge({ text: "" })`).

### Server-Side Settings
ComfyUI settings (`addSetting`) are frontend-only; backend state pushed via `onChange` resets to defaults on server restart. When a tab stays open across a restart, only WebSocket `reconnected` fires (no page load, no `onChange`). Any setting that configures Python backend state must also be resent on `api.addEventListener("reconnected", ...)`, and its route handler must tolerate repeated identical values.

### Monitor Threading & Platform Quirks
- The monitor runs in a daemon thread; use `asyncio.new_event_loop()` per thread, **never** `asyncio.run()` (deadlocks with ComfyUI's main loop).
- Do not use `py-cpuinfo` (multi-second startup delay). Wrap every `pynvml` call in `try/except`, decode GPU names with `errors='replace'`, and respect `CUDA_VISIBLE_DEVICES`.

### Silent `ExecutionBlocker` in V3 Nodes
To block downstream execution *silently* from a V3 node, return it positionally: `io.NodeOutput(ExecutionBlocker(None))`. `io.NodeOutput(block_execution=None)` is treated as "no block" (only noisy blocks work via `block_execution=msg`, and noisy blocks stop auto-queue); returning a bare `ExecutionBlocker(None)` becomes a no-op. See `nodes/execution_gate.py`.

### Custom-Folder Image Allowlist
Custom-folder access is restricted by `allowed_folders.txt` (gitignored; template `allowed_folders.rename.txt`) and/or `ENHUTILS_ALLOWED_FOLDERS`. Never resolve custom-folder paths without going through `_resolve_folder` / `_resolve_folder_image` in `nodes/image_load_routes.py`. Use `node_helpers.pillow()` and `folder_paths` helpers for standard image loading.

## Adding New Features

### New Node

1. Create `nodes/my_node.py` using the V3 pattern (see `nodes/play_sound.py` for a minimal example)
2. Import in `nodes/__init__.py` and add to `ALL_NODES`
3. If it needs client-side JS, add `js/myNode.js` with `app.registerExtension`
4. Use `io.MatchType` for wildcard/passthrough inputs (not the old `AnyType(str)` hack)
5. Use `fingerprint_inputs` returning `float("NaN")` for nodes that must always re-execute
6. Add `search_aliases` in the schema for discoverability

### New Arrange Algorithm

1. Add `js/graphArrange<Name>.js` (pure, no `app` import; settings via `getSettings()`) and re-export from `js/graphArrangeLayout.js` (never import the barrel from a layout file). Register the menu entry in `js/graphArrange.js` wrapped in `withPreservedCenter()`
2. Use `sizeOf(node)` (never `node.size`), operate on `app.canvas.graph`, place every top-level group (including empty/unconnected ones), and call `positionSubgraphIO(graph)` before `graph.setDirtyCanvas(true, true)`
3. Export a `GroupEngine` for Arrange (Group) and follow the shared helpers in `graphArrangeGroups.js` / `graphArrangeFlow.js` / `graphArrangeFold.js`
4. Layouts must be idempotent -- add the new layout to `LAYOUTS` in `tests/graphArrange.test.mjs` and run `node tests/graphArrange.test.mjs`

### New Monitor Metric

1. Add collection logic in `monitor/hardware.py` or `monitor/gpu.py`
2. Add the field to `SystemStats` and `to_dict()`, and append to `self.history[key]` in `collector.py` `_poll_loop()`
3. Update `js/resourceMonitor.js` (create bar in `setup()`, update in WS listener, call `registerBarHover()`, add `EnhUtils.Monitor.Show*` setting) and add a CSS color class in `js/resourceMonitor.css`

## Dependencies

| Package | Required | Notes |
|---------|----------|-------|
| `psutil` | Yes | System monitoring |
| `nvidia-ml-py` | Optional | NVIDIA GPU monitoring -- provides `pynvml`; graceful fallback if missing (the PyPI package `pynvml` is a deprecated shim) |
| `Pillow`, `torch`, `numpy` | Yes | Bundled with ComfyUI |

Vendored JS libraries (`js/lib/`, no npm needed):
- `dagre.min.js` (0.8.5) -- Sugiyama layout, ~284KB
- `elk.bundled.min.js` (0.11.1) -- Eclipse Layout Kernel, ~1.5MB

## Reference

- [ComfyUI V3 Migration Guide](https://docs.comfy.org/custom-nodes/v3_migration)
- [ComfyUI Custom Nodes Walkthrough](https://docs.comfy.org/custom-nodes/walkthrough)
- [dagre Wiki](https://github.com/dagrejs/dagre/wiki)
- [ELK Documentation](https://www.eclipse.org/elk/reference.html)
- [ELK JSON Format](https://www.eclipse.org/elk/documentation/tooldevelopers/graphdatastructure/jsonformat.html)

### Source Packages

Features were drawn from these packages (rewritten and improved):
- [ComfyUI-Custom-Scripts](https://github.com/pythongosssss/ComfyUI-Custom-Scripts) by pythongosssss
- [ComfyUI-Crystools](https://github.com/crystian/ComfyUI-Crystools) by crystian
- [comfyui-profiler](https://github.com/aigc-apps/comfyui-profiler) by aigc-apps
