# Design Notes & Rejected Approaches

Non-obvious rationales, "do not simplify" constraints, and approaches that were tried and rejected. Organized by subsystem so you can read only the relevant section before changing a feature — keeping `AGENTS.md` concise and code files free of history logs.

---

## Resource Monitor — Menu-Row Bar Layout

The monitor root (`#enhutils-monitor-root` in `js/resourceMonitor.css`) is inserted into `app.menu.element` (`div.flex.gap-2.mx-2`, `width: fit-content`), a horizontal flex row inside ComfyUI's top-right action card. Several CSS rules look over-engineered but are required for Chromium's flex layout in that row (verified in headless Chromium against the frontend DOM — **do not simplify**):

- **Height comes from siblings (`min-height: 28px` on the root):** `app.menu.element` has no height of its own; the root stretches to the tallest sibling button group. If no other extension adds legacy menu buttons, the row collapses to 1px (GitHub #4/#6). `min-height` must stay on the root, not individual bars, so wrapped rows still share the row height.
- **Wrapping squashes rows (inline `minWidth` from JS):** The root is the only shrinkable item in the card, so flex will otherwise shrink it to one bar per row and split the ~40px row height across every row. `resourceMonitor.js` sets `root.style.minWidth` from the visible bar count so it never wraps past `MAX_ROWS`.
- **`flex-basis` must be `0`:** Chromium's intrinsic min-content for the card uses each item's flex *base* size, not its `min-width`. With `flex-basis: auto`, the card cannot shrink below ~4 bars even when `min-width` allows 3 (causing early viewport overflow), and the shrink phase shrinks sibling `.comfyui-button-group`s (whose `overflow: hidden` zeroes their auto min-width), clipping their buttons.
- **`flex-grow` must be `1000000`:** With basis `0`, the root's entire width is "free space", and other extensions place `flex: 1 1 auto` items in the same row (e.g. rgthree's button group). `flex-grow: 1` splits that space 50/50 and traps the root at its `min-width`; even `999` leaks ~0.4px, enough to wrap the last bar at exact single-row width. Hence `flex: 1000000 1 0`.
- **Legacy vertical menu:** When `Comfy.UseNewMenu = Disabled`, `.comfy-menu` is a vertical column where `flex-basis: 0` would collapse height; `positionMonitor()` adds `.enhutils-legacy-menu` (`flex: 0 0 auto`) to opt out.

---

## Graph Arrange — Layout & Rejected Approaches

The three layouts deliberately serve different goals: **Quick** = columns (inputs left, narrowing right), **Smart** = one straight start-to-finish line, **Advanced** = compact.

### ELK Top-Level & Port Choices (`graphArrangeAdvanced.js`)
- **Do not use ELK `INCLUDE_CHILDREN` for top-level layout:** It disables component packing, causing unlinked groups to stack into a single long column. Keep the two-pass design (ELK per group, then top-level block layering + row wrapping).
- **Model order option:** Set only `elk.layered.considerModelOrder.components: MODEL_ORDER`, not `.strategy` (which made model order compete with crossing minimisation).
- **TB ports:** Top-to-bottom (`DOWN`) layout omits `FIXED_POS` ports because side slots under vertical layering produce diagonal staircases.

### Row Wrapping & Folding (`graphArrangeWrap.js`, `graphArrangeFold.js`)
- **No "snake" (alternating direction) rows:** Every row runs with the flow and restarts at the beginning. Alternating backwards rows made every link enter from the far side and, in TB, dropped single groups to the bottom of their column.
- **No column-band wrapping for LR or TB:** Because node slots live on the left/right sides, running flow down a column causes *every* link to loop back, not just row ends. Rows always read left-to-right like text (TB groups that are too tall re-layout as LR first, then stack as LR rows).
- **No UI setting for `wrapTrigger`, `wrapAspect`, or `tbAlign`:** A shape/trigger dropdown was tried and removed — users expect a UI setting to act on every long group, whereas each wrap handles only one direction. Keep them as `DEFAULTS` settings-source params for tests (`wrapTrigger: Infinity`).
- **`chooseWrap` aspect & tie-breaking:** Wrapping preserves the content's existing orientation (too tall → 9:16, too wide → 16:9) regardless of flow direction; forcing per-direction targets flipped tall LR stacks into wide multi-column blocks with more link crossings. Among splits with the same line count and width/height, only the shortest competes — otherwise ragged `4/4/1` splits beat even `3/3/3` splits (an earlier "smallest area per line count" rule also discarded better splits of other widths).

### Flow Order, Bridges & Loops (`graphArrangeFlow.js`)
- **Paths through another group are not bridges:** Only paths through *ungrouped* nodes count as bridge links. Treating detours through other groups as bridges broke hub groups (e.g. a settings group whose values return via Gets later), pushing returning chains into late columns with large empty gaps.
- **Sort chains, not individual nodes:** Sorting every node by whole-graph flow was tried and scattered Gets around their consumers while moving chains unnecessarily. Sort whole chains (`sortChainsByFlow`) and preserve internal order.
- **Weighted cycle breaking:** Groups are atomic blocks, so one back-reference from an early group creates a block-level cycle. An earlier "fewest inputs" rule pushed whole early groups to the end; breaking cycles by edge weight (`out - in` / `acyclicer: "greedy"`) keeps them in place.

### Nested Groups & Arrange (Group) (`graphArrangeGroups.js`, `graphArrangeSingleGroup.js`)
- **Bottom-up rigid blocks (not flattening):** Earlier layouts flattened nested groups into the outermost group and re-fitted inner frames afterwards, which scattered members and caught unrelated nodes inside inner frames.
- **Pairwise `pushAlong` (not a vertical cut line):** For Arrange (Group)'s `makeRoom`, a "push everything right of a line" rule was rejected because staggered groups of different heights straddle any vertical line. Pushing only items overlapped by the grown frame (or an already-pushed item wholly before them) preserves pre-made free space and leaves unrelated items untouched.

---

## Flow Visualizer — Design Decisions

- **Mark gating nodes generically; don't guess intent or interpret switch values:** Typical ComfyUI installs have many non-switch lazy nodes (e.g. PromptStash, VRGDG chunk nodes). Only nodes with 2+ connected lazy inputs guarantee requesting a branch (`willRun` intersection); a single lazy input guarantees nothing.
- **Unknown dynamic/autogrow inputs are treated as optional:** Prevents false-positive "invalid" greying on working workflows whose inputs are added at runtime and absent from `nodeData.input.required`.
- **Greyed-node outline alpha (`GREY_OUTLINE_ALPHA = 0.15`):** A brighter grey border read visually as "highlighted", indistinguishable from a selected greyed node.
- **Replay timing floors never shrink:** Only the log-scaled extra hold time compresses to `EnhUtils.Flow.ReplayDuration`. Travel time and `ReplayMinNodeMs` floors stay intact so fast nodes remain visible even on large workflows (intentional per user feedback).
- **Tooltip anchoring:** Node badge tooltips anchor above the node's top-left (or below if clipped) rather than at the cursor so large cursors don't obscure them. Replay-bar bracket tooltips still follow the cursor.
