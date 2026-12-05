# Prompt: in-depth UI and tool analysis of Shade Studio

You are a senior UX researcher with CAD-tool interaction design experience and working knowledge of FDM 3D printing (Bambu Lab printers, spiral/vase-mode printing). Do a rigorous, evidence-based analysis of the web app described below. The goal: every interaction, from the first screen to the saved file, should be easy to use and make logical sense to (a) a first-time maker and (b) an experienced user tuning a print.

## The app
**Shade Studio** is a single-page web app (one HTML file) that designs a 3D-printable lampshade and writes the print file (G-code / Bambu Studio 3MF) for Bambu Lab printers (A1 mini, A1, X1 Carbon, X2D, P2S) with 0.4, 0.6 or 0.8 mm nozzles. Shades are printed as one continuous spiral wall, so the wall is a function of height. Live URL (may need the file instead): https://claude.ai/artifact/9ThTQYgQnqEKw8rPSdL7Lq. If you cannot open it, ask for the HTML file or screenshots and say what you could not verify.

### Screen inventory (cover all of it)
- **Header:** Start from (presets) menu; File menu (open/save design, Show guide, "My designs" library); Undo/Redo; machine group (Printer, Nozzle, Plate, Layer; folds to one line on phones); Simple/Advanced switch; Tips toggle.
- **Left column:** 3D preview (colour modes Overhang/Wall/Glow, Speed/Flow in Advanced; orbit around the cursor; view cube with orthographic flat-on faces and perspective for 3D views; pan/zoom/Fit; print-progress scrubber with Play; legend; "Pin this design" compare with a dashed outline and table; More view options; Strips preview). **Printability** panel: verdict banner, check messages (OK/Watch/Fix), stats, Save for Bambu Studio / raw G-code / copy design, status line.
- **Right column tabs (1 Shape, 2 Surface, 3 Print, 4 Test):**
  - *Shape:* side-profile curve editor and top-down section editor (Points mode; Spline mode with nodes, handles, node types, horizontal/vertical tangents, alignment constraints, starter shapes), planes, symmetry/mirror/align tools, Height, Base (solid/spider/magnet web, base thickness).
  - *Surface:* curve buttons Ripples / Line width / Texture, each showing its curve plus only its settings card (ripples, line-width variation, wall patterns incl. open mesh with its own settings).
  - *Print:* Speed, Cooling, Temperatures and detail, Warnings; Speed and Fan curves (Advanced).
  - *Test:* test band, test strips (sweeps), arch test for open mesh with measured-height results and a kept-results library.
- **Curve/node tools (side views):** drag nodes and handles; node types Auto/Smooth/Symmetric/Corner; Vertical tangent; tangent along neighbouring line; lock; numeric position; pick-nodes constraints (same value, parallel tangents, even spacing); gradient presets; zoom/pan.
- **Cross-cutting behaviour:** Simple vs Advanced hiding; Tips (explanations); first-run welcome card; mouse wheel nudges any slider (Shift = x10); undo/redo history; autosave in browser; nozzle change resets nozzle-dependent defaults; responsive layouts (wide, tablet, phone portrait with pinned preview, phone landscape).

### Known design constraints (do not flag as bugs; do flag if poorly explained)
- The side profile is a function of height: no overhangs, no horizontal tangents.
- The top-down outline must stay star-shaped around the centre.
- Open-mesh strands/joints/laps are a spiral, so "lap", "cell", "joint", "strand" are domain terms.
- Printer profiles marked "untested" are built from sample slices and have not been run.

## Method
1. **Heuristic evaluation** against Nielsen's 10 heuristics, plus CAD-tool conventions (selection, handles, constraints, orbit/pan/zoom, view cube) and WCAG 2.1 AA.
2. **Cognitive walkthroughs** of these tasks, noting every step, decision point, ambiguity and likely error: (1) first-time user makes a shade and saves a printable file; (2) change printer/nozzle and understand what changed; (3) reshape the outline in side and top views, including a rounded square with straight sides; (4) add a texture, then an open mesh; (5) slow the speed at one height and raise the fan; (6) run the test band, test strips and arch test and use the results; (7) compare two designs; (8) recover from a mistake (undo, reload, bad input); (9) do the above on a phone.
3. **Control-by-control audit:** for every control record label, placement, default, units, range, feedback, tooltip/Tips text, keyboard and touch access, and what happens when it is wrong or disabled.
4. **Information architecture review:** grouping, naming, order, progressive disclosure, duplicated or orphaned controls, and anything that needs scrolling to find its effect.
5. **Consistency review:** terminology, units, capitalisation, icon/label patterns, behaviour of similar controls across tabs and between side and top editors.
6. **Domain correctness:** are labels, warnings, defaults and advice correct and safe for a 3D-printing audience (for example temperatures, flow limits, retraction, plate names)?
7. Test **Simple and Advanced**, **light and dark**, and viewports **1400x900, 1024x768, 844x390 (landscape phone), 390x844 (portrait phone)**.

## Deliverable
Produce, in this order:
1. **Summary** (10 lines): the three biggest problems and the three best things to keep.
2. **Findings table**, one row per issue: ID | Where (tab/control, exact label) | Observed (what you saw or did) | Why it matters (user impact) | Recommendation | Severity (Blocker/Major/Minor/Polish) | Effort (S/M/L) | Confidence (High/Med/Low). Separate **observed** facts from **inferred** guesses.
3. **Task results:** for each walkthrough, steps, time estimate, failure points, and a pass/fail.
4. **Proposed information architecture:** a map of tabs/panels/cards with what moves where and why. Keep every existing capability; do not propose a visual rebrand.
5. **Quick wins:** the 10 changes with the best impact per effort.
6. **Accessibility and mobile appendix:** contrast, focus order, target sizes, labels for screen readers, reduced motion, gesture conflicts (touch drag vs page scroll), keyboard-only operation.
7. **Open questions** for the product owner, and anything you could not test.

## Rules
- Cite exact labels and steps so a developer can reproduce each finding. No invented features. Prefer a few well-evidenced findings over a long speculative list.
- Where you recommend a change, say what the user would see and what they would do differently.
- Flag any place where a control's effect is not visible near the control, any setting that silently changes another, and any destructive action without undo.
