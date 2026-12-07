<p align="center">
  <img src="docs/assets/app-icon-256.png" width="128" height="128" alt="MD Viewer app icon">
</p>

<h1 align="center">MD Viewer</h1>

<p align="center">
  <b>A free Markdown viewer for macOS and Windows, made for the plans AI agents write and for Obsidian vaults.</b>
</p>

<p align="center">
  English | <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MDViewer.dmg"><b>⬇&nbsp; Download MD Viewer for macOS</b></a>
</p>

<p align="center">
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-x64-setup.exe"><b>⬇&nbsp; Download MD Viewer for Windows (x64)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-arm64-setup.exe"><b>Windows (ARM64)</b></a>
</p>

<p align="center">
  <img alt="macOS 14 or later" src="https://img.shields.io/badge/macOS-14%2B-1f2328?logo=apple&logoColor=white">
  <img alt="Apple silicon and Intel" src="https://img.shields.io/badge/Apple%20silicon%20%26%20Intel-universal-1f2328">
  <img alt="Signed and notarized by Apple" src="https://img.shields.io/badge/signed%20%26%20notarized-Apple-1f2328">
  <img alt="Windows 10 and 11, x64 and ARM64" src="https://img.shields.io/badge/Windows-10%20and%2011%2C%20x64%20and%20ARM64-1f2328">
  <img alt="Free" src="https://img.shields.io/badge/price-free-2da44e">
</p>

<p align="center">
  <b>macOS:</b> macOS 14 or later · Apple silicon and Intel · App Sandbox, Developer ID signed and notarized by Apple<br>
  <b>Windows:</b> Windows 10 or 11 · x64 and ARM64 · installer or portable build · <a href="#windows-protected-your-pc-smartscreen">not code-signed yet</a><br>
  Free, no account, works offline
</p>

<p align="center">
  <img src="docs/screenshots/hero-en.png" width="900" alt="MD Viewer showing an AI-written migration plan in Pages mode with page thumbnails and glass tabs">
</p>

<p align="center">
  <a href="#why-md-viewer">Why</a> ·
  <a href="#features">Features</a> ·
  <a href="#install">Install</a> ·
  <a href="#install-on-windows">Windows</a> ·
  <a href="#folder-access">Folder access</a> ·
  <a href="#keyboard-shortcuts">Shortcuts</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="docs/USAGE.md">Usage guide</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Why MD Viewer

- **Read what agents write, while they write it.** Plans, specs and architecture notes from AI coding agents are Markdown. MD Viewer follows the file as the agent edits it, shows what changed, lets you comment on any passage, and hands those comments back to the agent as a ready-made prompt.
- **Made for Obsidian vaults.** Open any note or folder and get wikilinks, embeds, callouts, properties, backlinks, tags, quick switching, vault search and canvases, without starting Obsidian.
- **Local and offline.** On the Mac a native SwiftUI app, a download of about 13 MB, no Electron. On Windows the same viewer is built on Electron and carries its own copy of Chromium, so the download is larger (about 110 MB). No account. Mermaid, KaTeX and everything else are bundled, so it works fully offline.
- **Free and private.** No ads, no telemetry, no subscription. Your documents stay on your computer. On the Mac, MD Viewer runs in the macOS App Sandbox: it can only read what you open or allow (see [Folder access](#folder-access)). Windows has no such sandbox: there MD Viewer reads only what you open and the files a document links to, and the app, not Windows, enforces that limit. See [PRIVACY.md](PRIVACY.md).

## Features

Shortcuts in this section are the Mac ones; on Windows they use Ctrl and Alt (see the [Windows shortcut table](docs/USAGE.md#keyboard-shortcuts-on-windows)). The screenshots show the Mac version unless they say Windows.

### Reading

#### Pages and thumbnails

Pages mode lays your document out as A4 pages, the way Preview does, with page thumbnails and a clickable Contents list on the left. Headings and small blocks are never split across pages, and a tall table continues on the next page with its header row repeated. Switch between Pages and Flow with **⌃⌘1** and **⌃⌘2**; show Thumbnails with **⌥⌘1** and Contents with **⌥⌘2**.

<p align="center">
  <img src="docs/screenshots/pages-en.png" width="860" alt="Pages mode with the second page selected in the thumbnail strip">
  <br><sub>Pages mode: A4 pages, thumbnails on the left, page counter and zoom at the bottom.</sub>
</p>

#### Flow and Contents

Flow reflows the text to the window width, which is better for long reading and narrow windows. The Contents sidebar lists every heading; click one to jump there. Zoom with **⌘+** and **⌘−**, reset with **⌘0**, and set your default in Settings.

<p align="center">
  <img src="docs/screenshots/flow-en.png" width="860" alt="Flow mode showing a Mermaid diagram and a table, with the Contents sidebar open">
  <br><sub>Flow mode with the Contents sidebar. The current section is highlighted as you read.</sub>
</p>

#### Light and dark

Choose Light, Dark or System from **View ▸ Theme**. Exporting a PDF uses the selected theme; printing uses a light theme by default so that dark-theme documents print legibly (see [Printing](#print-and-export-pdf)).

<p align="center">
  <img src="docs/screenshots/themes-en.png" width="860" alt="The same document shown half in the light theme and half in the dark theme">
  <br><sub>The same window in the light theme (left) and the dark theme (right).</sub>
</p>

### Rich content

#### Markdown, Mermaid, KaTeX and code

MD Viewer renders GitHub Flavored Markdown (tables, task lists, strikethrough, autolinks), footnotes, alerts such as `> [!NOTE]`, a front matter card, heading anchors, emoji shortcodes, relative images and syntax highlighting for about 190 languages. **Mermaid** diagrams and **KaTeX** math are drawn offline, and they are loaded only when a document actually contains them.

<p align="center">
  <img src="docs/screenshots/render-en.png" width="860" alt="A Mermaid flowchart, a KaTeX formula and a highlighted TypeScript code block in the dark theme">
  <br><sub>A Mermaid flowchart, a KaTeX formula and highlighted code in one document (dark theme).</sub>
</p>

#### ASCII diagrams become drawings

AI agents love to sketch architecture with plain-text boxes and arrows. MD Viewer redraws ASCII and Unicode box diagrams as crisp vector graphics: unbroken lines, rounded corners and real arrowheads, in the light or dark theme. In Flow each diagram card has a **Diagram | Text** switch, and in a PDF the diagram text stays selectable and searchable. If the app is not confident that a block is a diagram, it leaves the block exactly as written.

<p align="center">
  <img src="docs/screenshots/ascii-en.png" width="860" alt="The same ASCII box diagram shown as plain text above and as a vector drawing below">
  <br><sub>Top: the original ASCII text (the Text switch). Bottom: the same block redrawn as a diagram.</sub>
</p>

#### Obsidian notes

MD Viewer reads Obsidian's Markdown dialect by default: `[[wikilinks]]` (with labels, headings and block references), `![[embeds]]` of notes, headings, blocks and images, callouts (13 types, foldable, nested), a **Properties** card with tag and alias chips, `#tags`, `==highlights==`, `%%hidden comments%%`, `^block-ids`, custom task states such as `- [/]` and `- [-]`, and Obsidian line breaks. Prefer plain GitHub rendering? Switch to the **GitHub** dialect in Settings and open documents update immediately.

<p align="center">
  <img src="docs/screenshots/obsidian-en.png" width="860" alt="An Obsidian note with a Properties card and callouts, with the Links sidebar showing backlinks and outgoing links">
  <br><sub>A note with a Properties card and callouts. On the left, the Links sidebar lists backlinks and outgoing links.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/obsidian-body-en.png" width="860" alt="The same note scrolled down: custom task states, a highlight and an embedded section">
  <br><sub>Further down the same note: custom task states, a ==highlight== and an embedded section.</sub>
</p>

### Workspace

#### Glass tabs and Split View

Documents open in tabs on a glass strip. Put two documents (or the same document twice) side by side with **⌥⌘O**, or drag a tab onto a pane. Scroll syncing (**⌃⌘Y**) keeps both panes on the same heading, so it is easy to compare a translation with the original or a new plan with the old one. Each pane has its own zoom and its own sidebar, mirrored toward the outer edge of the window. Move a tab to its own window with **Window ▸ Move Tab to New Window**, and switch tabs with **⌘1** to **⌘9** or **⇧⌘[** and **⇧⌘]**.

<p align="center">
  <img src="docs/screenshots/tabs-en.png" width="860" alt="Three document tabs on a glass tab strip">
  <br><sub>Tabs on a glass strip.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/split-en.png" width="860" alt="Split View with an English and a Turkish version of the same document scrolled to the same heading, and the sidebar on the right edge">
  <br><sub>Split View with scroll syncing: both versions follow the same heading. The sidebar of the active pane sits on the outer edge.</sub>
</p>

#### Folders, vaults, links and tags

**Open Folder…** (**⇧⌘O**) lists the folder's Markdown files in the **Files** sidebar (**⌥⌘3**). You choose the folder in the standard macOS panel, which is also how MD Viewer gets permission to read it, and MD Viewer remembers it. The list updates live, and favorite and recent folders are one click away. Click a file for a new tab, **⌥-click** for the right pane, **⌘-click** for a new window.

When you open a note that belongs to an Obsidian vault, MD Viewer offers once to index the folder. A note opened on its own first needs access to the vault's top folder; the band asks for it (see [Folder access](#folder-access)). The index is kept in memory only and is never written anywhere; you can turn the prompt off in Settings. With the index, the **Links** sidebar (**⌥⌘6**) shows backlinks and outgoing links with context lines, and **Files ▸ Tags** (the **#** button) shows the nested tag tree: a parent tag includes its children.

<p align="center">
  <img src="docs/screenshots/vault-prompt-en.png" width="860" alt="A one-time prompt offering to index an Obsidian vault">
  <br><sub>The one-time prompt when a note lives in an Obsidian vault.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/files-en.png" alt="The Files sidebar showing a folder tree"><br><sub>Files: the folder's Markdown files and subfolders.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/tags-en.png" alt="The Tags mode of the Files sidebar showing a nested tag tree"><br><sub>Tags: a nested tag tree with note counts.</sub></td>
  </tr>
</table>

#### Quick Switcher, vault search and Find

- **Quick Switcher (⌘K)** finds notes in the vault by fuzzy match, aliases included. With an empty query it lists open tabs and recent documents. **⌘O** stays "Open…".
- **Search in Vault (⇧⌘F)** searches every note: words separated by spaces mean AND, `"exact phrase"`, `-exclude`, `tag:`, `path:` and `file:` filters work, and matching ignores case and accents (including Turkish `ı` and `İ`). Results are grouped by note.
- **Find (⌘F, ⌘G, ⇧⌘G)** searches inside the current document in Flow, Pages and Canvas.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/quick-switcher-en.png" alt="The Quick Switcher with a few results"><br><sub>Quick Switcher (⌘K).</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/vault-search-en.png" alt="Search in Vault results grouped by note"><br><sub>Search in Vault (⇧⌘F).</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/find-en.png" width="560" alt="The find bar highlighting matches in a document"><br><sub>Find in the document (⌘F).</sub></td>
  </tr>
</table>

#### Hover preview and Canvas

In Flow, hover over a `[[link]]` for a moment and the target section appears in a small card. Obsidian `.canvas` files open read-only: pan, zoom and fit, with note, file, link and group nodes.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/hover-en.png" alt="A preview card of the linked note while hovering over a wikilink"><br><sub>Hover preview of a linked note.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/canvas-en.png" alt="An Obsidian canvas showing notes, text cards, a group and arrows"><br><sub>A canvas, read-only.</sub></td>
  </tr>
</table>

### For AI agents

#### Live follow

The document refreshes by itself when the file changes, even when an agent saves by replacing the file, and your reading position is kept. Turn on **Follow Changes** (**⇧⌘L**, the target button in the toolbar) and the view scrolls to the part that changed while an agent writes, or to the end of the document if you prefer (**View ▸ Follow Target**). A short notice tells you what following does and whether the file is being written right now. A half-written file is skipped instead of flashing a broken page.

<p align="center">
  <img src="docs/screenshots/live-follow-en.png" width="860" alt="A plan that an agent has just edited and extended, with MD Viewer following the changed section and a Following indicator at the bottom">
  <br><sub>An agent edits and extends a plan; MD Viewer follows the changed section. (The agent here is a small script.)</sub>
</p>

#### Changes

**Changes** (**⌥⌘4**) keeps the versions of the document you have seen during the session and shows what changed: change bars at the edge in Flow, section badges in Pages, and a line diff in the sidebar with *Mark as Seen*. The history is not saved; it is discarded when you quit.

<p align="center">
  <img src="docs/screenshots/changes-en.png" width="860" alt="The Changes sidebar showing a line diff next to the document with green change bars">
  <br><sub>The Changes sidebar shows removed and added lines; green bars mark the changed blocks.</sub>
</p>

#### Summary card

A small card under the toolbar sums up the document at a glance, counted from the file itself (no AI): **task progress** (click to jump to the first open task), **open comments**, **sections**, and the lines **added and removed since you last marked changes as seen**. Click an item to open the matching sidebar. The numbers update live while an agent writes. The card is never printed or exported; turn it off with **View ▸ Show Summary** or in Settings ▸ *Content*.

#### Comments and Send to Agent

Select text, or click the **+** beside a block, and press **⇧⌘K** to leave a comment. Comments never touch your document: they are saved in a side file named `<document>.md.review.md` next to it. If MD Viewer has no access to the document's folder yet, it keeps the comments inside the app and offers **Grant Access…** in a band at the bottom of the window; once you allow the folder, the comments move next to the document (see [Folder access](#folder-access)). **Send to Agent** (**⌥⌘P**, or *Edit ▸ Copy Prompt for Agent*) puts all open comments on the clipboard as a formatted prompt with the document path and the quoted passages, ready to paste into your agent.

On Windows the comment side file is written next to the document right away, in the same format as on the Mac. If that folder is not writable, the comments are kept in the app's data folder and moved next to the document later.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/comment-en.png" alt="Writing a comment on a selected paragraph in the Comments sidebar"><br><sub>Writing a comment (⌘↩ saves).</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/comments-en.png" alt="Two commented passages highlighted in the document and listed in the sidebar"><br><sub>Commented passages are highlighted and listed.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/send-to-agent-en.png" width="860" alt="A notice saying that the prompt was copied to the clipboard">
  <br><sub>Send to Agent copies a ready-to-paste prompt.</sub>
</p>

#### Task checkboxes

Click a `- [ ]` checkbox and MD Viewer writes the change to the `.md` file. **⌘Z** undoes it, and if the file changed on disk in the meantime, the click is refused instead of overwriting anything.

<p align="center">
  <img src="docs/screenshots/tasks-en.png" width="860" alt="A task list with some checkboxes checked">
  <br><sub>Tick a task in the viewer; the file on disk is updated.</sub>
</p>

### Output and system

#### Print and export PDF

**Export as PDF** (**⇧⌘E**) saves the document with the selected theme. **Print** (**⌘P**) pages the document for the paper selected in the print panel (A4, or Letter in the US) with a 20 mm margin, and uses the light theme by default: white paper and black text are easier to read and save ink, even if you read in the dark theme. Settings ▸ *Printing and PDF* ▸ *Theme when printing* switches to the selected theme.

On Windows, **Print** (**Ctrl+P**) opens the Windows print dialog, and the paper size comes from Settings ▸ *Printing and PDF*, because Windows does not tell MD Viewer which paper you choose in its dialog. **Export as PDF** is **Ctrl+Shift+E**.

<p align="center">
  <img src="docs/screenshots/print-en.png" width="860" alt="The print panel in front of a dark-theme document, with a light page in the preview">
  <br><sub>Print preview: a dark-theme document prints on a light page.</sub>
</p>

#### Quick Look

Press **Space** on a Markdown file in Finder to preview it with the same renderer: Mermaid, KaTeX, code highlighting, the light and dark themes and Obsidian syntax. Quick Look has no vault, so `[[links]]` are not resolved there, images next to the file are not shown, and files over 2 MiB appear as plain text.

On Windows the counterpart is the preview pane in File Explorer; see [Windows notes](#windows-notes).

#### Settings

Theme, default view and zoom, printing theme, how new documents open (tab or window), follow defaults, Markdown dialect, vault indexing prompt, interface language (System, Türkçe or English; applied after a restart), remote images, the folders you have allowed ([Folder access](#folder-access), macOS only) and the default Markdown app (on Windows also the File Explorer preview).

<p align="center">
  <img src="docs/screenshots/settings-en.png" width="720" alt="The Settings window, top and bottom parts side by side">
  <br><sub>Settings (the top and the bottom of the window, side by side).</sub>
</p>

#### About and Help

**MD Viewer ▸ About MD Viewer** (on Windows **Help ▸ About MD Viewer**) shows the version and build. Click the version line to copy it, together with your macOS or Windows version and processor architecture, and paste it into a support request. The buttons open the website, a new email to the developer, the source and downloads page, the issue form and the privacy policy in your default apps. **Licenses and Notices** lists the open-source libraries inside MD Viewer with their full license texts; the texts ship in the app and open without a network connection. The **Help** menu has the same website, issue and privacy links.

<p align="center">
  <img src="docs/screenshots/about-en.png" width="380" alt="The About window with the version, the developer card and six link buttons">
  <br><sub>The About window. Click the version to copy it.</sub>
</p>

## Install

**macOS:** follow the steps below. **Windows:** see [Install on Windows](#install-on-windows).

1. [Download the DMG](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MDViewer.dmg) (older versions are on the [Releases page](https://github.com/suleymanozcan/md-viewer/releases)).
2. Open the DMG and drag **MD Viewer** onto the **Applications** shortcut.
3. Open MD Viewer from Applications. The app is signed with a Developer ID and notarized by Apple, so it opens without any right-click workaround. macOS may show the usual "downloaded from the Internet" confirmation the first time.

**Check the download (optional).** Every release lists a SHA-256 checksum next to the DMG. Compare it with the one on your Mac:

```bash
shasum -a 256 ~/Downloads/MDViewer.dmg
```

**Make it your default Markdown viewer.** In the app choose *MD Viewer ▸ Make Default Markdown Viewer…* (or use the button on the welcome window or in Settings). MD Viewer never does this on its own. Alternatively, in Finder select a `.md` file, press **⌘I**, choose MD Viewer under *Open with*, and click *Change All…*.

**Turn on Quick Look.** The preview extension ships inside the app. Copy the app to Applications and open it once. If the preview still does not appear, open System Settings and look for the Quick Look extensions list (on recent macOS versions it is under *Login Items & Extensions*; the exact path differs between macOS versions) and switch on *MD Viewer Quick Look*. If another Markdown Quick Look extension is installed, only one of them can handle `.md` files.

<!-- APP_STORE_URL -->

**Mac App Store: coming soon.** MD Viewer is coming to the Mac App Store as "MD Viewer for Markdown Docs". The direct download here stays the main channel. Both are the same sandboxed app.

**Updating from 0.2.x.** Replace the old app with the new one. Your settings carry over automatically. MD Viewer 1.0 is sandboxed, so it starts with the welcome window once, and a recent folder may ask you to allow it again; see the [FAQ](#faq).

**Both versions on one Mac.** If you install the direct download and the Mac App Store version side by side, macOS may ask once, the first time you open the second one, whether you really want to open an app that differs from the version you opened before. Choose **Open Anyway**; after that both open without asking.

**Language.** The interface is available in English and Türkçe and follows your system language. Change it under *View ▸ Language* or in Settings.

**Appearance.** On macOS 26 the interface uses Liquid Glass. On macOS 14 and 15 it uses the system's translucent materials.

## Install on Windows

MD Viewer for Windows needs **Windows 10 or 11** on an **x64 or ARM64** PC. It is the same viewer as on the Mac, with the same renderer and the same Markdown and Obsidian syntax, built on Electron. The installer is about 110 MB because it carries its own copy of Chromium.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/windows-welcome.png" alt="The MD Viewer welcome window on Windows with a drop zone, the Open File button showing Ctrl+O, and empty lists of recent files and folders"><br><sub>The welcome window on Windows.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/windows-pages.png" alt="MD Viewer on Windows showing a long sample document in Pages mode with the page thumbnails and Contents list on the left"><br><sub>Pages mode on Windows (the sample document is in Turkish).</sub></td>
  </tr>
</table>

1. Download the installer for your PC from the [Releases page](https://github.com/suleymanozcan/md-viewer/releases/latest): [**x64**](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-x64-setup.exe) (most PCs) or [**ARM64**](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-arm64-setup.exe) (Surface Pro X, PCs with a Snapdragon X processor and other ARM devices). To see which one you have, open *Settings ▸ System ▸ About* and read *System type*.
2. Run it. MD Viewer installs for your user only and does not ask for administrator rights. You can change the folder on the second page.
3. Open MD Viewer from the Start menu, or double-click a `.md` file.

A **portable** build is on the [Releases page](https://github.com/suleymanozcan/md-viewer/releases/latest) too (`MD-Viewer-<version>-x64-portable.exe` and `MD-Viewer-<version>-arm64-portable.exe`). It needs no installation, but it has no file associations, no Start menu entry, no taskbar Jump List, no File Explorer preview and no *Make Default…* controls; use the installer for those.

**Check the download (optional).** Every `.exe` on the Releases page has a matching `<file name>.sha256` next to it. The two fixed-name download links above are copies of the versioned installers, so compare against `MD-Viewer-<version>-x64-setup.exe.sha256` or `MD-Viewer-<version>-arm64-setup.exe.sha256`. In PowerShell (letter case in the hash does not matter):

```powershell
Get-FileHash $env:USERPROFILE\Downloads\MD-Viewer-x64-setup.exe -Algorithm SHA256
```

**What to know first.**

- The executables are **not code-signed yet**, so Windows will ask you to confirm the first run (see below).
- The **ARM64** installer and portable build are built and packaged, but have not been run on a real ARM64 PC yet.
- **Windows 10** is supported, but the automated tests ran on Windows Server 2025 (x64) only.
- **Appearance.** On Windows 11 the window uses the Mica material; Windows 10 shows a plain background.
- **Language.** The interface is available in English and Türkçe and follows your system language; change it under *View ▸ Language* or in Settings.

### "Windows protected your PC" (SmartScreen)

The first time you run a downloaded installer, Windows SmartScreen may show *Windows protected your PC* and call the publisher unknown, because the executables are not signed yet. If you downloaded the file from this page:

1. Click **More info**.
2. Click **Run anyway**.

If **Smart App Control** is on (Windows 11, *Settings ▸ Privacy & security ▸ Windows Security ▸ App & browser control*), it can block unsigned programs completely, and there is no *Run anyway* button. In that case MD Viewer cannot be installed until it is signed. Turning Smart App Control off is a system-wide decision that on most Windows 11 versions cannot be undone without reinstalling Windows, so we do not suggest it.

### Windows notes

- **Shortcuts.** Ctrl takes the place of ⌘ and Alt the place of ⌥, with a few exceptions: for example Pages and Flow are **Ctrl+Shift+1** and **Ctrl+Shift+2**. `Ctrl+Alt+<key>` is never used, because AltGr counts as Ctrl+Alt. The full table is in the [usage guide](docs/USAGE.md#keyboard-shortcuts-on-windows).
- **Menus.** The menus (File, Edit, View, Window, Help) are in the title bar. In a narrow window they fold into one **☰** button, and **Alt** on its own moves the focus to them. *About MD Viewer* and *Make Default Markdown Viewer…* are in the **Help** menu.
- **Comments.** The comment file `<document>.md.review.md` has the same format as on the Mac, so an agent reads it the same way.
- **File Explorer preview.** The counterpart of Quick Look: with the preview pane on (**Alt+P** in File Explorer), select a Markdown file to read it rendered. It needs the *Microsoft Edge WebView2 Runtime* (included in Windows 11 and on most Windows 10 PCs); without it the preview shows plain text. Only one program can preview `.md` files: if another one already does, such as the Markdown preview of PowerToys, MD Viewer does not replace it, and turning PowerToys' preview on later takes over from MD Viewer's. MD Viewer's Settings show which one is active. Details are in the [usage guide](docs/USAGE.md#preview-in-file-explorer).
- **Default Markdown app.** Windows does not let an app make itself the default, and MD Viewer never tries. If no other program handles `.md` files, the installer makes MD Viewer the default; otherwise nothing is changed. To choose yourself, use *Settings ▸ Apps ▸ Default apps ▸ MD Viewer* (Windows 11) or the **Make Default…** button on the welcome window and in Settings, which opens that page. Steps for both Windows versions are in the [usage guide](docs/USAGE.md#make-md-viewer-the-default-app-on-windows).
- **No folder access band.** On Windows MD Viewer is not confined by the operating system: it reads the files and folders you open and the files a document links to (for example the pictures next to it), and it does not ask for folder permission. This limit is kept by the app, not enforced by Windows. See [PRIVACY.md](PRIVACY.md).
- **Uninstall.** *Settings ▸ Apps ▸ Installed apps ▸ MD Viewer ▸ Uninstall.* Your settings and comment backups stay by default; the uninstaller asks whether to delete them too (`%APPDATA%\MD Viewer` and `%LOCALAPPDATA%\MD Viewer`). Windows' own *Recent* lists and Jump Lists belong to Windows and are not cleared.
- **Updates.** MD Viewer does not check for updates. Download the new installer from the [Releases page](https://github.com/suleymanozcan/md-viewer/releases) and run it over the old version; your settings stay. The Windows build carries its own copy of Chromium, so install new versions when they are announced: they carry Chromium security fixes.

## Folder access

This section describes the Mac version. On Windows there is no folder access band and no *Folder Access* settings; see [Windows notes](#windows-notes).

MD Viewer runs in the macOS **App Sandbox**; the direct download and the Mac App Store version are sandboxed in the same way. For you it comes down to one rule: MD Viewer can only read what you open or allow. It cannot browse your disk, and no document can make it read files outside the folders you allowed.

**Opening a document never asks for anything.** Permission is needed only when a document points to things *next to* it:

- images beside the document, such as `![chart](images/chart.png)`;
- the other notes that `[[wikilinks]]` and `![[embeds]]` refer to (for a vault, the top folder of the vault);
- the comment side file `<name>.md.review.md`, which belongs next to the document so that an AI agent can read it.

When that happens, a **band** appears at the bottom of the document window and says what is missing, for example *Allow folder access to show this document's images*. The band only shows a message and three buttons; it never opens a panel by itself.

<p align="center">
  <img src="docs/screenshots/access-band-en.png" width="860" alt="A document whose images cannot be shown, with the folder access band at the bottom offering Grant Access, Not Now and Don't Ask for This Folder">
  <br><sub>The band: this document's images live in a folder MD Viewer has not been allowed to read yet.</sub>
</p>

- **Grant Access…** opens the standard macOS folder panel. It starts in the folder MD Viewer thinks you need: the document's own folder, or a folder above it when the document refers to `../images` or `![[../note]]`. Choose a folder (the document must be inside it) and click **Grant Access**. The document redraws at once with its images and links, and its comments move next to it.
- **Not Now** hides the band for this document until you quit MD Viewer.
- **Don't Ask for This Folder** stops the band for documents in that folder. You can bring it back in Settings.

If the document is inside a folder you already opened with **Open Folder…**, **Grant Access…** can upgrade that permission without showing the panel. Clicking a link to a Markdown file outside the allowed folders opens the panel directly, for the folder of that file.

For safety, MD Viewer will not take access to your whole home folder, a whole disk, system folders, Library or hidden folders. Choose the document's own folder, or a folder above it that is not one of those.

**MD Viewer remembers the folders you allow.** From then on, documents inside an allowed folder open with their images, links and comments and without the band. The permission is stored on your Mac only, as a macOS security-scoped bookmark, and never leaves it.

**Settings ▸ Folder Access** lists every allowed folder with its path, how it is used (*Documents, images and links*, or *Folder browsing only* for a folder you opened with **Open Folder…**) and when it was last used.

- **Remove** takes access away from one folder and **Remove All** from all of them. Nothing on your Mac is deleted; MD Viewer asks again when a document needs the folder.
- **Add Folder…** allows a folder in advance, so the band does not appear for its documents.
- **Choose Again…** shows for a folder that was moved, renamed or removed; point MD Viewer at its new place.
- **Ask Again** brings the band back for folders you told MD Viewer not to ask about.

<p align="center">
  <img src="docs/screenshots/settings-access-en.png" width="440" alt="The Settings window scrolled to the Folder Access section, which lists one allowed folder with Remove and Add Folder buttons">
  <br><sub>Settings ▸ Folder Access: the folders you have allowed.</sub>
</p>

**What this gives you.** The list above is enforced by macOS itself, so MD Viewer cannot read the rest of your Mac, and you can see and change the whole list in Settings. That is the privacy benefit of the sandbox; see [PRIVACY.md](PRIVACY.md).

## Keyboard shortcuts

Every shortcut is also in the menus. The table below is for the Mac; the Windows shortcuts are in the [usage guide](docs/USAGE.md#keyboard-shortcuts-on-windows) (Ctrl instead of ⌘ and Alt instead of ⌥, with a few exceptions).

| Shortcut | Action |
|---|---|
| ⌘O · ⇧⌘O | Open… · Open Folder… |
| ⌘K | Quick Switcher… |
| ⇧⌘F | Search in Vault… |
| ⌘F · ⌘G · ⇧⌘G | Find… · Find Next · Find Previous |
| ⇧⌘R | Refresh Folder |
| ⌥⌘O · ⌥⇧⌘O | Open Side by Side… · Open This Document Side by Side |
| ⌘W · ⇧⌘W | Close Tab · Close Window |
| ⌘1 … ⌘8 · ⌘9 | Go to tab 1…8 · Go to the last tab |
| ⇧⌘[ · ⇧⌘] (also ⌃⇧⇥ · ⌃⇥) | Previous tab · Next tab |
| ⌃⌘1 · ⌃⌘2 | Pages view · Flow view |
| ⌥⌘1 … ⌥⌘6 | Sidebar: Thumbnails · Contents · Files · Changes · Comments · Links |
| ⌃⌘S · ⌃⌥⌘S | Hide or show the left sidebar · the right sidebar |
| ⇧⌘L | Follow Changes |
| ⌃⌘X · ⌃⌘Y | Swap Panes · Sync Scrolling |
| ⌥⌘← · ⌥⌘→ | Focus the left pane · the right pane |
| ⌘+ · ⌘− · ⌘0 | Zoom In · Zoom Out · Reset to Default Zoom (see the [FAQ](#faq) for Turkish keyboards) |
| ⌃⌘0 · ⌥⌘0 · ⌥⌘9 | Actual Size · Fit Width · Fit Page |
| ⇧⌘K | Add Comment… |
| ⌥⌘P | Send to Agent (Copy Prompt for Agent) |
| ⇧⌘E · ⌘P | Export as PDF… · Print… |
| ⌘R · ⌃⌘F | Reload · Enter Full Screen |
| ⌘, | Settings |

## Privacy

MD Viewer collects no data, has no accounts, analytics or tracking, and sends nothing over the network: MD Viewer's own code has no networking, no update check and no telemetry. The sandbox entitlement for outgoing connections is there only because macOS's web engine, which draws your documents, cannot start without it. Remote images are off by default; if you turn them on, the image servers see your IP address like any website would. The folder permissions you grant are stored only on your Mac. The only things the app ever writes into your files are a task checkbox you click and the `.review.md` comment side file. Read the full policy in [PRIVACY.md](PRIVACY.md) (English and Türkçe).

**On Windows**, MD Viewer's own code makes no network requests, has no update check and no telemetry, and the windows that draw your documents block every web request except images from the internet when you turn that setting on. The Windows version is built on Electron and carries its own copy of Chromium. Settings, the window layout, the files and folders that were open and backups of comments that could not be written next to their document are stored on your PC (in `%APPDATA%\MD Viewer` and `%LOCALAPPDATA%\MD Viewer`) and never leave it. Windows has no App Sandbox; see [Windows notes](#windows-notes) and [PRIVACY.md](PRIVACY.md).

## FAQ

**The zoom shortcuts do not work on my Turkish keyboard.**
On the Turkish PC layout, `+` is on Shift+4 and `=` on Shift+0, which collide with system shortcuts such as ⌘⇧4. MD Viewer reads the character the key produces: press **⌘ and the `*` key** (the key to the right of 0, without Shift) or **⌘ and `+` on the numeric keypad** to zoom in, and **⌘ and `-`** (or keypad `-`) to zoom out. On a US layout, ⌘+ and ⌘= both work. In Split View zoom applies to the active pane.

**The zoom shortcuts do not work on my Turkish keyboard (Windows).**
Press **Ctrl and the `*` key** (the key to the right of 0, without Shift) or **Ctrl and `+` on the numeric keypad** to zoom in, and **Ctrl and `-`** (or keypad `-`) to zoom out. On a US layout, Ctrl+`+` and Ctrl+`=` both work.

**How do I turn off Obsidian syntax?**
Open Settings ▸ *Markdown* ▸ *Markdown dialect* and choose **GitHub**. Open documents re-render at once. There is no automatic detection: by default every document is read with Obsidian syntax. To stop the vault indexing prompt, switch off *Offer to index Obsidian vaults* in the same section.

**Why are the images from the internet missing?**
Remote images are off by default, because loading them reveals your IP address and when you open the document. Turn them on in Settings ▸ *Content* ▸ *Load images from the internet*.

**Why does printing use a light theme when I read in dark?**
White paper with black text reads better and saves ink. Change it in Settings ▸ *Printing and PDF* ▸ *Theme when printing*. Exporting to PDF always uses the theme you have selected.

**The Quick Look preview does not show up.**
See [Install](#install). Open the app once from Applications and check the Quick Look extensions list in System Settings. If it still does not appear, run `qlmanage -r` in Terminal to reset the Quick Look cache.

**Windows says "Windows protected your PC", or the installer does not start.**
See [Windows protected your PC](#windows-protected-your-pc-smartscreen). The executables are not signed yet, so SmartScreen asks you to confirm, and Smart App Control, if it is on, can block them completely.

**The File Explorer preview is empty (Windows).**
Turn the preview pane on with **Alt+P** in File Explorer, and make sure *Show preview handlers in preview pane* is on in *File Explorer Options ▸ View*. If another program, such as PowerToys, already previews `.md` files, MD Viewer does not replace it; MD Viewer's Settings tell you which one is active. With Smart App Control on, the unsigned preview component can be blocked while the app itself works. See [Windows notes](#windows-notes).

**Does MD Viewer edit my files?**
Only in two cases: when you click a task checkbox (the `.md` file is updated; ⌘Z, on Windows Ctrl+Z, undoes it), and when you add comments (saved in a separate `<name>.md.review.md` file; the document itself is not changed). Everything else is read-only. On the Mac, because of the sandbox, MD Viewer can only write to files and folders you opened or allowed; on Windows there is no sandbox and the app itself keeps to these two cases.

**Where are my comments stored?**
Next to the document, in `<name>.md.review.md`. It is plain Markdown. Keep it with the document or delete it when you are done. Until you allow the document's folder (see [Folder access](#folder-access)), the comments are kept inside the app instead; they move next to the document as soon as you allow it.

**Does MD Viewer check for updates?**
No. The direct download never checks; download new versions from the [Releases page](https://github.com/suleymanozcan/md-viewer/releases), and the [changelog](CHANGELOG.md) lists what changed. The Mac App Store version is updated by the App Store. The Windows version does not check either: download the new installer and run it over the old one; your settings stay.

**Why does MD Viewer ask for folder permission?**
MD Viewer runs in the macOS App Sandbox, so it can only read the file you opened. To show images stored next to the document, resolve `[[links]]` or save comments beside it, it needs the folder. The band appears only then, and only a click on **Grant Access…** opens the folder panel. MD Viewer remembers the folder and lists it under Settings ▸ *Folder Access*, where you can remove it. See [Folder access](#folder-access).

**I updated from 0.2 and my recent folders ask for permission.**
Version 1.0 is sandboxed. Version 0.2.x saved your recent and favorite folders without the permission macOS now requires, so a folder marked *Grant access to open it again* needs one confirmation: click it, choose the folder in the panel and click **Grant Access**. MD Viewer remembers it from then on. Your settings carry over by themselves; the open tabs and the recent documents list of 0.2.x start empty once.

**I have both the direct download and the Mac App Store version, and macOS asks whether I want to open it.**
They are the same app with the same identifier, so macOS can treat the second one you open as a different build of an app you opened before and ask once. Choose **Open Anyway**; after that both open without asking.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/suleymanozcan/md-viewer/issues/new/choose); the form asks for your macOS or Windows version, the MD Viewer version and a small Markdown sample. Please do not attach private documents. You can also write to [hello@minata.dev](mailto:hello@minata.dev). More in [SUPPORT.md](SUPPORT.md) and the [usage guide](docs/USAGE.md).

## About

MD Viewer is developed by **Minata Entertainment, LLC**, a studio in Antalya, Türkiye, registered as a limited liability company in Delaware, United States. The studio takes products from the first idea to the release build (architecture, backend, client, store listing) and stays with them after launch.

[minata.dev](https://minata.dev/en/) · [hello@minata.dev](mailto:hello@minata.dev)

## License

MD Viewer is free to use, including for commercial work, and you may redistribute the unmodified DMG and EXE files. It is closed-source software provided without warranty. See [LICENSE](LICENSE). The libraries bundled in the app keep their own licenses, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

© 2026 Minata Entertainment, LLC
