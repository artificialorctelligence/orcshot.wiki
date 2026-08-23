# Home

Welcome to the Orcshot wiki — supplementary reference material linked from the app's own Help dialog (Edit menu → Help).

## Tools and their sub-modes

Most tools in the toolbar do one thing. Three of them — Highlight, Obfuscate, and Crop — are actually a family of related sub-modes sharing one toolbar button and shortcut key; whichever sub-mode you used most recently is what pressing the button (or its key) brings back. Switch between a tool's sub-modes using the dropdown next to its style panel.

### Every tool, at a glance

| | Tool | What it does |
|---|---|---|
| ![Select](icons/select.png) | Select | Click a shape to select it, drag to move it, or drag on empty canvas to rubber-band select multiple shapes at once. |
| ![Rectangle](icons/rectangle.png) | Rectangle | Draws a rectangle (hold Shift for a square). |
| ![Ellipse](icons/ellipse.png) | Ellipse | Draws an ellipse (hold Shift for a circle). |
| ![Line](icons/line.png) | Line | Draws a straight line. |
| ![Freehand](icons/freehand.png) | Freehand | Draws a freehand line that follows your cursor, like a pen. |
| ![Arrow](icons/arrow.png) | Arrow | Draws a straight arrow pointing from where you start dragging to where you release. |
| ![Text](icons/text.png) | Text | Adds an editable text box. |
| ![Speech Bubble](icons/speech_bubble.png) | Speech Bubble | A textbox inside a speech bubble — like in comics. The tail begins where you start dragging. |
| ![Step Label](icons/step_label.png) | Step Label | Drops a numbered circle, auto-incrementing each time you add another — for labeling steps in a sequence. |
| ![Emoji](icons/emoji.png) | Emoji | Inserts an emoji as an editable, resizable shape — double-click it and use your system's emoji picker/keyboard to change which one. |
| ![Highlight](icons/highlight_group.png) | Highlight (H) | One button, four sub-modes — see below. |
| ![Obfuscate](icons/obfuscate_group.png) | Obfuscate (O) | One button, four sub-modes — see below. |
| ![Crop](icons/crop_group.png) | Crop (C) | One button, three sub-modes — see below. |
| ![Resize](icons/resize.png) | Resize (Z) | A whole-image effect, not a drawn shape — resizes the entire canvas. |

### Highlight (H)

| | Mode | What it does |
|---|---|---|
| ![Highlight](icons/highlight_text.png) | Highlight | Draws a solid highlighter-marker color over the selected area, like a highlighter pen — leaves the rest of the image untouched. |
| ![Spotlight Focus](icons/highlight_area.png) | Spotlight Focus | The opposite direction: brightens and blurs everything *outside* the selection, drawing attention to what's inside by dimming everything else. |
| ![Spotlight Colorize](icons/highlight_grayscale.png) | Spotlight Colorize | Same "outside" direction as Spotlight Focus, but desaturates everything outside the selection to grayscale instead. |
| ![Magnification](icons/highlight_magnify.png) | Magnification | Zooms in on the selected area in place, like a magnifying glass. |

### Obfuscate (O)

Redacts/hides the selected area. Listed here from most to least secure, matching the dropdown's own order:

| | Mode | What it does | Security |
|---|---|---|---|
| ![Solid Fill](icons/obfuscate_solid_fill.png) | Solid Fill | Completely replaces the area with a solid color (optionally with preset label text, e.g. "REDACTED"). Nothing about the original content can be recovered. | **Most secure** — recommended for anything sensitive |
| ![Color Scramble](icons/obfuscate_scramble.png) | Color Scramble | Replaces the area with synthetic noise matched to its overall color. Resists known reconstruction attacks (e.g. Depix), though a dominant hue may still be inferable. | Moderately secure |
| ![Pixelize](icons/obfuscate_pixelize.png) | Pixelize | The classic "pixelate" mosaic effect. | **Not secure** — reconstructable with publicly available tools (Depix, unredacter), even with this app's own noise hardening |
| ![Blur](icons/obfuscate_blur.png) | Blur | Gaussian blur. | **Not secure** — reconstructable with publicly available tools |

Pixelize and Blur are cosmetic, not real redaction — don't use them for anything you actually need to keep private. Solid Fill is the recommended choice whenever the content matters.

### Crop (C)

Unlike Highlight/Obfuscate, Crop is a whole-image transform, not a drawn shape — it changes the canvas itself.

| | Mode | What it does |
|---|---|---|
| ![Default](icons/crop_default.png) | Default | Keeps only the pixels inside your selection, discarding everything outside it — the usual "crop to this rectangle" behavior. |
| ![Vertical](icons/crop_vertical.png) | Vertical | Removes a full-height vertical band and splices the remaining left/right halves back together — useful for cutting an unwanted column out of the middle of an image without touching its edges. |
| ![Horizontal](icons/crop_horizontal.png) | Horizontal | Same idea, but removes a full-width horizontal band instead. |

## Destinations

After every capture, Orcshot shows a picker of what to do with it. Five destinations are always built in:

| Destination | What it does |
|---|---|
| Copy to Clipboard | Copies the image to the system clipboard. |
| Save | Silently saves to your configured screenshot folder (Preferences) with a timestamped filename. |
| Save As... | Opens a file chooser to save wherever you like. |
| Edit | Opens the image in Orcshot's own editor. |
| Print | Sends the image to a printer. |

You can also add your own **External Commands** — any program that should run against the captured image, e.g. an external editor, an optimizer, or an upload script. Manage these from Preferences → Destinations, which is split into two lists: **Default** (the five built-ins above, each with a checkbox to hide it from the picker) and **External** (your own commands, with Add/Edit/Delete).

### Adding an External Command

Clicking Add offers two modes:

- **Find App** searches your installed Snap, Flatpak, and natively-installed applications and fills in the command for you — pick a result, review the pre-filled fields, and save. This is the easiest way to add something like GIMP, Krita, or an image optimizer that's already on your system.
- **Add Command** is the plain form, for anything Find App won't cover — a script, or a program not discovered by the search (enter the command and, if needed, arguments; `{0}` in Arguments is replaced with the captured image's file path).

### Auto-detected apps

The first time Orcshot ever runs, it checks for LibreOffice, OpenOffice, Krita, and GIMP (via the same detection Find App search uses — native install, Snap, or Flatpak, whichever is newest if more than one is present) and adds any it finds as External Command destinations automatically, so they're available out of the box with no setup. This only happens once; deleting one of these afterward won't bring it back, and it never overwrites a command you've already added yourself under the same name.

## Why does the Wayland tray icon only have one click action?

On X11, Orcshot's tray icon supports separate left-click and right-click behavior: left-click starts a region capture immediately, right-click opens the full menu.

On Wayland, the tray icon uses a different underlying implementation with a real, well-known upstream limitation: once a menu is attached to the icon, every click — left or right — opens that same menu. There's no way to wire up a separate "click does X, right-click does Y" split the way X11 allows. This is documented upstream: [launchpad.net/bugs/1910521](https://bugs.launchpad.net/bugs/1910521).

This isn't a bug in Orcshot, and it isn't something fixable from this app's own code — it's a platform limitation of the tray-icon protocol itself on Wayland. If you want single-click region capture there, use the global hotkey instead (configurable in Preferences), which behaves the same way regardless of desktop environment.
