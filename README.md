# tkribbon

**tkribbon** is an Office-style ribbon, docking panes and 100+ custom-drawn widgets for Tcl/Tk, written in C. It
runs on **Windows** and **Linux** (X11), in **Tcl/Tk 8.5, 8.6 and 9.0**, and in Python's tkinter. This repository
holds the releases: the libraries, Tcl/Tk runtimes with tkribbon inside, the Python packages and the demo programs.

<img src="screenshots/windows/demo-start.png" alt="tkribbon demo on Windows" width="800">

## License

tkribbon is **free for personal use**. Companies and other organizations, even for applications used only internally,
and individuals who make commercial products with it, need a paid license: **$199 per developer**, or **$990 for all
the developers of one company** (one legal entity). Both licenses have no time limit and include one year of updates,
and there is no fee for the copies of the applications you make with them.

Refunds: you can get a full refund, for any reason, within 30 days of purchase.

Buy a license at <https://shop.tcltk.co.kr/tkribbon/#pricing> (orders are handled by Paddle.com). If you are not sure
which license applies to you, ask in the [tkribbon group](https://groups.google.com/g/tkribbon).

The full terms are in the [license agreement](LICENSE.md).
The licenses of the third-party code in tkribbon are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

## New in 0.7.0

- **New widgets**: `rtk::gantt` (Gantt charts with a task table, summary tasks, links and bars moved with the
  mouse), `rtk::netgraph` (network graphs laid out by a force simulation), `rtk::mindmap` (mind maps edited with the
  keyboard and by dragging), `rtk::transferlist` (two lists with items moved across), `rtk::thumbview` (picture and
  PDF thumbnails), `rtk::iconpicker` (emoji and symbols) and `rtk::keyboard` (an on-screen keyboard).
- **PDF annotations**: highlights, underlines, notes, pen strokes and boxes, added with the mouse or by command and
  saved into the PDF; the viewer's mouse and key events reach your own bindings, and links of any scheme go to
  `-linkcommand`.
- **Smoother ribbon backstage** on Windows: it slides in and out, and a new page slides into place.
- **Drag and drop**: an Explorer-style picture of the dragged files on Windows, cursor-only drags and a preferred
  action; the find bar also searches text widgets, rich text editors, HTML views and PDF viewers.

## New in 0.6.0

- **A new package, `tkpdfview`**: `rtk::pdfview`, a PDF viewer drawn by PDFium (the PDF engine of Chrome): the
  pages one under the other, zoom and fits, rotation, text search with marked matches, text selection and copying,
  links, the outline, thumbnails, password-protected files and printing; `rtk::pdf` reads the text, pages and
  outline of documents without showing them. PDFium (`pdfium.dll`, `libpdfium.so`) comes in the library archives,
  the wheels and the demo programs; the tclkits do not include tkpdfview.
- **Printing**: `rtk::printer`, `rtk::printdoc` and `rtk::printpreview` lay out text, tables, pictures and drawings
  on pages, print them (Windows printer drivers, or `lp` on Linux), save them as PDF and show a preview.
- **Keyboard shortcuts** the user can change (`rtk::shortcut`), shown in menus, ribbon tooltips and the command
  palette; **settings** with defaults and a settings window (`rtk::preferences`); data grids, pivot tables and tree
  lists **exported** to CSV and Excel files (`rtk::export`).
- **High contrast**: the `highcontrast` theme, and the widgets follow the system's high contrast colors.
- **Languages**: the text the widgets show themselves in Korean, Japanese, Chinese (Simplified), German, French and
  Spanish (`rtk::locale`, `rtk::tr`).

## New in 0.5.1

- **Docking panes**: panes that cannot float (`-floatable 0`) or dock only on some sides (`-allowedsides`); Esc
  cancels a drag and Ctrl keeps a dragged pane from docking; buttons of your own on a pane's title bar
  (`titlebutton`); one pane zoomed to fill the dock (`zoom`, `-zoombutton`); a menu to show and hide the panes,
  also on a right-click (`menu`, `-menucommand`); `panesize`; and the `<<DockPaneState>>` event.
- **Ribbon**: Escape closes the group popup or gallery on top; a right-click menu over a popup no longer stops
  outside clicks from closing it.
- **Toolbar**: keyboard focus and keys (`-takefocus 1`, `focusitem`, `key`). **File browser**: a text color and
  a badge per item (`decorate`). **Command palette**: the scroll bar can be dragged.
- Fixes in the code editor: the Tcl lexer no longer starts a string at a double quote inside a braced word, and an
  editor without a lexer no longer keeps working at idle time.

## New in 0.5.0

- **A new package, `tkcanvas2d`**: `rtk::canvas2d`, a canvas with the commands of the Tk canvas that draws with
  antialiasing (Direct2D on Windows, Cairo on Linux): transparency, gradients, rounded rectangles, soft shadows and
  glows, a view that zooms and pans without changing the coordinates, and thousands of items moving at 60 frames
  a second.
- Arcs, SVG paths, windows and editable text as in the Tk canvas; items turned and scaled on their own, clipped to a
  rectangle, and highlighted under the pointer (`-activefill`); smooth animations (`animate`); minimaps that follow
  another canvas (`-source`); export to PNG, SVG and PDF.

## New in 0.4.1

- **Change marks in the code editor**: the lines added, modified and deleted since the file was loaded or saved,
  as bars in the gutter, with a list of the changes and a revert of each (`changebase`, `changelist`,
  `changerevert`).
- **Sticky scroll**: the first lines of the blocks you are inside (a proc, a class, a loop) stay at the top of the
  editor while you scroll (`::rtk::sci::stickyscroll`).
- Fix: copying from a document with Windows line ends no longer gives an empty line after every line elsewhere.

## New in 0.4.0

- **Seven dashboard widgets**: calendar heat maps (`rtk::calheatmap`), bar lists (`rtk::barlist`), category bars
  (`rtk::categorybar`), Sankey diagrams (`rtk::sankey`), status trackers (`rtk::tracker`), waffle charts
  (`rtk::waffle`) and activity feeds (`rtk::activityfeed`); progress bars in steps (`rtk::progressbar -segments`).
- **Ribbon**: live preview in galleries, color swatches on buttons, titled contextual tab sets, saving and restoring
  what the user changed (`layout`), a customize dialog (`rtk::ribboncustomize`), and a floating mini toolbar near the
  selection (`rtk::minitoolbar`).
- **Several monitors**: drop-down lists, menus, completion lists, tooltips and dialogs stay on the monitor they belong
  to (`rtk::monitorarea`).
- **Inline hints in the code editor**: parameter names and other short texts drawn inside a line, before a
  character, without being part of the document (`inlayset`).

## New in 0.3.1

- **Faster code editing in long files**: the Tcl code outline is read in C (about 25 times faster), the completion
  list costs a few milliseconds per key, and its document words are counted in C.
- **`rtk::startpage -image`**: a logo in the header band; frameless windows on Linux can be resized from their edges;
  the code outline lists XOTcl 2 and NX classes and methods.
- Fixes: `rtk::theme` no longer brings a frameless main window over an open dialog; `rtk::tkcon` has the theme's
  colors from the start.

## New in 0.3.0

- **Free for personal use, no time limit**: the 15-day trial of the earlier versions is gone.
- **Tclkits with tkribbon inside**: single-file Tcl/Tk 8.5, 8.6 and 9.0 runtimes for Windows and Linux with the four
  packages linked into the executable. `package require tkribbon` just works, with no DLLs or `.so` files beside it.
- **Libraries for your own Tcl/Tk on Windows** in a zip, as for Linux.
- **`rtk::themescope`**: a window keeps its own theme whatever the application's theme, for example a form designer
  showing a form the way the program will show it; **`rtk::ttktheme`**: the tkribbon ttk theme in the colors of any
  style; until a theme is chosen, the widgets use the system colors.
- **`rtk::inert`**: widgets that draw as usual but ignore the mouse and the keyboard, for form designers.
- **`rtk::dock -corners`**: choose which side owns each corner of the docking area.
- Scintilla editors can share a document; the code outline reads Tcl command by command, with more kinds of
  definitions; `-rowheight` for the file browser and the code outline.
- Fixes: a crash when copying from a widget that was never shown, Alt and key tips on Windows, and more.

## Download

Get the files from the [Releases](https://github.com/hanulso78/tkribbon-release/releases) page.

### For your own programs

| File | What it is |
|---|---|
| `tclkit-tkribbon-0.7.0-tcl<version>-win-amd64.exe` | A Tcl/Tk 8.5.19, 8.6.19 or 9.0.4 runtime with tkribbon inside, Windows 64-bit |
| `tclkit-tkribbon-0.7.0-tcl<version>-linux-x86_64.tar.gz` | The same for Linux x86-64 |
| `tkribbon-0.7.0-win-amd64.zip` | The libraries for your own Tcl/Tk on Windows: a `tkribbon/` folder to put on `auto_path` |
| `tkribbon-0.7.0-linux-x86_64.tar.gz` | The same for Linux |
| `tkribbon-0.7.0-py3-none-win_amd64.whl` | The library for Python's tkinter on Windows (Python 3.8 or newer): `pip install <file>` |
| `tkribbon-0.7.0-py3-none-manylinux_2_28_x86_64.whl` | The same for Linux |
| `tkribbon-0.7.0-docs.zip` | The manuals (Tcl and Python, one page per command or class, with pictures) and the example programs |

A tclkit runs a script (`tclkit-tkribbon-0.7.0-tcl9.0.4-win-amd64.exe myapp.tcl`), and an application can be
wrapped into it as with any tclkit to make a single-file program. On Linux, the 8.5 and 8.6 kits load Tk with
`package require Tk`.

### Demo programs

Each platform has the same two programs, which need nothing installed, not even Tcl/Tk:

- **tkribbon-demo**: one window with a ribbon, docking panes, a code editor, widgets, a data grid with 20,000 rows,
  charts, a setup wizard, and every example in tabs.
- **tkribbon-examples**: the examples launcher, with 122 small programs, one per widget or topic, grouped by topic
  with a filter box. Double-click one to run it in its own window.

| File | Notes |
|---|---|
| `tkribbon-demo.exe`, `tkribbon-examples.exe` | Windows 10 or 11, 64-bit; runs on Tcl/Tk 8.5 |
| `tkribbon-demo-tcl9.exe`, `tkribbon-examples-tcl9.exe` | The same programs on Tcl/Tk 9.0 |
| `tkribbon-demo-linux-x86_64.tar.gz` | Both programs for Linux x86-64 (glibc 2.28 or newer); runs on Tcl/Tk 9.0 |

### Windows

- The programs are not signed, so Windows SmartScreen may ask before starting them ("More info", then "Run anyway").
- On the first start a demo program unpacks its files into `%LOCALAPPDATA%\tkribbon-demo` (or `tkribbon-examples`).
  A tclkit unpacks only `WebView2Loader.dll`, into `%LOCALAPPDATA%\tkribbon`, the first time `rtk::html` is used.
  To remove them, delete those folders.

### Linux

```sh
tar -xzf tkribbon-demo-linux-x86_64.tar.gz
cd tkribbon-demo-linux-x86_64
./tkribbon-demo
./tkribbon-examples
```

- Built and tested on AlmaLinux 8; it should run on any x86-64 distribution with glibc 2.28 or newer (RHEL/Rocky 8+,
  Fedora, Debian 10+, Ubuntu 20.04+, and so on). Only the usual desktop libraries are needed: X11, Xft, fontconfig
  and freetype; `rtk::canvas2d` also uses Cairo and Pango, which every desktop has.
- It runs on X11 desktops and on Wayland desktops through XWayland.
- On the first start a demo program unpacks its files into `~/.cache/tkribbon-demo` (or `tkribbon-examples`). To
  remove them, delete those folders and `~/.config/tkribbon`.

## What is in tkribbon

| Package | What it adds |
|---|---|
| `tkribbon` | Ribbon (tabs, groups, galleries, quick access toolbar, key tips, contextual tabs, backstage, live preview, customize dialog, mini toolbar), drawn title bar and frameless windows, docking panes (tabify, split, float, auto-hide), dockable toolbars, menu bar and drawn menus, themes with DPI scaling, and widgets: buttons, line and masked edits, auto-completion, date and time edits, sliders, dials, ratings, color and font pickers, tree list, data grid, property grid, pivot table, spreadsheet, calendar scheduler, Gantt timeline and Gantt chart, Kanban board, network graphs, mind maps, node editor, diagram editor, photo editor, hex editor, rich text editor, Markdown viewer, terminal, chat view, map view, QR codes and bar codes, web view (WebView2 on Windows), task, input and progress dialogs, transfer lists, picture thumbnails, an icon picker, an on-screen keyboard, notification area (tray) icons, drag and drop, JSON and XML, saving and restoring the window arrangement; for dashboards: gauges, progress and activity rings, sparklines, key figure tiles, bullet and funnel charts, a date range picker, avatars, a page bar, calendar heat maps, bar lists, category bars, Sankey diagrams, status trackers, waffle charts, activity feeds, and data grid cells drawn as bars, sparklines, check boxes, badges and stars |
| `tkscintilla` | Scintilla code editor with ruler, minimap, find bar, diff view, code outline, autocomplete, inline hints, sticky scroll and change marks |
| `tkgraph` | Graphs and charts: lines, bars, pie, heatmap, polar, 3D surfaces, figures with several plots, export |
| `tkhtmlview` | HTML/CSS viewer: flex, grid, CSS variables, gradients, history, find, zoom, forms |
| `tkcanvas2d` | Antialiased canvas with the Tk canvas commands: alpha, gradients, shadows and glows, zoom and pan, per-item rotation, clipping, animations, minimaps, PNG, SVG and PDF export |
| `tkpdfview` | PDF viewer (PDFium): zoom and fits, rotation, search with marked matches, text selection, links, outline, thumbnails, annotations, printing |

### Tcl/Tk versions

tkribbon supports both Tcl/Tk 8.x and 9.x. Each library comes in two builds, and `package require` loads the one
that matches the running Tcl:

| | Tcl/Tk 8.5 and 8.6 | Tcl/Tk 9.0 |
|---|---|---|
| Windows | `tkribbon.dll`, `tkscintilla.dll`, `tkgraph.dll`, `tkhtmlview.dll`, `tkcanvas2d.dll`, `tkpdfview.dll` | `tcl9tkribbon.dll`, `tcl9tkscintilla.dll`, `tcl9tkgraph.dll`, `tcl9tkhtmlview.dll`, `tcl9tkcanvas2d.dll`, `tcl9tkpdfview.dll` |
| Linux | `tkribbon.so`, `tkscintilla.so`, `tkgraph.so`, `tkhtmlview.so`, `tkcanvas2d.so`, `tkpdfview.so` | `tcl9tkribbon.so`, `tcl9tkscintilla.so`, `tcl9tkgraph.so`, `tcl9tkhtmlview.so`, `tcl9tkcanvas2d.so`, `tcl9tkpdfview.so` |
| Tclkits | `tclkit-tkribbon-0.7.0-tcl8.5.19-...`, `tclkit-tkribbon-0.7.0-tcl8.6.19-...` | `tclkit-tkribbon-0.7.0-tcl9.0.4-...` |
| Python wheels | Used when tkinter runs on Tk 8.6 | Used when tkinter runs on Tk 9 |

The libraries use the stubs interfaces, so the 8.x build loads in any Tcl/Tk from 8.5 on and the 9.x build in any
Tcl/Tk 9.0. The examples are tested on Tcl/Tk 8.6 and 9.0, and the same scripts run on both.

### Commands

All commands live in the `rtk::` namespace:

```tcl
package require tkribbon

::rtk::theme darkgray
rtk::ribbon .r
.r tab add home -text Home
.r group add home g -text Greeting
.r item add g hello -text "Say hello" -command {puts "Hello, world!"}
pack .r -fill x
```

The same widgets are classes in Python:

```python
import tkinter as tk
import tkribbon as rtk

root = tk.Tk()
rtk.theme("darkgray")
ribbon = rtk.Ribbon(root)
ribbon.tab.add("home", text="Home")
ribbon.group.add("home", "greeting", text="Greeting")
ribbon.item.add("greeting", "hello", text="Say hello", command=lambda: print("Hello, world!"))
ribbon.pack(fill="x")
root.mainloop()
```

## Screenshots

The same demo on Windows 10 and on Linux (AlmaLinux 8, Tcl/Tk 9).

### Windows

**Code editor** (tkscintilla) with the ruler, minimap and margin tips

<img src="screenshots/windows/demo-editor.png" alt="Code editor on Windows" width="640">

**Dashboard example**: navigation view, tile dashboard, seven-segment clock, LEDs, ratings

<img src="screenshots/windows/demo-dashboard.png" alt="Dashboard on Windows" width="640">

**Graphs** (tkgraph): smooth lines with area fill, steps, zoom and crosshairs

<img src="screenshots/windows/demo-graph.png" alt="Graphs on Windows" width="640">

**Data grid** with 20,000 rows, grouping and filters

<img src="screenshots/windows/demo-data.png" alt="Data grid on Windows" width="640">

**Widgets** in the light theme

<img src="screenshots/windows/demo-widgets-light.png" alt="Widgets in the light theme on Windows" width="640">

**Examples launcher** (`tkribbon-examples.exe`)

<img src="screenshots/windows/examples.png" alt="Examples launcher on Windows" width="400">

### Linux

**Start page**

<img src="screenshots/linux/demo-start.png" alt="Start page on Linux" width="640">

**Code editor** (tkscintilla)

<img src="screenshots/linux/demo-editor.png" alt="Code editor on Linux" width="640">

**Dashboard example**

<img src="screenshots/linux/demo-dashboard.png" alt="Dashboard on Linux" width="640">

**Graphs** (tkgraph)

<img src="screenshots/linux/demo-graph.png" alt="Graphs on Linux" width="640">

**Data grid**

<img src="screenshots/linux/demo-data.png" alt="Data grid on Linux" width="640">

**Widgets** in the light theme

<img src="screenshots/linux/demo-widgets-light.png" alt="Widgets in the light theme on Linux" width="640">

**Examples launcher** (`tkribbon-examples`)

<img src="screenshots/linux/examples.png" alt="Examples launcher on Linux" width="400">

### Dashboard widgets

On Windows in the darkgray theme.

| | |
|---|---|
| Key figure tiles (`rtk::kpi`)<br><img src="screenshots/widgets/kpi.png" alt="kpi" width="400"> | Gauges (`rtk::gauge`)<br><img src="screenshots/widgets/gauge.png" alt="gauge" width="400"> |
| Bullet charts (`rtk::bulletchart`)<br><img src="screenshots/widgets/bulletchart.png" alt="bulletchart" width="400"> | Funnel chart (`rtk::funnelchart`)<br><img src="screenshots/widgets/funnelchart.png" alt="funnelchart" width="400"> |
| Date range picker (`rtk::daterange`)<br><img src="screenshots/widgets/daterange.png" alt="daterange" width="400"> | Activity rings (`rtk::activityrings`)<br><img src="screenshots/widgets/activityrings.png" alt="activityrings" width="400"> |
| Sparklines (`rtk::sparkline`)<br><img src="screenshots/widgets/sparkline.png" alt="sparkline" width="400"> | Progress rings (`rtk::progressring`)<br><img src="screenshots/widgets/progressring.png" alt="progressring" width="400"> |
| Avatars (`rtk::avatar`)<br><img src="screenshots/widgets/avatar.png" alt="avatar" width="400"> | Page bars (`rtk::pagination`)<br><img src="screenshots/widgets/pagination.png" alt="pagination" width="400"> |
| Calendar heat map (`rtk::calheatmap`)<br><img src="screenshots/widgets/calheatmap.png" alt="calheatmap" width="400"> | Sankey diagram (`rtk::sankey`)<br><img src="screenshots/widgets/sankey.png" alt="sankey" width="400"> |
| Bar list (`rtk::barlist`)<br><img src="screenshots/widgets/barlist.png" alt="barlist" width="400"> | Activity feed (`rtk::activityfeed`)<br><img src="screenshots/widgets/activityfeed.png" alt="activityfeed" width="400"> |
| Status tracker (`rtk::tracker`)<br><img src="screenshots/widgets/tracker.png" alt="tracker" width="400"> | Category bar (`rtk::categorybar`)<br><img src="screenshots/widgets/categorybar.png" alt="categorybar" width="400"> |
| Waffle chart (`rtk::waffle`)<br><img src="screenshots/widgets/waffle.png" alt="waffle" width="400"> | |

## Feedback

Questions, answers, comments and bug reports go to the [tkribbon group](https://groups.google.com/g/tkribbon)
(Google Groups).
