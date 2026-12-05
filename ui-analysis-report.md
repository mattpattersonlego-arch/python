# Shade Studio — UI and tool analysis (live app, v77)

**Method.** I ran the live app myself in headless Chromium, in 7 combinations: 1400x900 Simple/light, Advanced/light and Advanced/dark; 1024x768 Advanced; 390x844 Simple and Advanced; 844x390 Advanced. I measured every visible control on every tab, and read the source for behaviour I could not see by clicking. Two outside reviews (ChatGPT and Gemini, source-only) were cross-checked against the live file; their claims are marked **confirmed** or **not reproduced** below. I did not do touch-hardware testing, physical prints, or Bambu Studio import.

Automated results across all 7 combinations and every tab: **0 console or page errors, 0 duplicate IDs, 0 unnamed controls, 0 horizontal page overflow, 0 truncated labels.**

## 1. Summary

**Three biggest problems**
1. **Settings change silently.** Changing Printer clamps the height and resets the bed temperature with no message. Changing Pattern overwrites that pattern's tuned values with defaults. The plate-to-bed-temperature link is explained only in a tooltip.
2. **The last step of the workflow is out of the workflow.** Save for Bambu Studio, Save raw G-code and Copy design live in the Printability panel, not in a tab. The exported file needs a manual `.zip`/`.txt` extension rename (a limit of the artifact viewer). A first-timer has to find the buttons and then understand the rename.
3. **Touch and small-target density.** Sliders are 16 px tall, "More view options" is 22 px, the Watch pill is 23 px, and the top-down view has 58 controls under 24 px. Warning-coloured text is 4.34:1, just under AA.

**Three best things to keep**
1. The live preview and Printability verdict (OK/Watch/Fix with reasons), plus the print-progress scrubber.
2. The Shape/Surface/Print/Test tab flow, with Simple/Advanced hiding and one settings card per curve button.
3. The CAD-style spline and constraint tools, and the Test tab's three purpose-built calibrations.

## 2. Findings

Facts are **observed** (I saw or measured it) unless marked *inferred*.

| ID | Where (exact label) | Observed | Why it matters | Recommendation | Sev | Effort | Conf |
|---|---|---|---|---|---|---|---|
| F01 | Header → **Printer** select | The handler clamps `S.height` to the printer's build height and resets `S.bed` for the plate. It sets no status message and shows no diff. | A 210 mm shade becomes 180 mm on A1 mini with no explanation. | Status line plus Undo hint: "Height 210 → 180 mm (A1 mini limit). Bed set to 55 °C." | Major | S | High |
| F02 | Header → **Nozzle** | The status line names the reset, but not old → new values. | The user cannot tell what they lost. | List "Line width 0.45 → 0.62, layer 0.20 → 0.30…". | Minor | S | High |
| F03 | Surface → **Pattern** select | Choosing any pattern except Weave overwrites its settings with `patternDefaults(v)`. Switching Weave → Mesh → Weave loses the tuning. | Experimenting with patterns destroys work. | Remember each pattern's values in `S.tex[pattern]`, or say "restored defaults" in the status line. | Major | M | High |
| F04 | Printability → **Save for Bambu Studio** / **Save raw G-code**, Saving tip | The first file arrives as `.zip` and the second as `.txt`. The tip tells the user to delete the last extension. **Confirmed** (ChatGPT F01, Gemini F-02). | A manual step, and a likely abandonment point. | Put the instruction in a line directly under the buttons, with the target filename shown: "Rename `shade.3mf.zip` → `shade.3mf`". A real fix needs the viewer's download API to accept the extension. | Major | S | High |
| F05 | Save buttons location | The Save buttons sit in the Printability panel, below the fold on 1400x900 and under the tabs on phones. A user finishing step 4 has no "Next: Save". | Task 1 has a hidden last step. | Add a Next-step footer on the last tab, plus a compact Save button in the header or preview. | Major | M | Med (*inferred* from layout) |
| F06 | Guide next-step label | `label = {…calibrate: 'Calibrate'}` at the step navigation, while the tab is named **4 Test**. **Confirmed** (ChatGPT F06). | The word the user reads differs from the tab name. | Use "Test" everywhere; rename the internal key too. | Minor | S | High |
| F07 | **3 Print** tab name | The tab does not print or save. It holds speed, fan and temperature. | Beginners expect "Print" to export. | Rename to "Speed & temps", or move Save into the tab flow (F05). | Minor | S | Med |
| F08 | Header "Nozzle" vs Print "Nozzle temp" | Same word, two meanings. | Ambiguity when scanning. | "Nozzle size" in the header, "Nozzle temperature" in Print. | Minor | S | High |
| F09 | Warning text (`.verdict.warn`, **Watch** pill) | Contrast 4.34:1 at 10–13 px, in light mode. Disabled **↶ Undo** and **Same value** measure 1.77–3.3:1, which is exempt as disabled but hard to read. | Near-miss on AA for the most important status text. | Darken `--warn` text by about 8 %. | Minor | S | High |
| F10 | Sliders (`input[type=range]`: **Height**, **Centre hole**, **Base thickness**, **Print progress**) | The control box is 16 px tall (touch). | Hard to hit on phones. | Min 24 px (44 px with `pointer:coarse`). The wheel nudge and numeric fields exist, but touch still needs the slider. | Major | S | High |
| F11 | **More view options**, **Watch** pill, spline node circles | 22 / 23 / 9 px visible targets. The nodes have a larger `.hit` target, so they are fine. | Mis-taps on phone. | Raise summary and pill `min-height` to 32 px. | Minor | S | High |
| F12 | View cube | Canvas only. Not keyboard-operable (ChatGPT F08). **Confirmed** by source. | A keyboard-only user cannot change views. | The 3D canvas already has keys. Document them in the Tips text, or add a hidden button row. | Minor | M | Med |
| F13 | Strips preview | Two toggles (`strip-view`, `strip-view2`) control the same state. | Duplicate control. | Keep one, or bind them visibly. | Polish | S | High |
| F14 | **Top-down section** Points vs Spline | Both have Horizontal/Vertical (align vs tangent/constraint) and a "Points" word with two meanings. | Spoke count vs spline nodes confuses. | Rename spoke count "Outline points"; group buttons under "Align points" vs "Constrain nodes". | Major | S | High |
| F15 | **Polygon** Sides ± vs **Apply** | Sides applies instantly, yet the Apply button remains. | Unclear which is the commit. | Relabel Apply as "Reset to polygon". | Minor | S | Med |
| F16 | Plate → bed temperature | The change is stated only in the `title` tooltip and the Advanced-only bed row. Simple users never see it. | A silent coupling. | Add a one-line note under Plate in the machine panel. | Minor | S | High |
| F17 | Arch results table on phones | Wide table with its own horizontal scroll. | Hard to read. | Stacked cards under 600 px. | Minor | M | High |
| F18 | Kept results / My designs | Browser localStorage only. | Clearing site data loses calibration. | Add "Export results (.json)". | Minor | M | High |
| F19 | Temperatures | Defaults are PLA (220 °C / 65 °C), with no filament label. | Wrong for PETG. | Label the section "PLA defaults". | Minor | S | High |
| F20 | Tooltips | They rely on `title`, which does not work on touch. | Help is invisible on phones. | Tips toggle already covers it; make sure every `title`-only rationale has a Tips line. | Polish | M | Med |
| F21 | Reduced motion | CSS transitions are gated. The view-cube and scrub animations are JS-driven and ignore `prefers-reduced-motion`. **Confirmed** by source. | Motion sensitivity. | Skip `animateView` when the media query matches. | Minor | S | High |

**Claims from the other reviews that I could not reproduce**
- *X1 Carbon tested-flag mismatch (ChatGPT F07, Qwen F2):* **partly real.** v77 has `tested: true` for X1 Carbon and a sample 3MF. The static HTML note (`#printer-note`) still says the profile "has not been run on a printer yet". That note is hidden because of the flag, so users never see the contradiction. Owner action: confirm the flag is right (open question 7) and delete the stale text.
- *Qwen: "shift-drag to pan is impossible on mobile":* not reproduced. The canvas already supports two-finger pan and pinch zoom (preview interaction code). Only the Tips wording mentions Shift. Add a touch line to that text.
- *Qwen: base "8 layers = 1.6 mm":* true only at 0.2 mm layers. Make the Base note say mm and layers for the current layer height (new minor finding).
- *Qwen: star-shaped constraint has no feedback:* plausible but untested by me. Added to open questions.
- *"X1C export only raw G-code" (Gemini):* not in v77. X1C exports 3MF from its sample.
- *"editor-block above the tabs, mode buttons out of sync" (Gemini F-03):* not true since the v77 restructure. Each tab owns its curve buttons and cards.
- *"No light toggle" (Gemini):* correct, the app follows the OS theme only. This is a design choice, not a defect.

## 3. Task results

Times assume a competent first-timer, excluding printing.

| # | Task | Steps / failure points | Time | Result |
|---|---|---|---|---|
| 1 | First shade → saved file | Welcome → preset → tabs → verdict → Save. Fails: finding Save (F05), the extension rename (F04). | 4–6 min | **Pass with friction** |
| 2 | Change printer/nozzle | Header selects. Fails: silent height/bed change (F01), no before/after (F02). | 1–2 min | **Partial** |
| 3 | Reshape (rounded square, straight sides) | Advanced → Top → Spline → Start from Rounded square → Horizontal/Vertical tangents. Fails: two meanings of "Points" and of Horizontal/Vertical (F14). | 4–8 min | **Pass** (expert), **Partial** (novice) |
| 4 | Texture → open mesh | Surface → Texture → Pattern. Fails: settings lost on switch (F03). | 3–5 min | **Partial** |
| 5 | Slow speed at one height, more fan | Print → Advanced → Speed/Fan curve buttons → add node. Fails: curves are hidden in Simple, and global speed vs curve is not explained. | 2–4 min | **Pass** (Advanced) |
| 6 | Test band / strips / arch → use results | Test tab cards. Fails: preview mode silently switches (two strip toggles, F13), results are browser-local (F18), no stated order of tests. | 6–10 min | **Pass with friction** |
| 7 | Compare two designs | Pin → edit → dashed outline → Swap/Clear. Controls are hidden in "More view options" on phones. | 1–2 min | **Pass** |
| 8 | Recover from mistakes | Undo/Redo 150 steps plus autosave. Undo history is lost on reload (not stated). | 1–2 min | **Pass** |
| 9 | Phone | Preview pinned, tabs scroll. Fails: small targets (F10, F11) and `touch-action:none` in editors (a deliberate trade-off, no scroll lane stated). | 8–15 min | **Partial** |

## 4. Proposed information architecture

Keep all capabilities and the 4 tabs.
- **Header:** Start from · File · Undo/Redo · Machine · Simple/Advanced · Tips. **Add** a compact "Save" shortcut that scrolls to or triggers the export.
- **Machine:** the header selects stay. Add a "what changed" line (F01, F02, F16).
- **Preview column:** unchanged. Move the active colour legend out of "More view options" on phones.
- **Printability:** add a one-line rename hint under the Save buttons (F04).
- **1 Shape / 2 Surface / 3 Print / 4 Test:** unchanged contents.
  - Surface: remember settings per pattern (F03).
  - Print: rename the tab (F07).
  - Test: add a three-line "which test first" explainer (band → strips → arch).
  - Shape top-down: rename the duplicated Points and Horizontal/Vertical labels (F14).
- **End of Test tab:** a "Next: Save for Bambu Studio" footer button (F05).

## 5. Ten quick wins (impact per effort)

1. Status message on Printer change: height and bed (F01).
2. Rename-hint line under the Save buttons, with the target filename (F04).
3. "Calibrate" → "Test" in the step navigation (F06).
4. Remember settings per pattern (F03).
5. Nozzle status with old → new values (F02).
6. Slider hit areas ≥24 px, 44 px on coarse pointers (F10).
7. Rename "Points" and the duplicated Horizontal/Vertical labels (F14).
8. Darken warn text to ≥4.5:1 (F09).
9. Note under Plate about bed temperature (F16).
10. Skip view animations under `prefers-reduced-motion` (F21).

## 6. Accessibility and mobile appendix

- **Contrast:** Light/dark main and secondary text pass. Failures are the warn pill/verdict (4.34:1) and disabled states. Dark mode has fewer failures (1–2 per tab).
- **Names:** every interactive control has an accessible name in all 7 combinations.
- **Targets under 24 px (non-`.hit`):** about 7–15 per tab (sliders 16 px, summary 22 px, pills 23 px). The top-down editor has 58, mostly spline nodes and handles that have larger hit areas.
- **Keyboard:** tabs use arrow keys. Nodes and handles are focusable (`.hnd[data-i]`). The 3D canvas has keys. The view cube does not (F12).
- **Reduced motion:** CSS is gated, JS animations are not (F21).
- **Gestures:** editors use `touch-action:none`, so a drag on an editor never scrolls the page. Keep a visible scroll margin around editors, and say so in the Tips text.
- **Landscape phone (844x390):** no overflow and no truncation. Vertical space is tight, but the preview and controls remain reachable.
- **Not tested:** screen readers, real touch hardware, forced-colours mode, 200 % zoom.

## 7. Open questions

1. Can the viewer's download API be given real `.3mf`/`.gcode` names, or must the rename stay?
2. Should Save be reachable from every tab (header button), or only at the end of the flow?
3. Should pattern and base settings be remembered separately, or is "reset to defaults" intended?
4. Is mobile meant for full design, or for view-and-tweak?
5. Should undo history persist across reloads?
6. Is PLA-only the intended scope for temperatures?
7. Has the X1 Carbon profile really been printed? (`tested: true` vs stale "not run" note.)
8. What happens in the top-down editor when a drag would break the star-shaped rule? Is there visible feedback?

**Not testable here:** physical prints, Bambu Studio import of the 3MF, the untested printer profiles (X2D, P2S), touch hardware.
