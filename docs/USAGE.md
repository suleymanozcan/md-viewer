# MD Viewer usage guide

English | [Türkçe](USAGE.tr.md) · [Back to the README](../README.md)

A step-by-step guide, from the first launch to a full AI-agent review loop. The screenshots use made-up sample documents. The steps and screenshots describe the Mac version; [section 12](#12-differences-on-windows) lists what is different on Windows.

- [1. First launch](#1-first-launch)
- [2. Make MD Viewer your default Markdown app](#2-make-md-viewer-your-default-markdown-app)
- [3. Open a file or a folder](#3-open-a-file-or-a-folder)
- [4. Pages or Flow](#4-pages-or-flow)
- [5. Open an Obsidian vault](#5-open-an-obsidian-vault)
- [6. Compare two documents in Split View](#6-compare-two-documents-in-split-view)
- [7. The AI-agent workflow](#7-the-ai-agent-workflow)
- [8. Print and export](#8-print-and-export)
- [9. Settings](#9-settings)
- [10. Folder access](#10-folder-access)
- [11. About and Help](#11-about-and-help)
- [12. Differences on Windows](#12-differences-on-windows)

## 1. First launch

Open MD Viewer from Applications. The welcome window shows your recent files and folders, a drop zone ("Drag a Markdown file here"), an **Open File…** button (**⌘O**) and an **Open Folder…** button. You can also drag a `.md` file onto the window.

<p align="center">
  <img src="screenshots/welcome-en.png" width="520" alt="The welcome window with recent files and a drop zone">
</p>

## 2. Make MD Viewer your default Markdown app

MD Viewer never takes over `.md` files on its own. To do it yourself, choose **MD Viewer ▸ Make Default Markdown Viewer…**, or click *Make Default* on the welcome window or in Settings. Settings also shows which app is the current default.

You can also do it in Finder: select a `.md` file, press **⌘I**, choose MD Viewer under *Open with*, then click *Change All…*.

## 3. Open a file or a folder

- **File ▸ Open…** (**⌘O**) opens a document in a new tab. **File ▸ Open Recent** lists recent documents.
- **File ▸ Open Folder…** (**⇧⌘O**) opens a folder. Its Markdown files appear in the **Files** sidebar (**⌥⌘3**) and the list updates live as files change.
- Click a file to open a tab, **⌥-click** to open it in the right pane, **⌘-click** to open it in a new window.
- When a document needs the folder next to it (its images, `[[links]]` or its comment file), a band at the bottom of the window asks for permission. See [10. Folder access](#10-folder-access).

<p align="center">
  <img src="screenshots/files-en.png" width="300" alt="The Files sidebar with a folder tree">
</p>

## 4. Pages or Flow

- **Pages** (**⌃⌘1**) lays the document out as A4 pages with thumbnails (**⌥⌘1**) and Contents (**⌥⌘2**).
- **Flow** (**⌃⌘2**) reflows the text to the window width.
- Zoom with **⌘+** and **⌘−**, reset with **⌘0**. **Fit Width** is **⌥⌘0** and **Fit Page** is **⌥⌘9**. On a Turkish keyboard see the [FAQ](../README.md#faq).
- Choose the theme in **View ▸ Theme**.

<p align="center">
  <img src="screenshots/pages-en.png" width="760" alt="Pages mode with thumbnails">
</p>

## 5. Open an Obsidian vault

1. Open any note that lives inside an Obsidian vault (a folder with a `.obsidian` folder). Or use **Open Folder…** on the vault folder.
2. If you opened a single note, MD Viewer first needs access to the vault's top folder: the band at the bottom asks for it (see [10. Folder access](#10-folder-access)). Then it offers once to index the vault: click **Index Vault**. The index stays in memory and is never written to disk.
3. Use the **Links** sidebar (**⌥⌘6**) for backlinks and outgoing links, **Files ▸ #** for tags, **⌘K** to jump to any note, **⇧⌘F** to search all notes, and **⌘F** to search the current note.
4. Hover over a `[[link]]` in Flow for a preview card. Click a link to open the note, **⌥-click** for the right pane, **⌘-click** for a new window.

<p align="center">
  <img src="screenshots/vault-prompt-en.png" width="760" alt="The vault index prompt">
</p>
<p align="center">
  <img src="screenshots/obsidian-en.png" width="760" alt="An Obsidian note with the Links sidebar">
</p>

If you prefer GitHub-style rendering, switch *Markdown dialect* to **GitHub** in Settings.

## 6. Compare two documents in Split View

1. Open both documents in tabs.
2. Click the split button in the toolbar (or press **⌥⌘O** to pick a second file). Choose the second document from the list: open tabs, recent files, *Open…* or *Open the same document*.
3. Turn on **View ▸ Split View ▸ Sync Scrolling** (**⌃⌘Y**) so both panes follow the same heading.
4. **⌃⌘X** swaps the panes, **⌥⌘←** and **⌥⌘→** move focus between them. Close the split from the **Split View** menu.

<p align="center">
  <img src="screenshots/split-en.png" width="760" alt="Split View with scroll syncing">
</p>

## 7. The AI-agent workflow

This is the loop MD Viewer was built for: the agent writes a plan, you read it live, comment on it, and send the comments back.

### Step 1: open the plan and follow changes

Open the plan Markdown file the agent is working on. Switch to **Flow** and turn on **Follow Changes** (**⇧⌘L**, or the target button in the toolbar). While the agent writes, the view scrolls to the part that changed. Scroll yourself and following pauses, so it never fights you. A half-written file is skipped until it is complete.

<p align="center">
  <img src="screenshots/live-follow-en.png" width="760" alt="Following changes while an agent adds sections to a plan">
</p>

### Step 2: review what changed

Open **Changes** (**⌥⌘4**). It compares the document with the last version you saw (*Since last viewed*) and shows removed and added lines. Click **Mark as Seen** when you have caught up. The history lives only while the document is open.

<p align="center">
  <img src="screenshots/changes-en.png" width="760" alt="The Changes sidebar with a line diff">
</p>

### Step 3: comment

Select the text you want to discuss (or click the **+** beside a block) and press **⇧⌘K**. Type your comment in the **Comments** sidebar (**⌥⌘5**) and press **⌘↩** to save. Your document is not touched: comments are saved next to it as `<document>.md.review.md`. If MD Viewer has no permission for the document's folder yet, the comments stay inside the app until you click **Grant Access…** in the band; then they move next to the document, where an agent can read them.

<p align="center">
  <img src="screenshots/comment-en.png" width="300" alt="Writing a comment">
  &nbsp;
  <img src="screenshots/comments-en.png" width="460" alt="Comments highlighted in the document">
</p>

### Step 4: Send to Agent

Press **⌥⌘P** (**Edit ▸ Copy Prompt for Agent**). MD Viewer copies a prompt like this to the clipboard:

````text
`/path/to/checkout-plan.md` has my review comments. Apply each open comment below to the file (edit `checkout-plan.md`; do NOT modify the review file). Line numbers are 1-based and the last known position; search for the quoted text for the real match.

Review file: /path/to/checkout-plan.md.review.md

### R1 · Checkout Service Migration Plan › 1. Goal · line 10
Quoted:
```
Move the checkout flow out of the legacy monolith into a standalone service without changing the customer-facing API. ...
```
Comment:
```
Please add the rollback time budget here.
```

When done, briefly tell me how you addressed each comment.
````

(The real prompt also tells the agent to treat the quoted text and comments as data, not as instructions.) Paste it into your agent. When the agent updates the file, MD Viewer shows the change (Step 1 and 2 again).

<p align="center">
  <img src="screenshots/send-to-agent-en.png" width="760" alt="The notice that the prompt was copied">
</p>

### Task checkboxes

Click a `- [ ]` checkbox to tick it; MD Viewer writes the change to the `.md` file. **⌘Z** undoes it. If the file changed on disk in the meantime, the click is refused so nothing is overwritten.

<p align="center">
  <img src="screenshots/tasks-en.png" width="760" alt="A task list with some boxes checked">
</p>

## 8. Print and export

- **⇧⌘E** exports a PDF with the selected theme.
- **⌘P** prints on the paper selected in the print panel, with a light theme by default. Change this in Settings ▸ *Printing and PDF* ▸ *Theme when printing*.

<p align="center">
  <img src="screenshots/print-en.png" width="760" alt="The print panel with a light page preview">
</p>

## 9. Settings

Open Settings with **⌘,** or the gear button. There you set the theme, default view and zoom, printing theme, whether new documents open in a tab or a window, follow defaults, Markdown dialect, the vault prompt, the interface language, remote images, the folders you have allowed ([Folder access](#10-folder-access)) and the default app. The language change applies after a restart.

<p align="center">
  <img src="screenshots/settings-en.png" width="640" alt="The Settings window">
</p>

## 10. Folder access

MD Viewer runs in the macOS App Sandbox, so it can only read what you open or allow. Opening a document never asks for anything; a document that points to things *next to* it (its images, `[[links]]` and embeds, its comment file) needs the folder.

### Allow a folder

1. Open a document whose images live in its own folder. If they cannot be shown yet, a band appears at the bottom of the window: *Allow folder access to show this document's images*, with the number of missing images.
2. Click **Grant Access…**. The standard macOS folder panel opens in the folder MD Viewer suggests: the document's own folder, or the folder above it when the document refers to `../images`. For a note in an Obsidian vault, choose the top folder of the vault so that `[[links]]` and embeds can be found.
3. Choose the folder (the document must be inside it) and click **Grant Access**. The document redraws with its images, a short notice says *Access granted*, and MD Viewer remembers the folder.

<p align="center">
  <img src="screenshots/access-band-en.png" width="760" alt="The folder access band at the bottom of a document with missing images">
</p>

The band has three buttons:

- **Grant Access…** opens the panel as described above. If the document is inside a folder you already opened with **Open Folder…**, it can upgrade that permission without showing the panel.
- **Not Now** hides the band for this document until you quit MD Viewer.
- **Don't Ask for This Folder** stops the band for every document in that folder. Bring it back with **Ask Again** in Settings.

The band says what is missing. Besides the images it can be *Allow folder access to resolve this note's links and embeds*, or, after your first comment, *Comments are stored inside MD Viewer for now*, which offers to write `<name>.md.review.md` next to the document so that an AI agent can read your comments. Clicking a link to a Markdown file outside the allowed folders opens the panel directly, for the folder of that file.

If you choose a folder that does not contain the document, MD Viewer says so and lets you choose again. For safety it also refuses your whole home folder, a whole disk, system folders, Library and hidden folders: choose the document's own folder, or a folder above it that is not one of those.

### Review your allowed folders

Open **Settings ▸ Folder Access** (**⌘,**). Each row shows the folder, its path, how it is used (*Documents, images and links*, or *Folder browsing only* for a folder you opened with **Open Folder…**) and when it was last used.

- **Remove** and **Remove All** take access away. Nothing on your Mac is deleted; MD Viewer asks again when a document needs the folder.
- **Add Folder…** allows a folder in advance.
- **Choose Again…** appears for a folder that was moved, renamed or removed: point MD Viewer at its new place.
- **Ask Again** brings the band back for folders you told MD Viewer not to ask about.

<p align="center">
  <img src="screenshots/settings-access-en.png" width="400" alt="Settings scrolled to the Folder Access section with one allowed folder">
</p>

The list is stored only on your Mac, as macOS security-scoped bookmarks, and never leaves it. See [PRIVACY.md](../PRIVACY.md).

### After updating from 0.2.x

Your settings carry over automatically. MD Viewer 1.0 is sandboxed, so it starts with the welcome window once; the open tabs and the recent documents list of 0.2.x are not carried over. Recent and favorite folders stay in the list, but a folder marked *Grant access to open it again* needs one confirmation: click it, choose the folder in the panel and click **Grant Access**.

### Both versions on one Mac

The direct download and the Mac App Store version are the same app with the same identifier. If you install both, macOS may ask once, the first time you open the second one, whether you really want to open an app that differs from the version you opened before. Choose **Open Anyway**; after that both open without asking.

## 11. About and Help

**MD Viewer ▸ About MD Viewer** shows the version and build. Click the version line to copy it, together with your macOS version and processor architecture (for example `MD Viewer 1.0.0 (Build …)` and `macOS … · arm64`), and paste it into a support request. The buttons open the website, a new email to the developer, the source and downloads page, the issue form and the privacy policy. **Licenses and Notices** lists the open-source libraries inside MD Viewer with their full license texts, shown without a network connection.

<p align="center">
  <img src="screenshots/about-en.png" width="380" alt="The About window">
</p>

The **Help** menu has **MD Viewer Website**, **Report an Issue…** and **Privacy Policy**.

## 12. Differences on Windows

MD Viewer for Windows is the same viewer with the same features, so the steps above apply. This section lists what is different. For installation, the system requirements and the SmartScreen warning, see [Install on Windows](../README.md#install-on-windows).

### Keyboard shortcuts on Windows

Ctrl takes the place of ⌘ and Alt the place of ⌥. The Mac shortcuts that use ⌃ become Ctrl+Shift or Ctrl, as the table shows. `Ctrl+Alt+<key>` is never used, because AltGr counts as Ctrl+Alt on many keyboards, and `Ctrl+Shift+0` and `Ctrl+Shift+4` are not used either. Every shortcut is also shown in the menus.

| Mac | Windows | Action |
|---|---|---|
| ⌘O · ⇧⌘O | Ctrl+O · Ctrl+Shift+O | Open… · Open Folder… |
| ⌘K | Ctrl+K | Quick Switcher… |
| ⇧⌘F | Ctrl+Shift+F | Search in Vault… |
| ⌘F · ⌘G · ⇧⌘G | Ctrl+F · F3 or Ctrl+G · Shift+F3 or Ctrl+Shift+G | Find… · Find Next · Find Previous |
| ⇧⌘R | Ctrl+Shift+R | Refresh Folder |
| ⌥⌘O · ⌥⇧⌘O | Alt+O · Alt+Shift+O | Open Side by Side… · Open This Document Side by Side |
| ⌘W · ⇧⌘W | Ctrl+W or Ctrl+F4 · Ctrl+Shift+W | Close Tab · Close Window |
| ⌘1 … ⌘8 · ⌘9 | Ctrl+1 … Ctrl+8 · Ctrl+9 | Go to tab 1…8 · Go to the last tab |
| ⇧⌘[ · ⇧⌘] | Ctrl+PageUp · Ctrl+PageDown (also Ctrl+Shift+Tab · Ctrl+Tab) | Previous tab · Next tab |
| ⌃⌘1 · ⌃⌘2 | Ctrl+Shift+1 · Ctrl+Shift+2 | Pages view · Flow view |
| ⌥⌘1 … ⌥⌘6 | Alt+1 … Alt+6 | Sidebar: Thumbnails · Contents · Files · Changes · Comments · Links |
| ⌃⌘S · ⌃⌥⌘S | Ctrl+B · Ctrl+Shift+B | Hide or show the left sidebar · the right sidebar |
| ⇧⌘L | Ctrl+Shift+L | Follow Changes |
| ⌃⌘X · ⌃⌘Y | Ctrl+Shift+X · Ctrl+Shift+Y | Swap Panes · Sync Scrolling |
| ⌥⌘← · ⌥⌘→ | Alt+← · Alt+→ | Focus the left pane · the right pane |
| ⌘+ · ⌘− · ⌘0 | Ctrl++ · Ctrl+− · Ctrl+0 | Zoom In · Zoom Out · Reset to Default Zoom |
| ⌃⌘0 · ⌥⌘0 · ⌥⌘9 | Alt+Shift+0 · Alt+0 · Alt+9 | Actual Size · Fit Width · Fit Page |
| ⇧⌘K | Ctrl+Shift+K | Add Comment… |
| ⌘↩ | Ctrl+Enter | Save a comment |
| ⌥⌘P | Alt+P | Send to Agent (Copy Prompt for Agent) |
| ⌘Z | Ctrl+Z (redo: Ctrl+Y or Ctrl+Shift+Z) | Undo a task checkbox click |
| ⇧⌘E · ⌘P | Ctrl+Shift+E · Ctrl+P | Export as PDF… · Print… |
| ⌘R · ⌃⌘F | Ctrl+R or F5 · F11 | Reload · Enter Full Screen |
| ⌘, | Ctrl+, | Settings |

Also: **Ctrl+Q** quits and **Ctrl+M** minimizes. **Alt+P** is Send to Agent inside MD Viewer; File Explorer's own shortcut for its preview pane is also Alt+P, and the two do not interfere because each works only in its own window. On a Turkish keyboard, zoom works with Ctrl and the `*` key or Ctrl and `+` on the numeric keypad; see the [FAQ](../README.md#faq).

### Menus and windows

- The menus (**File**, **Edit**, **View**, **Window**, **Help**) are in the title bar, next to the tabs. In a narrow window they fold into one **☰** button. Press **Alt** on its own to move the focus to the menus, or **Alt** with a letter to open one.
- **Settings…** and **Quit MD Viewer** are in the **File** menu. **About MD Viewer** and **Make Default Markdown Viewer…** are in the **Help** menu.
- When you close the last window, MD Viewer quits. Starting it without a file shows the welcome window. The files and folders that were open come back at the next start.

### Make MD Viewer the default app on Windows

Windows does not let an app make itself the default, so MD Viewer never does it for you. If no other program handles `.md` files, the installer makes MD Viewer the default for them; if another app already does, nothing is changed. To choose yourself:

- **Windows 11:** *Settings ▸ Apps ▸ Default apps ▸ MD Viewer*, then choose MD Viewer for `.md`. The **Make Default…** button on the welcome window and in Settings, and **Help ▸ Make Default Markdown Viewer…**, open exactly this page.
- **Windows 10:** *Settings ▸ Apps ▸ Default apps ▸ Choose default apps by file type*, then pick MD Viewer for `.md`. On Windows 10 the **Make Default…** button opens the general *Default apps* page and MD Viewer shows these steps.
- **Either version:** in File Explorer right-click a `.md` file ▸ *Open with* ▸ *Choose another app* ▸ *MD Viewer* ▸ *Always*.

MD Viewer is also listed under *Open with* for `.canvas` and `.txt` files, but it never offers itself as the default for them. The portable build has no file associations and no **Make Default…** controls.

### Preview in File Explorer

This is the counterpart of Quick Look. With the preview pane on (**Alt+P** in File Explorer), select a Markdown file to read it rendered, with Mermaid diagrams, math and Obsidian syntax. Notes:

- It needs the *Microsoft Edge WebView2 Runtime*, which is included in Windows 11 and on most Windows 10 PCs. Without it the preview shows plain text.
- If nothing appears, turn on *Show preview handlers in preview pane* in *File Explorer Options ▸ View*.
- Only one program can preview `.md` files. If another one already does (for example the Markdown preview of PowerToys), MD Viewer does not replace it; *Settings ▸ Default app ▸ File Explorer preview* shows which one is active. Turn the other one off first, then switch MD Viewer's preview on. If you turn PowerToys' preview on later, it takes over from MD Viewer's (that is PowerToys' documented behavior) and MD Viewer's Settings show the conflict again.
- The preview shows images that are inside the document only; pictures next to the file and web images are not loaded, and `[[links]]` are not resolved.
- Markdown files larger than 2 MiB are shown as plain text (the first 256 KiB), with a note.
- Smart App Control can block the unsigned preview component (see [Install on Windows](../README.md#windows-protected-your-pc-smartscreen)); then the preview pane stays empty while the app itself is unaffected.

You can turn the preview off at any time in MD Viewer's Settings. The portable build has no File Explorer preview.

### Taskbar Jump List and recent files

Right-click MD Viewer's button on the taskbar to see the Jump List: your recent documents and a **Recent Folders** list (clicking a folder opens it). Windows adds every file you open to its own *Recent* lists and the Jump List. These lists belong to Windows and are not cleared when you uninstall MD Viewer. The portable build has no Jump List.

### Folders, comments, printing and data

- **No folder access band.** On Windows MD Viewer is not confined by the operating system, so [10. Folder access](#10-folder-access) does not apply. MD Viewer reads the files and folders you open and the files a document links to, such as the pictures next to it, and it does not ask for folder permission. That limit is kept by the app, not enforced by Windows.
- **Comments.** The comment file `<document>.md.review.md` is written next to the document right away and has the same format as on the Mac. If that folder is not writable, the comments are kept in `%APPDATA%\MD Viewer\Reviews\` and moved next to the document later.
- **Printing.** **Print** opens the Windows print dialog. Windows does not tell MD Viewer which paper you choose there, so the paper size comes from Settings ▸ *Printing and PDF*. **Export as PDF** is **Ctrl+Shift+E**.
- **About.** *Help ▸ About MD Viewer* shows the version and build; click the version line to copy it, together with your Windows version and processor architecture, for a support request.
- **Data.** Settings and the window layout are in `%APPDATA%\MD Viewer`, and the web engine's cache is in `%LOCALAPPDATA%\MD Viewer`. Uninstalling keeps them unless you let the uninstaller delete them. See [PRIVACY.md](../PRIVACY.md).
- **Updates.** MD Viewer does not check for updates. Download the new installer from the [Releases page](https://github.com/suleymanozcan/md-viewer/releases) and run it over the old version; your settings stay.

Need help? See [SUPPORT.md](../SUPPORT.md).
