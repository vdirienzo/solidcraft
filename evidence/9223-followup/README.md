# Issue #9223 (follow-up) — the Cancel and the Undo, on the branch

Captured from the app's own window (1600x1000) under Xvfb, driven through the control channel
(`ui.editFeature`, `engine.execute`, `ui.click`, `ui.key`, `ui.text`, `ui.screenshot`), on the
branch `fix-9223-cancel-undo` (head `9a74f297e9`).

The design: a 2 × 3 × 4 mm box, a 30 × 20 mm rectangle extruded 10 mm ("Boss"), then the extrude's
editor is opened and a parameter `len` (20 mm) is added **while the editor is open**, and the
editor's Distance field is given the parameter's name.

## The Cancel

- **`cancel-01-editor-with-the-parameter.png`** — the extrude's editor is open, the parameter `len`
  (20 mm) has just been added while it was open (the Parameters panel lists it, "NAMED 1"), and the
  editor's Distance field holds the parameter's name (`len`; the viewport's own "Distance len"
  annotation says the same). The timeline is rolled back to the editor, so the extrude is not built
  yet: the design measures 24 mm³ (the box alone).
- **`cancel-02-after-cancel.png`** — after Cancel: **no error message anywhere** (the status line
  is clean and the message list is empty), the editor is closed, the edit is rolled back (the
  extrude is built again at its own 10 mm, so the design measures 6024 mm³ and not the 12024 mm³
  the parameter's 20 mm would give) and **the design keeps the parameter** `len` (20 mm), which the
  Parameters panel still lists.

## The Undo

- **`undo-00-after-ok.png`** — the state right after OK, for the reference of the next ones: the
  extrude is built at the parameter's 20 mm (12024 mm³) and the Parameters panel shows `len` with
  "Used by: 1", while the body `Other` is hidden (the visibility change made while the editor was
  open).
- **`undo-01-after-ok-and-undo.png`** — after the undo that reverts that visibility change: the
  body `Other` is shown again (the Browser's eye is open again and the box is back in the model)
  and **the design still holds the parameter** `len` (20 mm), which the Parameters panel still
  lists. The extrude is at its own 10 mm (6024 mm³) because the editor's own edit is the undo step
  just below the visibility change, so the first undo had already reverted it.
- **`undo-02-after-the-first-undo.png`** — the state after the first undo (the editor's edit is
  reverted: the extrude is at its own 10 mm, 6024 mm³) and the parameter `len` is **still there**
  (20 mm); the body `Other` is still hidden here, which is what the next undo reverts.

## The numbers these pictures stand on

The undo scenario, one undo at a time (the app names each step it undoes):

| step | what the app undid | the design measures | the parameters |
|---|---|---|---|
| after OK | — | 12024 mm³ (the extrude at `len` = 20 mm) | `len` = 20 mm |
| undo 1 | "Edit Feature" | 6024 mm³ (the extrude at its own 10 mm) | `len` = 20 mm |
| undo 2 | "Show/Hide" (the visibility change) | 6024 mm³ | `len` = 20 mm |
| undo 3 | "Add User Parameter" | 6024 mm³ | none |
| undo 4 | "Extrude" | 24 mm³ (the extrude rolled back) | none |

The cancel scenario: before the editor opens 6024 mm³ and no parameters; with the editor open
24 mm³ (the extrude rolled back) and `len` = 20 mm; after Cancel 6024 mm³, `len` = 20 mm, no error
message and no message at all.

The full state of every step (the volume, the parameters, the timeline, the status line and the
messages) is in `state-cancel.json` and `state-undo.json`.

## One note about the third picture

The undo that reverts the visibility change is the **second** one: the app's undo history puts the
editor's own edit (the extrude at `len`) above the visibility change. By then the parameter
survives — that is the fix — but nothing uses it any more ("Used by: 0"). The state in which the
extrude's distance *is* the parameter is the one right after OK, which is why `undo-00-after-ok.png`
is here too. This is the same order the fix's own test expects: 12024 → 6024 → 6024 mm³, with the
parameter in the design until the third undo.
