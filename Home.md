**English** | [Español](Home.es) | [Français](Home.fr) | [Deutsch](Home.de) | [Українська](Home.uk) | [हिन्दी](Home.hi) | [日本語](Home.ja) | [中文](Home.zh)

# Home

Welcome to the Orcshot wiki — supplementary reference material linked from the app's own Help dialog (Edit menu → Help).

## Installing

**From the PPA** (Ubuntu 24.04 LTS, Ubuntu 26.04 LTS, and Ubuntu-based distros like Linux Mint):

```
sudo add-apt-repository ppa:artificialorctelligence/orcshot
sudo apt update
sudo apt install orcshot
```

See the [main README](https://github.com/artificialorctelligence/orcshot#installing) for building from source instead.

## Capturing a screenshot

Orcshot captures via the tray icon's menu or global keyboard shortcuts — configurable in Preferences → General → Configure Hotkeys, and offered automatically the first time you launch Orcshot (Cinnamon only sets the shortcuts up for you; other desktops need to bind them manually in their own keyboard settings).

| Mode | Default shortcut | What it does |
|---|---|---|
| Capture Region | <kbd>Print</kbd> | Drag to select a rectangular area of the screen. |
| Capture Full Screen | <kbd>Ctrl</kbd>+<kbd>Print</kbd> | Captures everything, all monitors. |
| Capture Active Window | <kbd>Alt</kbd>+<kbd>Print</kbd> | Captures whichever window currently has focus. |
| Capture Window... | *(no default shortcut)* | Pick a specific window interactively, even one that isn't focused. |
| Repeat Last Region | <kbd>Shift</kbd>+<kbd>Print</kbd> | Re-captures the exact same screen area as your last Capture Region, without reselecting it. |

Every capture opens the destination picker (described [below](#destinations)) afterward — there's no mode that skips straight to one destination automatically.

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
| ![Highlight](icons/highlight_group.png) | Highlight (H) | One button, four sub-modes — [see below](#highlight-h). |
| ![Obfuscate](icons/obfuscate_group.png) | Obfuscate (O) | One button, four sub-modes — [see below](#obfuscate-o). |
| ![Crop](icons/crop_group.png) | Crop (C) | One button, three sub-modes — [see below](#crop-c). |
| ![Resize](icons/resize.png) | Resize (Z) | A whole-image effect, not a drawn shape — resizes the entire canvas. |

<a id="highlight-h"></a>
### ![Highlight](icons/highlight_group.png) Highlight (H)

The mode dropdown next to the style panel picks between these by name only - there's no separate icon per mode, just the one Highlight button shown above.

#### Sub-modes

| Mode | What it does |
|---|---|
| Highlight | Draws a solid highlighter-marker color over the selected area, like a highlighter pen — leaves the rest of the image untouched. |
| Spotlight Focus | The opposite direction: brightens and blurs everything *outside* the selection, drawing attention to what's inside by dimming everything else. |
| Spotlight Colorize | Same "outside" direction as Spotlight Focus, but desaturates everything outside the selection to grayscale instead. |
| Magnification | Zooms in on the selected area in place, like a magnifying glass. |

<a id="obfuscate-o"></a>
### ![Obfuscate](icons/obfuscate_group.png) Obfuscate (O)

Redacts/hides the selected area. Same as Highlight above, the mode dropdown shows names only, no per-mode icon.

#### Sub-modes

Listed here from most to least secure, matching the dropdown's own order:

| Mode | What it does | Security |
|---|---|---|
| Solid Fill | Completely replaces the area with a solid color (optionally with preset label text, e.g. "REDACTED"). Nothing about the original content can be recovered. | **Most secure** — recommended for anything sensitive |
| Color Scramble | Replaces the area with synthetic noise matched to its overall color. Resists known reconstruction attacks (e.g. Depix), though a dominant hue may still be inferable. | Moderately secure |
| Pixelize | The classic "pixelate" mosaic effect. | **Not secure** — reconstructable with publicly available tools (Depix, unredacter), even with this app's own noise hardening |
| Blur | Gaussian blur. | **Not secure** — reconstructable with publicly available tools |

Pixelize and Blur are cosmetic, not real redaction — don't use them for anything you actually need to keep private. Solid Fill is the recommended choice whenever the content matters.

<a id="crop-c"></a>
### ![Crop](icons/crop_group.png) Crop (C)

Unlike Highlight/Obfuscate, Crop is a whole-image transform, not a drawn shape — it changes the canvas itself. Same as above, the mode dropdown shows names only, no per-mode icon.

#### Sub-modes

| Mode | What it does |
|---|---|
| Default | Keeps only the pixels inside your selection, discarding everything outside it — the usual "crop to this rectangle" behavior. |
| Vertical | Removes a full-height vertical band and splices the remaining left/right halves back together — useful for cutting an unwanted column out of the middle of an image without touching its edges. |
| Horizontal | Same idea, but removes a full-width horizontal band instead. |

## Preferences

Reachable from the tray icon's own menu or the editor's Edit menu, split into five tabs:

- **General** — Language (see [Language](#language) below), icon size, launching Orcshot on startup, which external image editor to use, whether the editor asks to save before closing, hotkey configuration, and how often (if at all) Orcshot checks for updates in the background.
- **Capture** — whether the mouse cursor is included in captures, the magnifier shown while selecting a region, and the camera sound/notification played after a capture.
- **Output** — filename pattern (a mix of Greenshot-style `${...}` placeholders and strftime `%` codes — click the `?` button next to the field for the full list), the file counter, primary save format, whether the file path is copied to the clipboard after saving, save location, and JPEG/color-reduction quality settings.
- **Destinations** — see below.
- **Printer** — page layout (shrink/enlarge/rotate/center to fit, footer date/time), and color mode (full color, forced grayscale, or forced black/white).

<a id="destinations"></a>
### Destinations

After every capture, Orcshot shows a picker of what to do with it. Five destinations are always built in:

| Destination | What it does |
|---|---|
| Copy to Clipboard | Copies the image to the system clipboard. |
| Save | Silently saves to your configured screenshot folder (Preferences) with a timestamped filename. |
| Save As... | Opens a file chooser to save wherever you like. |
| Edit... | Opens the image in Orcshot's own editor. |
| Print | Sends the image to a printer. |

You can also add your own **External Commands** — any program that should run against the captured image, e.g. an external editor, an optimizer, or an upload script. Manage these from Preferences → Destinations, which is split into two lists: **Default** (the five built-ins above, each with a checkbox to hide it from the picker) and **External** (your own commands, with Add/Edit/Delete).

#### Adding an External Command

Clicking Add offers two modes:

- **Find App** searches your installed Snap, Flatpak, and natively-installed applications and fills in the command for you — pick a result, review the pre-filled fields, and save. This is the easiest way to add something like GIMP, Krita, or an image optimizer that's already on your system.
- **Add Command** is the plain form, for anything Find App won't cover — a script, or a program not discovered by the search (enter the command and, if needed, arguments; `{0}` in Arguments is replaced with the captured image's file path).

#### Auto-detected apps

The first time Orcshot ever runs, it checks for LibreOffice, OpenOffice, Krita, and GIMP (via the same detection Find App search uses — native install, Snap, or Flatpak, whichever is newest if more than one is present) and adds any it finds as External Command destinations automatically, so they're available out of the box with no setup. This only happens once; deleting one of these afterward won't bring it back, and it never overwrites a command you've already added yourself under the same name.

## Saving and reopening your work

Saving as `.orcshot` keeps every shape you've drawn as its own editable layer, not a flattened image — reopening it (File → Open, or double-clicking the file in your file manager) picks up right where you left off. Saving as PNG/JPEG/etc. instead flattens everything into a plain image with no further editing possible.

<a id="language"></a>
## Language

Orcshot is available in English, Spanish, French, German, Ukrainian, Hindi, Japanese, and Chinese. By default it follows your system's own language setting - no configuration needed.

To use a different language than your system default (or to force English on a non-English system), pick one explicitly from Preferences → General → Language. Orcshot will prompt you to restart to apply it. On Wayland, the tray icon's own menu is translated too, following that same Preferences choice, independent of your system's language.

Want to fix a translation or add a new language? See [TRANSLATING.md](https://github.com/artificialorctelligence/orcshot/blob/main/TRANSLATING.md) in the repo — no programming or source code required.

## Why does the Wayland tray icon only have one click action?

On X11, Orcshot's tray icon supports separate left-click and right-click behavior: left-click starts a region capture immediately, right-click opens the full menu.

On Wayland, the tray icon uses a different underlying implementation with a real, well-known upstream limitation: once a menu is attached to the icon, every click — left or right — opens that same menu. There's no way to wire up a separate "click does X, right-click does Y" split the way X11 allows. This is documented upstream: [launchpad.net/bugs/1910521](https://bugs.launchpad.net/bugs/1910521).

This isn't a bug in Orcshot, and it isn't something fixable from this app's own code — it's a platform limitation of the tray-icon protocol itself on Wayland. If you want single-click region capture there, use the global hotkey instead (configurable in Preferences), which behaves the same way regardless of desktop environment.
