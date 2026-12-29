# Gloamux user guide

[English](USER-GUIDE.md) · [繁體中文](../zh-TW/USER-GUIDE.md) · [简体中文](../zh-CN/USER-GUIDE.md) · [日本語](../ja/USER-GUIDE.md) · [Español](../es/USER-GUIDE.md) · [Back to README](../../README.md)

**Gloamux Plus** includes the built-in browser panel (bookmarks, history, private pages, page tools, and development servers), terminal and window recordings, offline semantic search and response comparison in Session Log, and for AI agents restorable copies of the files they change, reports, the Agent Control Center, plans, time-limited permissions, rules per environment tag, marking of instruction-like output, and reviewed use of the browser panel. The [website](https://gloamux.gloamkit.net/) provides product information and release notes. Sign in to Team in the app.

This guide covers everything Gloamux does, in the order you are likely to need it. Menu, button, and setting names follow the English interface. The last sections provide menu, keyboard shortcut, settings, and command-line references.

**Gloamux 2.1.23** · You can now finish signing in after closing the account panel and unlink a Plus serial from your account.

In Free and Plus, turn on **Keep connection history** and **Record commands** to save recognized command output in Session Log. Check the log with `gloamux history status`. To export sessions whose commands or output match “deploy”, run `gloamux history export report.json "deploy" --search-output`.

Plus adds offline semantic search, response comparison and optional encrypted iCloud sync for personal connections, folders and selected preferences. Passwords, keys and logs stay out of that sync.

## Contents

- [Install and first launch](#install-and-first-launch)
1. [The window](#1-the-window)
2. [Connections and the session tree](#2-connections-and-the-session-tree)
3. [SSH](#3-ssh)
4. [Passwords, keys, and the vault](#4-passwords-keys-and-the-vault)
5. [Terminal](#5-terminal)
6. [Tabs, panes, and windows](#6-tabs-panes-and-windows)
7. [Files](#7-files)
8. [Remote desktop](#8-remote-desktop)
9. [Other connections](#9-other-connections)
10. [Automation](#10-automation)
11. [Safety](#11-safety)
12. [Import, export, and backup](#12-import-export-and-backup)
13. [Appearance and text](#13-appearance-and-text)
14. [Mac integration](#14-mac-integration)
15. [AI agents (MCP)](#15-ai-agents-mcp)
16. [Updates](#16-updates)
17. [Menu reference](#17-menu-reference)
18. [Keyboard shortcuts](#18-keyboard-shortcuts)
19. [Settings reference](#19-settings-reference)
20. [Command-line reference](#20-command-line-reference)
21. [Help, feedback, and troubleshooting](#21-help-feedback-and-troubleshooting)

## Install and first launch

Gloamux needs macOS 14 or later on an Apple silicon Mac (M1 or newer).

1. If you have a Gloamux disk image, open it and drag Gloamux to Applications.
2. Open Gloamux from Applications. See the [release notes](https://gloamux.gloamkit.net/releases/) for version details.
3. Choose **File › New connection** (⇧⌘N) to add your first server, or import existing sessions from the toolbar's **New connection** menu › **Import sessions** (see [Import sessions](#import-sessions)).

The default workspace is `~/Library/Application Support/Gloamux` in the release and `~/Library/Application Support/Gloamux Dev` in development packages.

To remove Gloamux, quit it and move **Gloamux.app** to the Trash. Your sessions, logs, and saved passwords stay in the data folder above until you delete it.

When you first open the default workspace, **Getting Started** shows five silent demos covering SSH, folders and search, side-by-side terminals, uploads, and the password vault and workspace lock. The videos are local. They never connect to your servers or move your files.

Each demo plays once. Move the pointer over the video and choose **Replay demo** at the top right to watch it again. Use the left and right arrow keys to change pages, or choose **Next** or press Return to advance. Choose **Get started** on the last page. **Skip** or Esc closes the tour. Reopen it from **Help › Getting Started**. With Reduce Motion enabled, each page shows a still image.

After a personal purchase or an active team seat unlocks Plus, **Explore Plus** adds five pages covering MCP setup, reviewing agent requests, comparing servers, Runbooks and background jobs, and recordings and rollback history. Reopen it from **Help › Explore Plus** while Plus is available.

## 1. The window

### Layouts

Choose a layout from the **Layout** menu at the right end of the toolbar. It applies at once and is remembered. Every layout uses the same connections, themes, and tools.

| Layout | What it looks like |
|---|---|
| **Default** | A Mac toolbar, rounded tabs, floating panes, the connection tree on the left, and the files sidebar on the right. |
| **Classic** | An icon toolbar, an address bar, the session manager on the left, boxed tabs, a compose bar, and a status bar. |
| **Workbench** | A ribbon of large buttons, numbered tabs, and a side rail that switches the left panel between Sessions, SFTP, and Macros. |

### Default layout toolbar

| Item | What it does |
|---|---|
| Sidebar button (⌃⌘S) | Shows or hides the connection tree. The Agents view leaves the tree out, so the button is dimmed there. |
| Environment badge | Shows the focused session's environment tag, such as Production. |
| **Agents** / **File Transfer** / **Terminal** / **Session Log** | Switches the window between the [Agent Control Center](#15-ai-agents-mcp) (Plus; hides the session tree and tab strip; without Plus the switch has the other three), two-pane file transfer, the terminal, and the [session log](#session-log-page). Choosing a tab leaves the session log. |
| **New connection** menu | **New connection**, **Local terminal**, **Windows Remote Desktop (RDP)**, **Remote Desktop (VNC)**, **Other connection**, **Discover hosts**, and **Import sessions**. |
| **Record window video** | Records the whole window as a video. While it records, it shows a red dot and the time; click it to stop. See [Window video](#window-video). |
| **Browser** (globe) | Shows or hides the [browser panel](#browser-panel) on the right. |
| **Files** | Shows or hides the focused pane's files on the right. |
| **Quick commands** | Opens the quick commands sidebar. |
| **Color theme** | Opens the theme list in the sidebar. |
| **Layout** | Switches between Default, Classic, and Workbench. |

### Classic layout

- The address bar takes `ssh://user@host:port`, `user@host`, or a host name. Press Return to connect.
- The compose bar under the terminal sends one line to the **Current session** or to **All sessions**. Hide it with **Hide compose bar**.
- The toolbar also starts and stops a session's log, opens the **Session Log**, imports a highlight set, opens the output triggers in Settings, splits panes, and locks the workspace.
- The status bar shows the address, protocol, terminal size, cursor position (`Ln`, `Col`), selected lines, the number of sessions, data received and sent, and Caps Lock.

### Workbench layout

- The side rail switches the left panel between **Sessions** (with quick connect), **SFTP**, and **Macros** (quick commands).
- **MultiExec** lets you select target tabs in the window. Check the selection and Production labels before sending. Read-only and disconnected tabs are skipped.
- **X server** starts XQuartz. **Saved passwords** opens the saved passwords after Touch ID or the Mac password. **Tunneling** lists every connected SSH session of the window with its running forwards.
- **Follow terminal folder**, under the SFTP browser, shows the folder the remote shell is in after each command. If the shell does not report its folder, Gloamux types a one-line prompt hook into it.
- **Session Log** in the ribbon opens the record of every connection in its own window.
- **Two-pane**, next to the SFTP panel title, opens the two-pane File Transfer window.
- A monitoring bar under the terminal shows CPU, memory, network, uptime, users, and disk use for this Mac or for a Linux server.

### Browser panel

The globe button in the toolbar, to the left of **Files**, shows a browser on the right side of the window, next to the terminal. Gloamux shows pages with WebKit, the engine Safari uses. The Classic toolbar, the Workbench ribbon, and the command palette have it as **Browser**.

- Type an address or a search in the field and press Return. Without `http://` or `https://`, an IP address, `localhost`, or a name with a port or path (`router:8080`, `nas/`) opens with `http://`, and a name with a dot with `https://`, as browsers do. Anything else, such as words or a single word without a dot, is searched with the search engine chosen in [Settings](#browser-settings) (Google unless you change it). Other schemes, and addresses with a user name or password in them, are refused.
- The panel's pages are tabs along its top. **+** (**New page**) opens one after the page shown, and the **×** on a tab closes it. When more pages are open than fit with readable titles, the tabs scroll like the session tab bar: use the arrows at either end, or scroll or swipe over them, and **+** and the panel's **×** stay in place. The panel keeps up to 20 pages, closing the oldest past that, and keeps them while it is hidden, with any sound or video paused. The **×** at the right end hides the panel.
- Drag the panel's left edge to make it wider, as far as leaving the terminal 340 points. **File Transfer** and the **Session Log** keep room for their two columns, so the panel gives way while one of them is shown and returns to its width afterwards. Every panel on the right (the browser, **Files**, **Quick commands**, and **Color theme**) shares this width in every layout, and Gloamux remembers it.
- The bar above the page has **Back**, **Forward**, **Reload** (or **Stop loading**), the address field with a star that adds or removes a bookmark, **Servers**, and the **More** menu. ⌘+, ⌘−, and ⌘0 zoom the page while it has the keyboard.
- A new page with nothing loaded shows your six newest bookmarks.

#### The More menu

| Item | What it does |
|---|---|
| **New private page** | A page with website data of its own, which goes away when it closes, and that is not kept in history. Its tab and address field show a crossed-out eye. |
| **Find in page** | The find bar at the top right of the page, also ⌘F while the page has the keyboard. It counts matches up to 1,000 (then shows 1000+). Return or ⌘G goes to the next match, Shift-Return or ⇧⌘G to the one before, and Escape closes it. Opened again, it searches for the last text at once. |
| **Print** | The Mac's print panel, with the page fitted to the paper's width. |
| **Save as PDF** | The whole page as one tall PDF page. |
| **Screenshot** | **Copy the visible part** to the clipboard, **Save the visible part**, or **Save the whole page** as a PNG file. Very long pages are cut at 16,000 pixels. |
| **Zoom in**, **Zoom out**, **Actual size** | 50 to 300 percent. **Actual size** shows the current zoom. |
| **Device size** | Lays the page out at **Phone** (390 × 844), **Small phone** (375 × 667), **Tablet** (820 × 1180), or **Laptop** (1280 × 800), any **Custom size** from 200 to 3840 points each, or **Fit the panel** again. **Rotate** swaps width and height. A size larger than the panel is drawn smaller, with the size, the scale, **Rotate**, and **×** above the page. Sizes under 600 points wide load the page again as an iPhone's Safari, so sites send their phone layout. |
| **Page appearance** | **Match Gloamux**, **Light**, or **Dark**, for sites that follow the system's appearance. |
| **Add bookmark** / **Remove bookmark** | The same as the star. |
| **Bookmarks**, **Browsing history**, **Downloads** | One sheet with the three lists. See below. |
| **Open in the default browser**, **Copy address** | For the page shown. |
| **Clear browsing data** | Choose **The last hour**, **Today**, or **All**, and what to delete: **Cookies, sign-ins, and caches**, **Browsing history**, and the **Downloads list**. With **All**, trusted certificates are forgotten too and every page opens again, so a site that needs a sign-in asks again. |
| **Browser settings** | Opens **Settings › General** at its **Browser** section. |

#### Bookmarks, history, and downloads

- **Bookmarks** keep up to 1,000 pages, newest first. **Browsing history** keeps the last 2,000 pages you opened, newest first, and their titles. Only `http` and `https` pages are kept, and values that look like keys, tokens, passwords, or session IDs in an address are replaced with `REDACTED` before it is saved. Both lists are files in the workspace folder that only your account can read.
- Search a list with the field at the top. Click a row to open it in the page shown, or its **×** to delete it; right-click for **Open in a new page**, **Copy address**, or **Delete**.
- **Downloads** lists the files downloaded since Gloamux started, with their progress. Cancel one while it saves, or show a saved one in Finder. Files go to the Downloads folder, or the folder chosen in Settings, with a number added when the name is taken. Downloads also show on a card floating over the bottom of the page, with a button that opens this list. Each one stays while it saves and for 10 seconds after it ends, then leaves on its own, as in the files sidebar; the card closes when none is left. Its close button takes finished ones off at once.
- Private pages are never added to history.

#### Servers

The **Servers** button (a server rack) in the bar above the page lists development servers to start and open in the panel. Its dot turns green while one runs.

- **From the project.** When the selected terminal on this Mac, or else the last one that reported its folder, is in a project with `.claude/launch.json` (in that folder or one above it, up to your home folder), the file's `configurations` are listed under the project's name: each one's `name`, `runtimeExecutable` and `runtimeArgs`, `port`, and its `url`, `cwd`, and `env` if set. Gloamux reads the file each time and never changes it; edit it to change these servers.
- **Saved in Gloamux.** **+** adds a **Server on this Mac**: a name, a folder, the command that starts it, such as `npm run dev`, a port, and a path to open, such as `/docs`. Or a **Server over SSH**: a saved SSH connection and the port the service listens on there. Up to 100 are kept in the workspace folder, readable only by your account.
- **Start** (the play button) runs the command through your login shell, in the server's folder, in a new terminal tab, and opens the address in the panel when the port answers, or after two minutes. A page already showing that address is reused. If something already answers on the port, the page opens and nothing is started. If the command ends before the port answers, the row says so in red.
- A **server over SSH** starts nothing on the server. Gloamux opens the connection if no tab of it is connected, forwards a free port on this Mac to the port on the server, and opens the page through it. Use it for a service that is already running but listens only on the server itself, such as a staging service on `127.0.0.1:3000`.
- **Stop** sends Control-C to the command and closes it if it is still running five seconds later, or closes the forward. The terminal tab stays, with the output. **Show output** goes to that tab.
- Right-click a server for **Start**, **Show output**, **Copy address**, **Show in Finder**, **Edit**, and **Remove**. Its dot is green while it runs, orange while it starts, red when it failed, and gray when it is stopped.

#### Sign-ins, certificates, and website data

- The panel's pages share cookies and sign-ins, apart from Safari. They are kept in memory until Gloamux quits, unless **Keep sign-ins after quitting** is on in [Settings](#browser-settings). Turning it off deletes the kept website data.
- When macOS does not trust a page's certificate, as with a device's self-signed one, the page shows the address and the certificate's SHA-256 fingerprint. Compare it with the one the device shows, then choose **Trust this certificate** to trust it for that address until Gloamux quits. A trusted certificate that changes is asked about again, in red.
- A page that asks for a user name and password (HTTP Basic, Digest, or NTLM) shows a sign-in sheet. The password stays in memory until Gloamux quits and is not saved. Over plain `http` the sheet shows **Not encrypted**.
- Upload buttons on the page open the Mac's file panel. Links that open a new window open in the same page. A page's alerts and questions appear as sheets.
- With **Web Inspector** on in Settings, right-click a page and choose **Inspect Element** for WebKit's inspector, with the console, network, and elements.

## 2. Connections and the session tree

### Open a new connection

1. Choose **File › New connection** (⇧⌘N), or **New connection** in the toolbar.
2. The new connection tab lists **Local**, **SSH**, **RDP**, **VNC**, and **Other connection** from top to bottom. **Local** opens this Mac's login shell in the current tab. The form remembers the last section and other connection kind you used. After choosing Local, the next form starts with the other sections collapsed.
3. Fill in the host, port, and username, and choose **Connect**.
4. After the connection works, choose **Save** to keep it in the tree. Gloamux asks for a name.

For a terminal on this Mac, choose **File › New local terminal** (⌘T). The **+** buttons open what **New tabs open** in **Settings › Terminal** names: **Default (127.0.0.1)**, a terminal on this Mac; the **New connection form**; or one of your saved sessions, which connects at once. A saved session that was deleted opens the default instead. **New connection** (⇧⌘N) always opens the form.

### SSH connection form

| Field | Use |
|---|---|
| **Name**, **Host**, **Port**, **Username** | Where to connect. |
| **Protocol** | SSH, or FTP, **FTPS (explicit, AUTH TLS)**, or **FTPS (implicit TLS)** for file-only connections. |
| Key picker | **Choose private key** opens a private key file. Its menu also offers **Generate new key file**. **Create public key** / **Show public key** manages the Gloamux Secure Enclave key. See [Keys](#keys). |
| **Confirm each connection with Touch ID** | Asks for Touch ID before each connection that uses a key or a remembered password. The first connection, before anything is saved, does not ask. |
| **SSH jump host** | Other saved sessions to connect through, in order, up to eight. **Add jump host** adds the next one and × removes it. Only the first one goes through its own jump host settings. Once connected, the pane header shows the route (A › B › D); click it for each host's address and host key, and **Check from each server** to see where each server received the connection from. Each one should name the host above it. Terminal, Remote files, and port forwards all use the same route. |
| **Proxy type**, **Proxy host**, **Proxy port** | SOCKS4, SOCKS4a, SOCKS5, or HTTP CONNECT. |
| **Forward SSH agent** | Lets the server use this Mac's SSH agent for this session. |
| **Forward X11** | Shows remote X11 programs on this Mac (needs XQuartz). |
| **Open in Remote files** | Opens the files sidebar when the session connects. |
| **Startup commands** | Lines typed into the shell after it opens. |
| **File transfer** | **SFTP, or SCP when SFTP is off**, **SFTP only**, or **SCP only**. |
| **SSH algorithms** | **Modern** offers elliptic-curve key exchanges only. **Compatible** also offers `diffie-hellman-group16-sha512` and `diffie-hellman-group14-sha256` for older servers and network devices. Both support RSA host keys with SHA-2 signatures. Servers that require SHA-1 for key exchange or host signatures cannot connect. |
| **Trusted certificate** | For FTPS, the server certificate's SHA-256 fingerprint you verified. |

### The session tree

- Click a folder to open or close it. Double-click a saved terminal connection to open it in a new tab.
- Use the arrow keys to move through the tree and to open or close folders. Return opens the selected connection or opens and closes the selected folder, and Delete asks before removing the selected item. Type a name to jump to it.
- Drag an item between two rows to place it there, onto the middle of a folder to move it inside, or below the last row to move it to the top level. A folder's top and bottom edges place the item before or after that folder, so folders change places as easily as connections. The tree scrolls when you drag near its top or bottom edge, and a closed folder opens when you hold an item over it.
- The sort button next to **+** lists items in your custom order, **Name (ascending)**, or **Name (descending)**, with folders first. Dragging an item between rows while sorted by name keeps the order on screen as your custom order and switches to **Custom**, so the item stays where you dropped it.
- **Search sessions** filters the tree. Searching for a folder lists everything inside it.
- A dot after each visible saved host shows whether its SSH port answers. See [Safety](#11-safety).
- Command-click to select or deselect individual sessions. Shift-click to select a range. Right-click a selected row to move the sessions, share eligible SSH or SFTP entries with a team, or delete the local entries after confirmation. Right-clicking an unselected row targets that row only. Leave folders out of a batch.

Use **+** to create a folder or connection, save the current connection or discover hosts. The **⋯** menu contains sorting, import, export, expand, collapse and paste at root.

Right-click a session for:

| Item | What it does |
|---|---|
| **Open in tab** / **Open in new window** | Opens the session. |
| **Session properties** | Edits the connection form. |
| **Rename**, **Copy**, **Cut**, **Paste**, **Delete** | Manages the item. Deleting removes only the saved item; open connections and remote files are unaffected. |
| **Environment** | Tags the session as Production, Staging, Test, or Development. |
| **Allow AI agents** | Lets agents use this session. See [AI agents](#15-ai-agents-mcp). |

Right-click a folder for **Open all in tabs**, **Save current connection here**, **New folder**, **Export folder**, **Environment** (sessions inside inherit it), and the same edit items.

### Discover hosts

**Discover hosts** finds SSH services on this network through Bonjour, Tailscale peers, and running EC2 instances through the AWS command-line tool with your own profile. Review the list, choose a username, and add the ones you want to a new folder. EC2 instances can be added as AWS Systems Manager (SSM) sessions. Nothing is added until you choose. Switching the source or closing the sheet stops the search in progress. The Tailscale and AWS tools must finish within their time limit and print at most 16 MB; if one is not installed, the sheet says so.

## 3. SSH

### Sign-in methods

- A password, an Ed25519, ECDSA, or RSA key, keys from `ssh-agent`, or the Gloamux key in this Mac's Secure Enclave.
- Servers that ask their own questions (keyboard-interactive), such as a verification code after the password, show them in a sheet. The session's password answers the first password question. Answers are never saved.
- **Sign-in** in a saved session's settings chooses **Password or key**, **Answer the server each time** (no saved password; every question is shown), or **Session key each time**.
- Like OpenSSH's `SendEnv LANG LC_*`, the shell is offered this Mac's language settings (`LANG` and `LC_*`) and the usual terminal modes, including UTF-8 input, so non-ASCII text and backspace work on servers that accept them.

### SFTP gateways and session keys

Some access gateways allow only `sftp` and give a new session key in place of the user name.

- Choose **New session from sftp command** in the command palette, or paste the command into the palette. The command can span lines and include `lcd`, `cd`, `get`, and `put`.
- Gloamux reads the host, port, sign-in, and folders, and shows options it leaves out under **Not included**. A command whose options change the route or run programs, such as `-J` or `ProxyCommand`, is refused.
- **Save and connect** saves the session and copies the files in the command. **Replace existing files** is off unless you turn it on.
- Later, open that session and enter the new key. You can paste the key alone, `key@host`, or a whole new command; a command for another host or port is refused.
- The key stays in memory until Gloamux quits, the vault is locked, or the server refuses it. It is never saved. These sessions reconnect on their own with the key in memory, and ask for it again if it is gone. They cannot be jump hosts.
- **Remote folder** and **Folder on this Mac** in the session's settings choose what File Transfer opens first.

### Host keys

Distribution builds remember the approved host list and its verification file in this Mac’s Keychain. After an upgrade, a move or a restore, missing or mismatched records require a separate fingerprint check for each server. Confirm the fingerprint with the server administrator. Approving one host only restores trust for that host.

- The first connection to a server shows its fingerprint. Compare it with the server's real fingerprint before you trust it.
- In the Default layout, a changed SSH host key opens a comparison of the saved and new fingerprints. After verifying the new fingerprint, choose **Replace key and connect** to continue signing in. **Keep saved key** stops this connection. You can still choose **Review host key** in the error message.
- **Settings › Safety › Host key history** lists every key you trusted, replaced, or declined, and changed keys that blocked a connection.

### Reconnecting

- Typing `exit` or `logout` normally closes the tab. If a file transfer still needs the SSH connection, the tab stays open and the transfer continues after the shell exits. As with `ssh`, connections still open through the tab's port forwards are let finish first: the tab says it is waiting and closes when they end. A forward nothing is using does not keep it open. Use **Open terminal** to open a new shell on the same connection. A shell ended by a signal keeps its tab for **Restart session**.
- If the connection drops, the tab stays open with **Reconnect**, and the tab shows a red mark. **Connection lost** appears under the last output, and whatever a full-screen program left on the terminal (its screen, colors, and modes) ends with it. The connection settings appear above the earlier output, so you can change them, for example add a jump host, before you reconnect; the output below gets shorter as the settings grow. While the tab connects, its button turns and says what it waits for, such as Touch ID.
- When the tab connects again, the screen starts clear. The earlier connection's text stays in the scrollback above it.
- With **Reconnect automatically** on in **Settings › Terminal**, a dropped connection connects again after 1, 5, 10, 15, and 30 seconds, saved or not. A quick connection signs in again with its key, or with the password or passphrase that worked, which Gloamux keeps at least until it quits. Sessions set to ask before each connection ask for Touch ID or the Mac password first, and a session whose session key is gone asks for the key. If you cancel, reconnecting stops until you choose **Reconnect**. **Disconnect** or closing the tab stops it, even during an attempt.
- A dead connection is noticed without waiting for the idle check: when what you type gets no answer for 3 seconds, the connection is checked, and a server that does not reply within 8 seconds ends it as lost. Typing that never echoes, such as a password, checks at most every 30 seconds.
- After the Mac wakes, and when its network changes, for example a VPN goes down or comes up or Wi-Fi switches, every connection is checked at once. After a network change, connections that are waiting to reconnect, or that stopped trying, try again at once.

### Port forwarding

1. In a connected SSH pane, choose the **Port forwarding** button (⇄) in the pane header.
2. Choose the **Forwarding type**: **Local port forwarding**, **Remote port forwarding**, or **Dynamic SOCKS proxy**. Then enter the port, and for local and remote forwards the **Destination host** and **Destination port**.
3. Choose **Start forwarding** to run it now, or **Save rule** to start it every time the session connects. A quick connection that is not saved keeps the rule only while its tab is open.

**Active forwards** lists what is running, with connection counts, and **Stop** ends one. Listeners use loopback by default. In the Workbench layout, **Tunneling** lists running forwards with their connection counts; stop one there, or choose **Manage** to edit the session's rules. The menu bar icon starts and stops sessions that have saved rules.

### X11 forwarding

1. Start XQuartz with the Workbench **X server** button or `gloamux xserver start`.
2. Turn on **Forward X11** in a trusted session's properties.
3. Remote X11 programs open on this Mac while that SSH shell is open.

XQuartz's default DISPLAY (the launchd socket path) works as it is; no DISPLAY override is needed.

## 4. Passwords, keys, and the vault

### Shared assets and local protection

Select a team with a valid seat. Newer builds load Shared assets automatically. Choose Refresh to see changes made by others. Members can read. Owners and admins can add, edit and delete. Confirm the team name before saving. SSH and SFTP entries share only the name, host and port. Commands and Runbooks share their full text, so remove secrets first. Personal connections are never uploaded automatically. Shared content is never applied or executed automatically. After a version conflict or network interruption, refresh before deciding whether to retry.

In distribution builds, verify the fingerprint with an administrator before trusting an unverified host again. Open connections manually if an old tab layout cannot be verified. Locking the workspace cancels pending sign-ins and drops temporary passwords. Established connections can stay open.

Macros, startup commands and imported Runbooks are checked for common plaintext secrets. Flagged existing startup commands are skipped and the original is preserved. Import regular UTF-8 Runbooks up to 2 MiB with no symbolic links or additional hard links. Detection can flag harmless text or miss custom formats. Review the full text before sharing. Enter passwords through login prompts or use the vault.


### Sign in once

After a password or key passphrase works, Gloamux keeps it on this Mac, sealed with a Secure Enclave key, so later connections need no typing. New connections start with **Confirm each connection with Touch ID** on; turn it off in **Session properties**. A new session's first connection does not ask, because nothing is saved for it yet; type the password, and later connections ask before using it.

**Saved passwords** lists them after Touch ID or the Mac password, with the sessions that use each one, to show, copy, or delete. A copied password is cleared from the clipboard after 60 seconds.

### The password vault (optional)

The vault is a separate store sealed under a master password.

In a distribution build, an existing vault with no local version record or a different digest requires review. Enter the master password in the sidebar. Choose **Trust this copy** only if you recognize its source and intend to use it. **Cancel** leaves it locked. If the file is missing, restore your backup before continuing unless you intend to start with an empty vault. Reopen the workspace if a file changed while it was open. Neither Touch ID nor the CLI can approve a restored vault.

- Unlock it once after opening Gloamux. Until you lock it or quit, no connection asks for Touch ID or the Mac password.
- While it is locked, a session with **Confirm each connection with Touch ID** asks each time; other sessions connect with the password remembered on this Mac.
- When the vault section is collapsed and locked, its Touch ID button unlocks it.
- An account already in the vault shows **In vault** in the connection form. Open it to update the password with the one typed, or to remove it. **Add to vault** saves a password before it has signed in.
- **Lock vault** locks it at once. Passwords remembered before you created the vault stay on this Mac.

### Keys

- **Choose private key** uses an existing private key, such as an EC2 `.pem` file: OpenSSH, PEM (PKCS#1, SEC1, and PKCS#8), or PuTTY `.ppk` files with Ed25519, ECDSA, or RSA keys. Its menu includes **Choose key file** and **Generate new key file**. Generation writes an Ed25519 private key and its `.pub` file in `~/.ssh`, with a required passphrase and optional comment. Keep the private key on your Mac and put the public key in the server's `~/.ssh/authorized_keys`.
- **Create public key** creates a P-256 key in this Mac's Secure Enclave. **Show public key** shows that Gloamux key's OpenSSH public key, independently of any private key file selected beside it. Choose **Use for this connection** to use the Secure Enclave key. **Regenerate** replaces it, so servers must receive the new public key.
- Removing a key with × asks first. The saved session stops using it, and while the vault is unlocked, the account's saved password and the key's passphrase are deleted too.
- An older Secure Enclave key that still asks for Touch ID shows **Needs Touch ID**. Switch to the Gloamux key to stop the prompt.

### Lock the workspace

**Window › Lock workspace** (⌃⌘L) covers every window until you unlock Gloamux with Touch ID or the Mac password: terminals, File Transfer, tool windows such as Background Jobs, Settings, and open sheets and questions. The menu commands that open or change something are off. **Settings › General › Lock the workspace** locks it after a time without use.

Each window locks on its own. While a window is locked, `gloamux` commands and agents cannot read, type into, or change its tabs, even when they are sent through another window. `gloamux tabs list` shows only their names, and a runbook or a confirmed command does not continue there until you unlock it. Transfers, background jobs and commands that already run on a server go on, and a request that waits for your review is still there afterwards.

## 5. Terminal

### Basics

- The cursor follows the shell while the mouse selects text. Text rewraps when the width changes.
- New output keeps the bottom in view, even with text selected. Scroll up to stay where you are; scrolling back to the bottom follows the output again. While you hold the mouse button to select, the text stays still and catches up when you let go.
- Input methods compose over the cursor.
- ⌘-click a link to open it, both links that programs mark (OSC 8) and plain web addresses.
- vim, tmux, htop, and similar programs get mouse clicks, drags, and the wheel. Hold Option to select text instead.
- Pasting several lines shows them first, so you can check or edit them.
- At a shell prompt, click in the command to move the cursor there. In a command of several lines, such as one pasted with `\` at the end of each line, ↑ and ↓ move to the same column of the line above or below, as in Terminal; ↑ on the first line still shows the previous command. Gloamux types ← and → for you, so this works in bash, zsh, and other shells, local or over SSH. Full-screen programs, programs that read the mouse, and password prompts are left alone. Turn it off with **Click to move the cursor in a command** in [Settings › Terminal](#terminal).
- Copy joins lines the terminal wrapped and leaves out the blank space at the end of each line. Double-click selects a whole path or host name, including `/ - + \ ~ _ .`.
- Control-letter shortcuts such as Ctrl-B (tmux) and Ctrl-U are forwarded even when macOS supplies an already-encoded control character.
- Keys send what xterm and iTerm2 send: Shift-Tab, F1 to F12, Insert, Home, End, and Page Up/Down, with Shift, Option, and Control on the arrows and function keys (for example `ESC [1;5D` for Control-←), and ⌃2, ⌃6, ⌃-, and ⌃/ as control characters. Bold text in the eight basic colors shows in their bright versions, italic text in the font's italic (or slanted when it has none), and faint text dimmed.
- Programs written for VT100 and VT220 terminals, such as older menus and network devices, draw as they expect: DEC line-drawing characters (through G0 or, with Shift Out, G1), the British character set, repeated characters, horizontal scrolling, soft reset, and newline mode, in which Return also sends a line feed.
- The bell flashes the terminal or plays a sound, and marks a tab you are not looking at. When Gloamux is in the background it also bounces the Dock icon.
- Copy on select, middle-click paste, word characters for double-click, and trimming or joining pasted lines are in [Settings › Terminal](#terminal).
- **Terminal › Paste from history** (⇧⌘H) lists text copied from or pasted into terminals since Gloamux opened, newest first. Text with a recognized secret is never kept.
- **Terminal › Copy mode** (⇧⌘C) moves through the text with the keyboard: arrows or `h j k l`, `w` and `b` by word, `0` and `$` to the line ends, Control-U and Control-D by half a screen, `g` and `G` to the top and bottom, `v` to start a selection, `y` or Return to copy it, and Escape or `q` to leave.
- **Terminal › Show timestamps** (⇧⌘E) shows beside each line when it last changed.
- Pictures that programs such as `imgcat`, `chafa`, `img2sixel`, and `kitten icat` send with sixel graphics, the iTerm2 image protocol, or the kitty graphics protocol appear in the terminal and scroll with the text. Local shells and SSH sessions also tell programs the terminal's size in pixels, which some of them need to size a picture.
- Running `sz FILE` on the server saves the file on this Mac (in Downloads unless you choose another folder); running `rz` asks which files to send. A bar over the terminal shows the progress, with **Cancel**; a cancelled download leaves no partial file and no stray data on the screen. A file that already exists is kept, and the new one gets a number. Commands that a server asks to run on this Mac are always refused.
- **Terminal › Text encoding** switches a session to UTF-8, Big5, GB18030, Shift JIS, EUC-JP, EUC-KR, or ISO Latin 1. Saved sessions remember it.
- **Terminal › Read-only** stops your typing from reaching the session.

### Shell integration

Local zsh reports each prompt, command, exit status, and folder. For bash, zsh over SSH, or another local shell, choose **Terminal › Session tools › Enable shell integration**, or turn on **SSH shell integration** in **Settings › Terminal**. Then:

- ⌘↑ and ⌘↓ jump between prompts. ⇧⌘A selects the last command's output.
- The pane header shows the last command's result and how long it ran. Click it for the **Command history**, where you can copy a command or its output.
- When a command that ran 10 seconds or longer (see **Notify after long commands**) finishes in a tab you are not looking at, the tab gets a dot and macOS shows a notification.
- ⌘T opens a new local terminal in the focused local terminal's folder.

### Find

⌘F searches the terminal and its scrollback as plain text or a regular expression and highlights every match. ⌘G and ⇧⌘G step through them.

When you switch tabs or return from File Transfer, a terminal at the bottom keeps following new output. If you scroll up, the tab remembers your reading position and selected search match while they remain in the scrollback. If the line has expired, you can read from the oldest remaining line. Type to return to the bottom.

### Session Log page

Release builds encrypt each Session Log entry with a key held in the local Mac Keychain for that workspace. Opening a workspace converts older records in place. Verify access on the original Mac at the original path before moving anything. Keep the original file if a save or verification warning appears. Older copies may still be readable. Settings backup and personal sync exclude this history.

If a write fails, the process that recorded the events temporarily keeps them in memory, up to 32,768 rows or 32 MiB per writer. It retries on the next write, refresh, export or normal exit. Export is blocked while events remain unsaved. Restore write access and refresh Session Log before quitting. Unsaved events can be lost if the process exits or the outage fills the memory buffer.

Each CLI history operation requires approval. Save exported text, JSON, CSV and optional terminal .log files in a private folder outside sync services. Anyone with file access can read them. Screen recordings and approved screenshots can contain visible secrets.

For Plus background jobs, use variables already set on the server. A recognized secret in the command stops submission. Server output may still contain secrets. Seven days after a new job ends or is confirmed lost, the next check, read or job start removes its remote command and output. Cleanup requires another connection. Local Session Log records keep their usual retention.

- Open it with **Session Log** in the Default toolbar, the Classic toolbar, or the Workbench ribbon, from the **Terminal** menu or the command palette, or by right-clicking a saved session, which shows only records that match its name.
- It lists every connection: when, where, through which jump hosts or proxy, and how it ended. Select one to see what happened in it, in order:
  - **Commands**: each command run in the terminal, however it was entered: typed, recalled, pasted, broadcast, or sent by a quick command, runbook, agent, or `gloamux tabs`.
  - **Files**: downloads, uploads, new folders, renames, deletions, and permission changes.
  - **Connection**: the jump hosts and proxy it went through, sign-in, port forwarding, whether each `ssh` run in the terminal connected, and how it ended.
- Search finds commands, paths, hosts, and names. **Download log** saves one record as text, with its terminal log when there is one.
- In **Filter**, select **Include command output** to search saved responses in Free or Plus. Click an excerpt to jump to the command and its timestamp. Click × next to the filter to keep your query and clear the filters. Plus also offers **Semantic search**, which ranks sessions offline by the meaning of commands and captured output (try `gloamux history list 50 timeout --semantic`).
- In Default, switching views and back restores your search, selected connection and place in its events. Opening Session Log from a saved session starts a search for that session.
- In Plus, **Command typo protection** is on by default. Turn it off in **Settings › Safety** or run `gloamux settings set safety.typo-guard off`. Local rules check text terminals, the compose bar, broadcast, MultiExec and `gloamux tabs run` before execution. A warning pauses commands such as `rm -fr xxx. *` or `write erase` for confirmation. A suggested correction fills the prompt without pressing Return. Apple Intelligence is optional and can add explanations and suggestions.
- With Plus on a supported Mac running macOS 26 or later, enable **Settings › General › Apple Intelligence** (`gloamux settings set apple-intelligence on`). It’s off by default, which hides dependent controls and disables AI policies. Open **Apple Intelligence** in a record or right-click a command to **Explain this session** or **Draft Runbook** locally. Review and edit the draft before saving. Drafting never executes commands (`gloamux history ask`, `gloamux history runbook`).
- In Default, right-click a live terminal tab and choose **Apple Intelligence**. In a split, use **⋯** on the session bar. **Terminal › Output and sharing** also offers **Explain output with Apple Intelligence** and **Brief for Agents** (`gloamux tabs ask`, `gloamux tabs brief`). The card explains redacted output locally or prepares a brief to edit before sharing. It shrinks when you type in the terminal or after 10 idle seconds. Hovering or editing in the card keeps it open.
- You can also draft **Output triggers** (`gloamux triggers draft`) and **Read-only command rules** (`gloamux agents draft-rule`) in plain language. The command palette (⇧⌘P) tries an offline search by meaning when there are no exact matches.
- When the window leaves the page too little room for both columns, it shows the list and the chosen connection one at a time. **Session Log** at the top of a connection goes back to the list.
- A command is read from the line the terminal shows when you press Return, so a password the server does not show is never recorded, and likely secrets in a command are masked. Text typed into editors and other full-screen programs is left out. Inside tmux, screen, or Mosh a command is recorded when its prompt shows `user@host`. A terminal that opens on this Mac is not a connection and has no record.
- When you run `ssh` in the terminal to go on to another server, the record says **SSH connected** or **SSH connection failed** with the reason `ssh` showed. Answers to its questions, such as `yes` for a new host key, are not commands. It is left out when `ssh` hides its errors (`-q`, `-E`, or redirected), holds a tunnel open without a session (`-N`), or runs from an alias or script.
- The options menu exports the list as CSV or JSON, clears it, or turns it or **Record commands** off. Right-click a record to delete it.
- Captured output appears below its command in **All**, **Commands**, and the downloaded text. Gloamux uses shell integration marks or a matching shell prompt to find the end of the output. Commands without captured output appear on their own. Full-screen editors such as Vim keep the launch command. Recognized secrets are masked, and session keys are shown as their first four characters.
- Session Log keeps up to 2,000 recent connections for up to one year from their start. A session that just ended counts as recent even if it started much earlier. Clearing or pruning the log keeps connections still open in this workspace, including those in a separate CLI process. A long connection can exceed 64 MiB without losing its opening event or earlier commands. The file can grow with the amount of output captured. Export records you need to keep beyond the retention period to a private location.

### Session logs

- **Terminal › Recording and logs › Start session log** (⌥⌘L) saves what a terminal shows to a file, as plain text or with escape sequences. Likely secrets are masked.
- **Settings › Terminal › Log every session** logs every terminal from when it opens.
- **Terminal › Recording and logs › Show session logs** opens the folder in Finder.
- **Terminal › Output and sharing › Save output** (⇧⌘S) saves what the terminal shows. **Open output in text editor** opens it in your text editor.

### Recordings

- **Terminal › Recording and logs › Start text recording** (⌥⌘R) records what a terminal shows, never what you type.
- Access keys, tokens, private keys, and password values are replaced with `[REDACTED]` when the recording is saved.
- **Terminal › Recording and logs › Recordings** replays them at up to 4× speed and exports them as asciinema `.cast` files.
- Stopping a recording returns at once; Gloamux masks and writes the file in the background, so the window keeps working. Two recordings of the same tab stopped within one second get separate files.
- If a recording cannot be saved, **Recording not saved** appears at the bottom of the window. Gloamux keeps the recording until you choose **Try again** or **Discard**.
- Quitting stops running recordings and waits until they are written. If one cannot be saved, Gloamux asks before quitting: **Don’t Quit** keeps it for another try, **Quit Anyway** discards it.

### Window video

- **Record window video** in the toolbar, to the left of the browser button, or **Terminal › Recording and logs › Record window video** (⇧⌘R) records the whole workspace window as a video, whatever it shows: every tab and split, **File Transfer**, and the **Session Log**. No sound is recorded. In the Classic and Workbench layouts the button is next to **Layout**.
- The first time, Gloamux says what a video records and asks before it starts. `gloamux videos start --yes` answers the same question.
- macOS also asks for permission once. Turn on Gloamux in **System Settings › Privacy & Security › Screen & System Audio Recording**, then record again. macOS may ask you to reopen Gloamux, and may ask again after an update.
- While it records, the button shows a red dot and the time. Click it or press ⇧⌘R to stop. The file is finished, and **Recording saved** appears with **Show**.
- Recording pauses while a sheet is open on the window, such as a password prompt or a confirmation, and while the window is in the Dock. The button turns orange. The paused time is cut out of the video. Switching tabs or views, splitting, closing a tab, and a dropped connection do not pause it.
- The video keeps the size the window had when it started. A window resized later is scaled to fit, with black bars where its shape no longer matches.
- Recording ends when you stop it, when the window closes, and when Gloamux quits, which finishes the file first. It also stops at 4 GB, or when less than 1 GB of disk space is left, and says why. Up to 4 windows can record at once.
- Choose the format, quality, frame rate, pointer, and folder in [Settings › General › Window video](#window-video-settings).
- Videos are saved in **Downloads** unless you choose another folder, readable only by your account. While one records, its file has a hidden name that starts with a dot. **Terminal › Recording and logs › Recordings** keeps a history of every video Gloamux saved, in whichever folder, under **Window video**, and plays and exports each one; **Move to Trash** there moves the file to the Trash. A video moved or deleted in the Finder stays on the list marked **File not found** until you choose **Remove from List**; the list checks again when you switch back to Gloamux. **Clear History** empties the list and leaves the files where they are. Videos from before this setting, in the `videos` folder of Gloamux's data folder, are added to the list once. The file is written in two-second pieces, so after a crash the part up to the last piece still plays; it gets its name and appears in the list at the next launch.
- Nothing in a video is masked. Anything the window shows, such as a password a program echoes, file names, and output, is in it.

### Colors

**Terminal › Colors and highlights › Import color scheme** applies an Xshell `.xcs` color scheme to the session, and **Import highlight set** applies an Xshell highlight set. **Use default colors** goes back to the workspace theme.

### When a session gets stuck

These are in the **Terminal** menu. All but **Reset terminal** are also there when you right-click a tab, for that session.

| Command | What it does |
|---|---|
| **Reset terminal** | Starts the terminal again as a full reset leaves it: colors, modes, character sets, and the alternate screen go back to normal and the screen clears. Use it when a program left the terminal garbled or the keys stopped working as they should. The connection and the shell stay as they are, so nothing is asked again, and earlier lines stay in the scrollback. |
| **Clear scrollback** | Forgets the lines above the screen. |
| **Send signal** | Sends **Break** or SIGINT, SIGTERM, SIGHUP, SIGQUIT, or SIGKILL over the SSH shell's channel. The server decides what happens; OpenSSH delivers a signal to the shell itself, not to the program in front. **Break** is for serial consoles behind a console server. |
| **Restart session** | Ends the connection, if it still has one, and connects again with the same settings. A key, or a password or passphrase that already signed in, signs in by itself; anything else is asked again. It starts at once, without waiting for an old connection that stopped answering, for example after a VPN change. |

## 6. Tabs, panes, and windows

### Tabs

- Tabs shrink to fit the bar while their titles stay readable. When more are open, the bar shows as many as fit between two arrows and + stays at the right: click or hold an arrow, or scroll the mouse wheel or swipe over the tabs, to see the others (up shows the earlier ones), and a new or chosen tab scrolls into view. Hold the pointer over a tab to see its full name: a saved session's name followed by (Saved), or the address of a connection that is not saved. A tab you are not looking at shows a ring when new output arrives.
- Right-click a tab for **Rename session**, **Duplicate session**, **Move session to new window**, **Read-only**, **Restart session**, **Clear scrollback**, **Send signal**, **Move session left**, **Move session right**, and **Close**. See [When a session gets stuck](#when-a-session-gets-stuck).
- **Duplicate session** opens the same session again next to it. A saved session connects again, and a local terminal starts in the same folder. A connection that was not saved, such as a quick connection, opens another shell on the same signed-in connection without asking for the password; the connection stays open until the last of its tabs closes. Once such a connection has ended, the duplicate is a New connection form with the same host and account, waiting for the password.
- ⌘1 to ⌘8 select a tab by position, and ⌘9 selects the last. ⇧⌘] and ⇧⌘[ show the next and previous tab.
- A tab moved to its own window keeps its connection. The button at the right of that window's title bar, or **Window › Move window to tab bar**, puts it back.

### Split panes

- Drag a tab onto the left, right, top, or bottom edge of a pane to split it on that side, or onto the middle of a pane to show it there.
- ⌘D splits the current pane side by side, and ⇧⌘D splits it top and bottom. Only connected sessions and local terminals split.
- A split shows as one **Workspace** tab whose tooltip lists its panes. Each pane has its own header; drag the header to another edge to move the pane, or onto the tab bar to make it a separate tab again. The × in a pane header disconnects and closes that session.
- Every pane can be split again, and the dividers can be dragged.
- ⇧⌘↩ maximizes or restores a pane. ⌥⌘I types into all panes of the split at once. **Close split view** turns the panes back into tabs.

### Windows

Use **File › New Window** (⌘N), or right-click the Dock icon and choose **New Window**. Each window has its own tabs and uses the same saved connections. Closing the last workspace window quits Gloamux.

## 7. Files

### Files sidebar

1. In the Default layout, choose **Files** in the toolbar.
2. The sidebar shows the focused pane's files: a server pane opens at its login folder, and a local terminal opens at your home folder. Click another pane and the tree switches to it.
3. Click the arrow to expand a folder, double-click to go into it, and use `..` or ⌘↑ to go back up.

- ⌘-click or ⇧-click selects several files to download at once.
- **Upload** in the sidebar title sends files to the selected folder. You can also drop Finder files on a folder.
- Right-click for **Open**, **Expand** or **Collapse**, **Quick Look**, **Download**, **Rename**, **Delete**, **New folder**, **Show in Finder**, and **Copy path**.
- **Follow terminal folder**, at the bottom, keeps the tree on the shell's current folder. It is off by default.
- **Refresh** first checks that the connection still answers. If the server does not answer within a few seconds, for example after the network dropped, the session ends as lost at once and the sidebar shows **Connection lost** with **Reconnect**, instead of each folder waiting to time out. **Refresh** in File Transfer checks the same way.
- Drag the sidebar's edge to resize it.

### Transfer progress

Each upload and download gets a row at the bottom of the files sidebar with the percent, time left, and size left. Up to five rows show at once. A finished row stays for 10 seconds.

### File Transfer (two panes)

The Transfers queue adjusts to the available window height. Drag the divider to choose a height for this window. Switching to the terminal and back keeps that height. Double-click the divider to restore automatic sizing.

This Mac is on the left, a connected server on the right, and the transfer queue below.

- In Default, the empty server pane lets you choose a connected server or open a new SSH connection. Signing in returns you to File Transfer with the same folder on your Mac. If you switch away to another tab while signing in, Gloamux keeps you there.

- Open it with **File Transfer** in the Default toolbar (the tab bar picks the server), the Classic **File Transfer** button, or **Two-pane** in the Workbench SFTP panel.
- Drag files between the panes or use the arrow buttons. Folders copy with everything inside them.
- When names are already taken, choose **Replace** or **Skip existing**.
- The queue starts with two slots for independent transfers. Every two seconds it measures aggregate upload and download throughput. With a backlog it adds one slot if throughput averages at least 2 MiB/s per slot, up to five. After two slow samples it lowers the limit one slot at a time, allowing active copies to finish. Smaller known files usually start first, including files inside a folder. Over SFTP a folder copies four of its files at once; if one fails, those already copying finish and no more start. File lists refresh the folders that transfers changed once for each batch. Earlier waiting items get regular turns. Transfers with overlapping reads and writes preserve their order, and a single FTP or FTPS connection transfers one item at a time. On folder retry, a missing destination file is copied again.
- Transfers write to a temporary name first and then replace an existing file in one step, so a failed or cancelled transfer leaves the existing file intact. An SFTP server that cannot replace a file in one step refuses the overwrite and keeps its file. A transfer interrupted by an SSH outage waits for the session to reconnect and releases its queue slot. Gloamux checks the route, host key and source metadata before resuming. If automatic reconnection stops, use **Try again**. Disconnecting manually cancels the transfers in that tab.
- What a transfer copied is written down before the file goes into place, so after a crash, a forced quit or a lost connection Gloamux knows each temporary copy and whether the last step happened. A copy that stopped for a reason that goes away (no connection, no permission, a full disk, a disk that was taken out) is kept, and its row says what it waits for; **Try again** goes on after what was copied, also when only the last step is left. A copy that something else changed, or whose source changed, is never continued or deleted: it starts over with a new temporary name. When the list of unfinished transfers cannot be saved, a transfer is refused rather than started without it. A temporary copy is deleted only on the server and account it was made on.
- Over FTP and FTPS, a name that is a link, a link to a link, a broken link, or a folder is never replaced, and neither is a name the server does not describe: Gloamux reads `MLST` and the parent's `LIST`, and refuses when they do not say it is an ordinary file. A server that hides links cannot be detected, and an instant remains between the last listing and the rename. SCP cannot resume or compare a copy.
- Right-click a remote item for **Download**, **Edit on this Mac**, **Change permissions**, **Rename**, **Copy path**, **Quick Look**, **New remote folder**, and **Delete**. Right-click a local item for **Upload**, **Quick Look**, **Show in Finder**, **Rename**, **New folder**, and **Move to Trash**.
- Press Space for Quick Look. Drag a remote item to Finder to copy it there.

### Edit on this Mac

**Edit on this Mac** opens a remote file of up to 100 MB in its default Mac app, or TextEdit. After you save it there, the files sidebar and the File Transfer queue show **Upload**. Gloamux checks that nobody changed the server's copy since you opened it, asks before replacing it, and keeps the file's permissions.

### Quick Look

**Quick Look** previews remote files up to 100 MB. They are copied to a private temporary folder for the preview and deleted afterward.

### Protocols

SSH sessions use SFTP, legacy SCP, or SFTP with SCP fallback when the server has no SFTP subsystem. FTP and FTPS sessions use FTP, explicit FTPS, or implicit FTPS. FTPS encrypts commands and data. Plain FTP sends everything, the password included, unencrypted.

## 8. Remote desktop

1. Choose **New connection** and expand **RDP** (Windows Remote Desktop) or **VNC** (including macOS Screen Sharing).
2. Enter the host and account. **Remember password** keeps the password after the first successful sign-in.
3. To carry the whole connection over SSH, choose a saved SSH session under **Through SSH**. VNC desktop traffic is unencrypted, so an SSH tunnel protects it. Mac account sign-in encrypts the credentials. Classic VNC password authentication does not encrypt the desktop stream. The desktop opens only its own tunnel through that session, not the session's saved port forwards, and asks about the session's host key and sign-in questions in the desktop pane.

- RDP checks the server certificate and supports Network Level Authentication. VNC supports a classic VNC password, or a Mac account name and password for Screen Sharing.
- An RDP desktop follows the size of its pane. In the connection settings, **Resolution** can fix the remote size, with the image scaled to fit the pane. **Optimize for Retina displays** is available when fitting to the window. **Connection quality** ranges from Best quality (LAN) to Fastest (slow network).
- With **Share clipboard** on, text copied on either side can be pasted on the other, for RDP and VNC.
- The header has a full screen button. A dropped connection reconnects on its own when **Reconnect automatically** is on.
- Printers, smart cards, sound, microphones, cameras, and shared folders are not redirected.

## 9. Other connections

Open or save these from the **Other connection** section of the new connection tab:

| Kind | Settings |
|---|---|
| Serial port | The device (from the connected ones), speed from 300 to 921600, data bits, parity, stop bits, flow control (RTS/CTS, DTR/DSR, or XON/XOFF), and text encoding. |
| Telnet | Host, port, and text encoding. |
| Mosh | Host, user, and SSH port. Uses the `mosh` installed in your login shell. |
| Docker container | Container (the picker lists running ones), context, shell, and user. |
| Kubernetes pod | Pod, context, namespace, container, and shell. |
| AWS Systems Manager | Instance, profile, and region. |

The serial device menu loads when the form opens and refreshes every second while Serial port is selected. A new, blank form fills in the device and name when exactly one USB serial adapter is connected. With multiple adapters, choose one from the menu; existing saved devices and typed paths are kept. The menu also includes Bluetooth and system ports and has **Refresh** for an immediate scan. The command line lists the same available paths with `gloamux sessions serial-ports`.

## 10. Automation

### Quick commands

The **Quick commands** sidebar saves single-line commands.

- **Add command** saves one with a name. **Filter commands** searches them.
- **Insert** types the command into the selected terminal without pressing Return, so you can edit it.
- **Run** shows the command and destination first, then types it and presses Return.

### Output triggers

**Settings › Triggers** watches every terminal's output. **Add trigger**, then set a **Name**, a **Pattern** (text or regular expression, with **Match case**), and the **Action**: show a notification, play a sound, or mark the tab. Each rule fires at most once every 10 seconds per terminal. Triggers never type anything. Matching runs beside the terminal, so the action follows the line by a moment; when output arrives faster than it can be matched, the excess is skipped, and a rule can miss a line in that flood.

If `triggers.json` in the workspace folder cannot be read or is damaged, **Settings › Triggers** says so and Gloamux does not change the file. Repair or restore it, then choose **Try again**.

### Runbooks

**Terminal › Runbooks** keeps Markdown runbooks with `sh`, `bash`, `zsh`, or `console` code blocks.

1. Choose a session.
2. Run one block, or all of them, after confirming the commands and destination. A warning appears for tagged environments.
3. With shell integration, Gloamux waits for each block, stops at the first failure, and keeps each block's exit status and output.

Results follow the command text when you move a block. Check the destination and time beside each result. A runbook larger than 2 MiB shows only a preview. You can run individual complete blocks, but running the entire file requires splitting it first.

### Typing into several terminals

- ⌥⌘I types into all panes of a split.
- **MultiExec** lets you select target tabs in the window. Check the selection and Production labels before sending. Read-only and disconnected tabs are skipped.
- The Classic compose bar sends one line to **All sessions**.

### Command palette

⇧⌘P finds a saved session, an open tab, or any workspace action, such as splits, layouts, themes, recordings, and runbooks. Type `user@host` to connect directly, or paste an `sftp` command to save it as a session.

## 11. Safety

### Environments

Tag a session or folder as Production, Staging, Test, or Development from its right-click **Environment** menu. Sessions inherit their folder's tag. The tag colors the tab, frames the pane, and shows in the toolbar and the session window's title.

Each pane has one outline, in its tag's color: strong on the selected pane, faint on the others. Without a tag, the selected pane's outline has the theme's accent color. While typing goes to every pane, all of them are outlined in orange.

### Risky commands

In the environments chosen under **Settings › Safety › Confirm risky commands in** (Production and Staging at first), a command that matches a pattern waits for you to confirm it. The patterns cover commands such as `rm -rf`, `shutdown`, `mkfs`, `dd of=`, `DROP TABLE`, `DELETE FROM` without `WHERE`, `kubectl delete`, `terraform destroy`, `git push --force`, `systemctl stop`, and `chmod -R`. Edit them under **Patterns**, one regular expression per line, or choose **Restore defaults**.

### Host reachability

**Show host reachability** opens and closes a TCP connection to each visible saved host's SSH port every few minutes, without signing in, and shows the result as a dot in the tree. Turn it off in **Settings › Safety**.

### Clipboard

Programs can copy to your clipboard with OSC 52 only after you turn on **Let programs copy to the clipboard**. They can never read it.

## 12. Import, export, and backup

### Encrypted iCloud sync (Plus)

1. Enable iCloud Drive on both Macs with the same Apple Account. In **Settings → General → Encrypted iCloud sync**, choose **Set up → First Mac**. Save the generated key in a secure place, confirm and enable sync. Wait for the upload to finish.
2. On the other Mac, choose **Another Mac** and enter the same key. Choosing First Mac again creates a separate set. Your personal catalog merges by ID. Synced preferences initially follow the first Mac.
3. While the workspace is unlocked and Plus is active, the app checks every 30 seconds. Choose **Sync now** to check immediately. Changes and deletions propagate. If both Macs changed the same item offline, choose which edits to keep. For duplicate names or incompatible local settings, fix the affected entries and retry. Back up first if both Macs already have catalogs.

Sync includes folder hierarchy, ordering, environment tags, connection destinations and usernames, the theme, app text size, terminal font, cursor, spacing, opacity, contrast, ligatures, ambiguous character width, bell and Dock bounce. Serial ports, proxy or jump routes, gateway desktops and session-key connections stay local. Passwords, vault data, SSH keys and agents, trust decisions, startup commands, local paths and Team data are excluded. Add credentials on each Mac. Avoid putting secrets in names.

**Turn off** removes the sync key from this Mac and leaves the local catalog and encrypted files in iCloud Drive. Keep your key. Gloamux cannot recover it. Sync is optional and does not replace a backup.

With the app open, use `gloamux config sync-status` or `gloamux config sync-now`. Setup and conflict choices stay in Settings. Never put a sync key in the command line.

### Import sessions

Choose **Import sessions** from the toolbar's **New connection** menu, or **Import** in the tree's **+** menu. Gloamux shows a preview first.

| Source | File |
|---|---|
| Xshell | A session file, a folder of sessions, or a supported `.xts` backup |
| OpenSSH | `~/.ssh/config` or another configuration file |
| MobaXterm | `.mxtsessions` or `MobaXterm.ini` |
| PuTTY and KiTTY | Sessions exported from the registry (`.reg`) |
| CSV | A file with a `host` column |
| Gloamux | A `.gloamuxsessions` file |

Gloamux keeps folders and reads users, ports, keys, proxies, and jump hosts. MobaXterm SSH gateways and PuTTY SSH proxies become jump host sessions, and PuTTY port forwards are kept. Passwords are never imported. The preview lists skipped entries and settings to review, such as key files that were on Windows.

### Export sessions

**Export all sessions** in the **+** menu, or **Export folder** from a folder's right-click menu, writes a Gloamux sessions file, a CSV file, or OpenSSH configuration. These exports contain connection details and key paths. Review them before sharing. Passwords and private key contents are excluded. Key paths in your home folder are written as `~/…`.

CSV columns: `host` (required), and optionally `folder` (for example `Team/Prod`), `name`, `port`, `username`, `protocol` (`ssh` or `sftp`), `identity file`, `proxy type`, `proxy host`, `proxy port`, and `jump` (another row's `folder/name`, or `user@host:port`).

### All settings in one file

**Settings › General › All settings › Export** saves sessions with their accounts, quick commands, triggers, runbooks, host keys, the theme, the layout, settings, and the password vault in one `.gloamuxconfig` file, with a `.sha256` file next to it.

The app asks you to confirm a backup password. Keep it separately from the vault master password. Older backups still open. With the app closed, use `gloamux config export PATH --password-stdin` or `gloamux config import PATH --password-stdin` and supply one line over standard input. The CLI encrypts by default and prompts for a hidden password in a terminal. Use `--plaintext` only for a deliberately readable backup. For a legacy restore, use `config import PATH --plaintext` to review the source and changed categories, then add `--confirm-restore` to apply it.

- The vault stays sealed under its master password, which is not in the file. Passwords remembered on this Mac are not included.
- **Import** checks the file against its `.sha256`, replaces all of these, and restarts Gloamux. The previous ones are kept in the `Backups` folder of Gloamux's data folder first.
- A backup without a vault leaves the current vault alone.

## 13. Appearance and text

- **Color theme** in the toolbar or the command palette offers 87 workspace themes: Gloamux's own, Linux palettes such as Ubuntu, Kali, GNOME, KDE Breeze, Tango, and the Linux console, and popular Visual Studio Code themes such as GitHub, One Dark Pro, Dracula, Tokyo Night, Catppuccin, Nord, and Gruvbox. Search the list by name. Every terminal uses the selected theme.
- **Settings › Text** sets the session font and size, a block, underline, or bar cursor that can blink, and the background opacity over a blurred desktop.
- Powerline and Nerd Font prompt icons work with **System monospaced** and other session fonts. Gloamux includes a symbol fallback, so these icons need no separate font installation. To use a complete patched text face, install it and select it in **Settings › Text › Font**.
- ⌘+, ⌘−, and ⌘0 change the session font in a terminal. Outside a session, or with ⌥ added anywhere, they change the **Application font size** (8 to 28 pt), which sizes the rest of the interface, including buttons and menus.
- **Language** in **Settings › General** offers English, Traditional Chinese, Simplified Chinese, Japanese, and Spanish. By default Gloamux follows the Mac's language. Gloamux's own text changes at once, and the menus macOS draws change the next time Gloamux opens.

## 14. Mac integration

- **Menu bar** · The terminal icon in the menu bar finds and opens saved sessions, reopens recent ones, starts and stops sessions with saved forwarding rules (showing how many forwards are running), and lists tabs whose commands finished. Turn it off with **Show in menu bar** in **Settings › General**.
- **Spotlight** · Saved sessions appear in Spotlight by name, user, and host, never passwords. Choosing one opens it in Gloamux. Turn it off with `gloamux settings set spotlight off`.
- **Shortcuts** · The Shortcuts app offers **Open Saved Session** and **New Local Terminal**.
- **Siri quit protection** · An open workspace stays running when Siri's task service sends its cleanup Quit request. You can still quit Gloamux with ⌘Q or the Dock.
- **Links** · `gloamux://open?id=SESSION_ID` opens a saved session, and `gloamux://new-terminal` opens a local terminal.
- **Dock** · Right-click the Dock icon for **New Window**.
- **Reopen tabs at launch** · In **Settings › General**, opens the sessions and local terminals that were open when Gloamux quit.

## 15. AI agents (MCP)

Agent access is off until you turn it on.

1. Open **Settings › Agents** and turn on **Allow AI agents**.
2. Copy the **MCP command** (`gloamux mcp`) into your agent's MCP settings. For Claude Code: `claude mcp add gloamux -- /Applications/Gloamux.app/Contents/Resources/bin/gloamux mcp`.
3. Under **Allowed sessions**, choose **Add**, or use **Allow AI agents** in a session's right-click menu.

What an agent can do:

- Use `get_workspace_status` to see allowed sessions, available tools for each open tab, the configured and effective review policies, and current review and shared-output counts. `list_sessions` shows the same session information. Passwords and keys are never included.
- Open an allowed session with `open_session`. It waits up to five seconds by default and reports whether the session is ready, connecting, or waiting for sign-in, including Touch ID or the Mac password, or host verification in Gloamux. Use the tab's capability list to choose a tool. The connection protocol alone cannot establish which command syntax a host accepts.
- Read text you share with **Terminal › Output and sharing › Share with Agents**: the selection, the last command's output, or the screen. Recognized passwords, tokens, and private keys are replaced with `[REDACTED]` first. Check what you share, because a secret in another form can be missed.
- Run a command on an SSH session that is open and connected (`run_command`). It runs beside your terminal, on the same connection, and the agent gets its output, error text, and exit status. When the session policy requires review, Gloamux shows the agent, session, destination, reason, and full command in the session's tab. Choose **Run** to approve. If Gloamux is in front, the tab comes forward. If it is in the background, it stays there so it does not take your typing, and a notification says an agent is waiting, without the command; choose the notification to go to the tab. While it runs and for a few seconds after, the pane shows what ran and its exit status. Capture is limited to 128 KiB per command across both streams; terminal control such as colours and escape sequences is removed and recognized secrets are redacted; and a command stops after 30 seconds unless the agent asks for up to 600. At that limit, servers that run SSH as root stop the command; others let it finish.
- Run one line in the live terminal and receive what it prints (`run_terminal_command`), without you sharing it. This keeps the terminal's folder, modes, and sign-ins, and works on network devices and other interactive command lines where `run_command` cannot. It follows the session's approval policy and [what you let agents receive](#terminal-output-for-agents). Gloamux types it only at a prompt, with nothing already typed. One agent's command at a time is followed in a terminal.
- Send several lines, or start a program that stays open, with `propose_command`. It returns at once, and `get_proposal` then gives the output when the terminal was at a prompt. Otherwise, or with **Only what I share**, `sent` means only that Gloamux accepted the input; use **Terminal › Output and sharing › Share with Agents** when the result is on screen. The agent can read excerpts scoped to the tab or session and use the proposal's `shared_output_after` cursor to find newer ones.
- Read a text file of up to 1 MB (`read_file`) over the session's file connection: SFTP or SCP on SSH, or FTP and FTPS. The tab shows the full path and asks you to **Allow** it, under the same rules as `run_command` below; a path from the login folder such as `~/app.env` is written out in full. Recognized secrets are replaced with `[REDACTED]` before the agent gets the text, which comes in parts of up to 2,000 lines and 64 KB. A missing file, a folder, a file over 1 MB, or one that is not UTF-8 text is refused before you are asked.
- For a dotenv file, call `read_file` with `names_only` set to true. Optionally supply up to 128 distinct `keys`. The response lists each name and its state: `set`, `empty`, `missing`, or `unknown`. Without a list it shows recognized assignments. Names use ASCII letters, digits and underscores and cannot start with a digit. A name is `missing` only when the whole file was read and understood. It is `unknown` when the file has lines in another format, defines the name twice with different values, is not UTF-8, arrived only in part, or could not be read. `unknown_reason` then says why, a field with a reason of its own has `reason`, and `next_step` suggests what to do. States that could be told are kept. Values are never returned. Pages count names and omit the file version. In the review for an ordinary file read, choose **Send Names Only** to share these states instead of the text. The usual session policy applies. This option avoids the extra review for sensitive paths.
- Reading sensitive file contents requires review even under Allow all, and so do commands that print credentials without naming a file: environment variables (`env`, `printenv`, `export -p`), service settings (`systemctl show`, `systemctl cat`), container settings (`docker inspect`, `docker compose config`, `kubectl get pod -o yaml`), and stored secrets (`vault kv get`, `gh auth token`). A form that keeps to harmless fields, such as `systemctl show -p ActiveState` or `docker inspect -f '{{.State.Status}}'`, follows the usual policy. Gloamux goes by names and command text, so a script or a file with an ordinary name can still print a secret. Inspect custom rules with `gloamux agents sensitive`. Remove them in the app. Directory listings and field states bypass this extra review.
- Check `gloamux agents output` for the output policy. Recognized secrets are masked by default. You can require review or block affected output, and require review for Production output. Unapproved output is withheld after 15 minutes. Masking can miss unfamiliar formats.

- List a directory with `list_directory` over the same file connection and under the same review policy as `read_file`. Entries include a name, type and size when available. Use `next_offset` for the next page when the result is capped.
- Search names in one directory with `search_files` or matching lines in one file with `search_file_content`. Both use file review and literal, case-sensitive queries on redacted text. Use `limit` (up to 50) and `offset` from `next_offset`. File matches can include up to five `context_lines` on each side. For a clipped match, use `read_file` at its line number. For a split line, pass both `next_offset` and `next_line_byte_offset` as `offset` and `line_byte_offset` on the next read. Each read fetches the current file.
- Select by session ID when names overlap. Use a tab ID whenever several tabs qualify. Gloamux refuses ambiguous targets and checks the connection and permissions again before execution. Only one continuation may be submitted for each failed plan.
- Use `get_session_context` for tab capabilities, policy and observations from this MCP run on the current connection (up to an hour, limited to retained requests). A command that worked once does not establish shell compatibility. `preview_operation` checks policy and common syntax pitfalls locally. No command runs and no approval is granted. `requires_review` reports the current local policy without invoking a model. Submission checks access and remote paths again.
- For commands, edits, plans, browser navigation and browser actions, send a unique `idempotency_key` (1–128 UTF-8 bytes). Identical retries on this MCP connection return the retained request. Within seven days, a matching key under the same client name blocks re-execution even after restart. A different connection cannot retrieve the original output. Verify effects on an unavailable result or after expiry.
- Pass `wait_seconds` (0–25) to `read_shared_output` with the source tab and last excerpt ID. For `read_file` and `search_file_content`, pass the returned `file_version` on subsequent pages to detect changes in redacted text. On `file_changed`, discard earlier pages and start over.
- With Plus, pass the plan’s `revision` as `since_revision` to `get_proposal` for progress and `changed_steps`. Keep previous steps locally. With `wait_seconds`, the call can return as soon as a step changes.
- With Plus, call `begin_task` before starting work and keep the recovery token private. Calling it again rotates the token. For seven days, `recover_task` can show the last 200 non-browser requests tracked since enrollment, subject to current session access. Give the token only to an intended recipient. Recovery shows status, step states, changed paths and snapshot counts. It grants no execution rights. After restart, results missing from saved reports are unknown. Verify remote effects before resuming.
- Use `list_proposals` to find recent IDs on this MCP connection. Poll `get_proposal` with `compact: true` to omit command output. Check `approval` and `execution.outcome` separately. Follow `suggested_action` on errors. A timeout leaves the remote result uncertain.
- `read_proposal_output` can also search (`query`, with up to five `context_lines`), return the last lines (`tail_lines`), or give an outline (`summary`: line count, first and last lines, and lines that look like errors, picked by rules and not by a model). With `cursor` and `wait_seconds` it follows a terminal command that is still running and returns only what is new. `max_output_bytes` (256–65536) limits what one answer returns.
- `read_shared_output` returns the newest excerpts that fit, and only newer ones after a cursor (`next_after`, `remaining_count`). Read one long excerpt in parts with `excerpt`.
- Command previews show up to 16 KiB per stream, or 8 KiB for terminal commands. Pass `stdout_cursor` or `stderr_cursor` as `cursor` to `read_proposal_output` with the proposal ID, stream and one-based plan step if applicable. Follow `next_cursor` while present. Bytes beyond the capture limit (`capture_truncated`) are lost.
- SSH exec commands and plan steps have independent shell state. Use absolute paths. With Plus, check the failed step’s effects before using `resume_plan` on the same connection. Supply the session, original proposal ID and a `replacement` command. Gloamux applies current review rules to the replacement and skipped steps as a new plan.
- Change a text file of up to 1 MB, or create one (`propose_file_edit`). The agent names the text to replace, which must occur exactly once in the file, or gives the content of a new file. When the session policy requires review, the tab shows the exact difference with removed lines in red and added lines in green. Choose **Save** to approve. Gloamux then checks that the file is still exactly as it was when the change was proposed, writes the new version beside it, keeps the file's permissions, and moves it into place in one step; if the file changed in the meantime, nothing is written and the agent is told to read it again. A note at the bottom of the tab then says that the file was saved, or that it was not and why.
- With Plus, run a plan (`propose_plan`): up to 20 commands in order on an SSH session, after one review that numbers every command. They run beside your terminal like `run_command`, stop at the first one that fails (a nonzero exit status, the time limit, or an error), and skip the rest; the agent gets each step's status, output, and exit status. A plan runs without review only when every step could on its own.
- With Plus, use the [browser panel](#browser-panel), once **Browser panel** is on in **Settings › Agents**. See below.

### Terminal output for agents

**Settings › Agents › Terminal output** sets what agents receive of your terminals:

| Choice | What agents receive |
|---|---|
| **Only what I share** | Text you share with **Terminal › Output and sharing › Share with Agents**. |
| **Results of commands agents send** (default) | Also what a command an agent sent printed, for that agent connection alone. |
| **Results and the current screen** | Also what an allowed session's terminal shows (`read_terminal_screen`), whoever typed it. With a cursor, only what is new. |

Each allowed session can have its own choice in its menu there. The screen of a Production session is shared only when you choose it on that session. Under each session you see the choice that holds and where it comes from: set for this session, the general setting, or the Production limit. `gloamux agents status` (`terminal-output`, `terminal-output-source`) and agents (`terminal_sharing`, `terminal_sharing_source`) get the same. `gloamux agents manual-output [SESSION]` returns one session, or every terminal, to sharing by hand.

Going back to sharing by hand, or ending an agent's access, takes back earlier results as well. They stay taken back when you share results again later. Text you shared by hand is not affected.

Gloamux follows a command from the prompt it was typed at to the next one, and tells the agent how sure the end is:

| `completion` | `confidence` | Meaning |
|---|---|---|
| `shell_integration` | high | The shell reported the end and the exit status (OSC 133). |
| `prompt` | medium | The same prompt came back. Network devices report no exit status. |
| `changed_prompt`, `similar_prompt` | low | A related prompt, such as `sw1(config)#`, or another line that looks like a prompt. |

Following also ends when the command stops at a pager, a question, or a password (`awaiting_input`), at the time limit (`timed_out`: 30 seconds, or up to 600; the command is not stopped), when you type in the terminal (`interrupted`), when a full-screen program opens, or when the connection ends. What comes after is not sent, and an agent cannot type at a password prompt. Recognized secrets are replaced first, and at most 128 KiB is kept. A secret in an unusual form can be missed.

### MCP resources and prompts

Clients that support MCP resources can attach `gloamux://guide` for the tool guide and `gloamux://workspace` for the same live workspace overview as `get_workspace_status`.

With Plus, open **Terminal › Runbooks**, right-click a Runbook, and choose **Share runbook with AI agents**. The saved Markdown version appears in `gloamux://runbooks` and as a selectable prompt in clients that support MCP prompts. Runbooks start private. Sharing permits read access while agent access is on and the workspace is unlocked. Gloamux redacts recognized secrets. Review the Markdown before sharing. If you edit it, share the saved version again. To revoke access, choose **Stop sharing runbook** or run `gloamux runbooks unshare NAME`. Refresh the client's list to see sharing changes.

The prompts `diagnose-session`, `safe-edit-remote-file`, and `debug-browser-page` guide agents through common workflows. The browser prompt appears when agents have access to the Plus browser panel. Prompts and Runbooks provide context. Tools follow the workspace and session's current approval rules.

In an interactive Claude Code session, type `@` to find a resource or `/` to find a prompt. With the server registered as `gloamux`, use `@gloamux:gloamux://guide` or `/mcp__gloamux__diagnose-session`. [Claude Code MCP guide](https://code.claude.com/docs/en/mcp#use-mcp-resources)

**The browser panel for agents** (Plus):

- `browser_open` opens an address in a new private page, without your cookies or sign-ins, such as a development server on `localhost`. Its tab shows a sparkle, and the address field says which agent opened it. The agent can read the text of its own pages (`browser_read`), take a picture of what the panel shows or of the whole page (`browser_screenshot`), and read their console messages, errors, and rejected promises (`browser_console`) at once, without review.
- `browser_list` shows the agent only the host of your own pages, never their address or title. Reading one of them or taking a picture of it waits for your review.
- `browser_read` can also number the page's visible buttons, links, and fields; a password field's value is never listed. With `browser_act` the agent asks to click one, type text into it, press a key (Enter in a form sends it), or choose an option. A request that waits for you floats as a card over the bottom of the page with exactly what will happen, its risk and why, the address it goes to, the fields it fills, and the agent's reason, with **Allow** and **Decline**; the **!** button says what goes back to the agent. Other requests for the same page wait behind it. Element numbers belong to one page: an element that is no longer the one the agent read is not used, and the agent is told to read the page again. Agents act only on the private pages they opened; your own pages refuse with `not_your_page`, and reading them waits for your review.
- **Actions on their own pages** in **Settings › Agents** decides what goes ahead without you: **Review every action** (the default for new workspaces), **Allow routine actions**, or **Allow low-risk actions after a delay** with **Time to answer** of 5, 10 (the default), 15, or 30 seconds. A workspace that had **Act on their own pages without review** on starts with **Allow routine actions**; signing in, paying, deleting and the other high-risk actions now always wait.
  - Routine, without review: following a plain link, typing into a search or an ordinary field, choosing from a list, opening a section or a menu that only changes what the page shows, scrolling, going back or forward. While it runs, and for two seconds after, the page cannot send forms, `fetch`, XHR, beacons or WebSocket messages, nor open an address that acts; if it tries, the action ends as **Not done: the page tried to send data** and later requests on that site wait for you.
  - Low risk, after the delay: ticking a box, opening a menu with an unclear effect, sending a search form. The card counts down (**Goes ahead in N seconds without an answer**) only while the page is shown and selected, the Mac is awake and unlocked, and the workspace is unlocked; otherwise it waits. **Stop Countdown** keeps it waiting. Before it goes ahead Gloamux checks the page, the address and the element again; if anything changed it ends as **The page changed first**. Only one request per page counts down, and after you decline anything on a site in a conversation, nothing there goes ahead by itself again.
  - Actions on one page run one at a time. If you switch to **Review every action**, or decline something on that site, while an action that needed no review is still on its way, it is not done and ends as **Revoked**.
  - Always reviewed: signing in or out and registering, passwords and one-time codes, payment fields, buying and subscribing, deleting, sending or publishing, changing settings or accounts, forms sent with POST, links whose address signs out, deletes or authorizes, and anything Gloamux cannot classify. A typed password, code or card number is never kept in the request or its report.
  - Never from agent pages: choosing a file to upload, downloading, and opening another app.
  - Each request ends as finished, declined, cancelled, timed out, `element_changed` (the target is gone or different), or `outcome_unknown` when the answer was lost after something was sent; such a request is never sent again by itself, and the agent is told to read the page first.
- `browser_read` reads a page in parts to save tokens: `summary` or `outline` (headings and counts), `section`, `query` with `context_lines`, `tail_lines`, a `cursor` to continue, `since` with the page's `version` for only what changed, and `element_query` with `max_elements` for a few elements.
- What a page does in a web worker, or with a GET request that changes something, cannot be seen; frames and shadow DOM are not offered to agents; and the classification reads only what the page says, so the send block is the safeguard for routine actions.
- Page text and console messages have recognized secrets replaced with `[REDACTED]` and are checked for instruction-like text, as below. A picture goes to the agent as it is, with anything the page shows. Each address an agent opened and each request is in its report; page text is not kept.
- Turning **Browser panel** off, or `gloamux agents browser-off`, stops agents from using it and ends their requests waiting for review.

An agent can use `get_proposal` with `wait_seconds` (0–25) to wait for a change in a request's status. Cancelling that query ends its wait. Cancelling an in-progress MCP request can withdraw its pending review or request that active work stop. An operation already committed can still finish. The browser tool list updates when access to the panel changes.

At most 20 commands wait for review at once; an agent that asks for more is told to wait. A command not reviewed within 15 minutes expires and can no longer run.

**Per-session approval policy** next to each allowed session chooses how requests on that session are reviewed:

- **Review all** (default): every command, plan, file read, and file change waits for your manual review.
- **Restricted** (Plus) lets agents run only fixed SSH diagnostics on this session. Choose it in Settings › Agents or the Agent Control Center. It cancels pending requests and ends time-limited grants. Work already sent to a server may continue. Agents cannot submit commands, plans or file operations, start jobs or read terminal output. Change the mode in the app. Production still requires confirmation for automatic diagnostics.
  - `run_diagnostic` takes a session and a `diagnostic`. For Linux, `system` returns the OS, release and architecture. `memory` and `disk` (root filesystem) report total, used and available KiB. `service` takes a systemd unit in `service` and reports load, active state and substate. `failed_services`, `processes` and `ports` return up to 256 distinct unit names, program names without arguments or protocol/port pairs. Missing tools or unrecognized output can make a diagnostic unavailable. There is no fallback to raw output.
- **Read-only**: built-in read-only commands (`cat`, `date`, `df`, `du`, `free`, `grep`, `groups`, `head`, `hostname`, `id`, `ls`, `lsblk`, `lscpu`, `nproc`, `ps`, `pwd`, `stat`, `systemctl` reporting subcommands, `tail`, `uname`, `uptime`, `w`, `wc`, `which`, `who`, `whoami` with plain arguments, plus matching **Rules**) and `read_file` run at once without review; everything else and all file changes still wait for you.
- **Apple Intelligence risk notes** (Plus, `apple-ai`). Explicit permissions and eligible read-only rules still apply. Other requests need your approval, even when the model describes them as low risk. High-risk and sensitive requests go directly to you. For other pending requests the local model can explain likely effects. A timeout, unavailable model or missing explanation never grants permission. Turning off Apple Intelligence returns this policy to Review all.
- **Allow all** (Plus): lets commands, plans, file reads, and file edits run without review for **15 minutes**, **1 hour**, **4 hours**, **Until connection closes** (in memory only), or **Permanent** (asks for confirmation). Timed and connection-scoped permissions automatically return to **Review all** when they expire; file backups are still kept in **File Changes**, and the terminal and Control Center show a badge with a one-click **Review all** button.
- Sessions tagged **Production** default to **Review all** and require an explicit high-risk confirmation before switching to any automatic mode; re-tagging a session as Production reverts unconfirmed policies to **Review all**. `gloamux agents status` reports each session's policy, and `gloamux agents review SESSION` switches any session back to **Review all** (permissions can only be granted in Gloamux, never from the command line).

With Plus, the review also says **What it does**, as far as Gloamux can tell from common programs and shell syntax: runs as another user, deletes or overwrites data, writes files, connects to other machines, restarts services, changes software, or runs several commands. The notification for a waiting request has **Decline**, which declines it without opening Gloamux; letting it go ahead still happens in Gloamux, after you read it.

**Agent Control Center** (Plus; **Agents** in the switch at the top of the window, or **Window › Agent Control Center**, ⌥⌘A, which opens it in its own window in the Classic and Workbench layouts) is one review desk for every window. While it is shown, a new request waits in its list instead of switching to its terminal, and the connection tree steps aside, since the view lists the agents' sessions itself; it comes back in the other views. On the left, each agent with the sessions it used and what it is doing there: waiting, running, finished, failed, or idle; below them the allowed sessions (sorted and addable in place—click any session row to configure its approval policy, time-limited permissions, connection, or access right in a popover).

Choose **All agents** for the full queue or select an agent to see its sessions. Sessions waiting for review appear first under each agent, followed by running sessions. Select a session to see only that agent’s review queue and timeline for the session. To compare several hosts side by side, right-click each session and choose **Open in new window**. Each window has its own timeline search and filters.

The queue shows the oldest request first and includes browser requests. Move with the arrow keys, read the selected one, then press ⌘Return to let it go ahead or ⌘Delete to decline it. **Show Tab**, or **Show Page** for a browser request, goes to what it is about. **Window › Show Next Agent Review** (⌥⌘J) brings the oldest waiting request's tab forward.

**Rules** (Plus), in the **Allowed sessions** header, add read-only commands per environment tag (no tag, Development, Test, Staging): pipes of read-only commands into `grep`, `head`, `tail`, `wc`, `cut`, `tr`, `sort`, `uniq`, or `nl`; system logs (`journalctl`, `dmesg`, without options that rotate, clear, or write logs); containers (`docker` or `podman` reports, only from the server's own engine); Kubernetes (`kubectl get`, `describe`, `logs`, `top`, and other reports, only from the cluster the server's own settings name); and your own commands, given by their first words, such as `nginx -t`. Rules apply only where read-only commands already run on their own, and never in Production.

**Time-limited permissions** (Plus): the timer button next to a connected allowed session lets one agent, or any agent, run read-only commands and read files, or commands that start with words you give, such as `systemctl restart nginx`, without review for 15 minutes or an hour. The terminal shows the permission with its time left and an **End** button. It covers the connections open when it was given and ends when they end, when its time is up, when you end it, or when access to the session is removed; it is kept only while Gloamux runs, and Production sessions never get one. Agents name themselves, so a permission for one agent keeps agents apart but does not prove who is asking.

**Instruction-like output** (Plus): what goes back to an agent from a command, a plan step, a file read, or shared text is checked for text that reads like instructions to an AI agent, as a prompt injection planted in a log or a file would. The agent's answer then carries a warning that names the lines and says the text came from the server, not from you; invisible characters that can hide text are removed; and **Activity** notes it. This marks; it does not prove anything is harmless.

**Reports** (Plus), in the **Activity** header, show each agent connection, usually one conversation, as one run: what the agent asked for, on which session and host, who approved it or what let it run without review, what ran, its output and exit status, and how long it took. Search them by command, path, session, or output; copy a report, or export it as Markdown or JSON for a ticket or an audit. Gloamux keeps the latest 2,000 requests in the workspace folder, readable only by your account, with up to 8,000 characters of each output; file text an agent read is not kept. Reports are in English and name the macOS account that approved each request.

**File Changes & 3-Tier Rollback** (Plus), in **Settings › Agents › Activity**, **Reports**, and the **Agent Control Center** timeline, let you roll back past AI agent edits and commands even after many subsequent commands ran:

- **Tier 1 — Exact File Snapshots** keeps encrypted copies for `propose_file_edit` and supported shell operations (`>`, `>>`, `tee`, `sed -i`, `cp`, `mv`, `rm` on individual files, `touch`, `truncate`). Gloamux keeps up to 500 snapshots and prunes entries aged 90 days on load and append. Settings backups exclude snapshots. **Compare Now** and **Restore** mask recognized secrets in the preview. Restoration uses the original bytes and stops if authentication fails. **Rollback Run** restores each distinct file in reverse order.
- **Tier 2 — Pre-Captured Inverse Commands**: Before standard reversible commands run (`chmod` recording prior octal mode, `systemctl start/stop/enable/disable` checking prior state, `mkdir`, `mv`, `ln -s`, `docker`/`podman` start/stop/compose, `apt`/`pip`/`npm`/`brew` install), Gloamux saves the exact inverse command alongside the run entry and scans all later commands on the same session to highlight overlapping conflicts.
- **Tier 3 — Local Apple Intelligence Rollback Planner**: For arbitrary historical commands without an exact snapshot or inverse, **Draft with Apple Intelligence** inspects the command, its redacted output, and subsequent commands locally on this Mac to propose editable rollback steps—or honestly flags the action as **Irreversible** (such as unbacked-up recursive deletion, database drops, or external HTTP writes) instead of inventing unsafe commands. Rollback shell commands never run automatically; you always review and click **Run Rollback** (`gloamux agents rollback-list`, `rollback-plan ENTRY_ID [--ai]`, `rollback-run RUN_ID [--force]`).

When several MCP connections share an agent name and session, select the session and use **MCP run** to filter the review queue and timeline. A detached window keeps its selected run. Older events without a run ID appear only under **All runs**.

**Batch restore** stops at the first conflict or error. Review the results for each file and use **Retry remaining** to skip the files already restored. **Restore Anyway** overrides only the displayed conflict. In `gloamux agents rollback-run RUN_ID`, check `complete` and the per-file `results`. The `restored` array includes only successful operations. The CLI option `--force` applies to all remaining files.

**Unknown result** — the connection can end after a file change or a plan step was sent and before the server answered. The request then shows **Unknown result** instead of a failure, and the agent is told to check the server before trying again. Gloamux does not send it again. While the server can still be asked, Gloamux looks whether its own upload was moved into place and reports what it finds. A plan also keeps its progress: the steps before the unknown one are finished, and the ones after it did not run.

**Not confirmed** — the earlier version of a file stays in **File Changes** when nobody knows whether the agent's change was made, or what a command left, for example because the session reconnected or access was removed before the command ended. **Restore** then asks before it replaces anything, and never removes a file that may not be the agent's. `gloamux agents changes` lists such a change with `unconfirmed`.

**Report timing** — compare the same run and `version` when checking `gloamux agents runs` against `gloamux agents report RUN`. The count covers ended requests. `in_flight` counts waiting and running requests. The end time is empty until the first request ends.

If records cannot be saved, the warning names the file and the reason, such as a full disk or a missing permission. Fix the cause, then choose **Retry** before closing Gloamux. Until a save succeeds, the changes exist only in memory. The CLI equivalents are `gloamux agents storage` and `gloamux agents storage retry` for agent records, and `gloamux storage files` and `gloamux storage retry` for every saved list.

A file that cannot be read is never written over. Repair it and choose **Retry**, or open **Stored Data** and choose **Set Aside**: the damaged file stays in the same folder under another name and Gloamux starts a new one. Once it is repaired, **Bring Back** adds its entries to the current list and says how many came back, were already there, or did not fit. Running or unverified background jobs and unfinished transfers always come back. When something did not fit, the file stays. A file that cannot be deleted, made private, or checked is listed with the reason and **Retry**. One that was replaced or changed meanwhile is not deleted. The same steps on the command line are `gloamux storage set-aside FILE --yes` and `gloamux storage bring-back FILE PATH`.

**Background job output.** An agent gets the output of a job only while it may use that session and the job is its own or was handed to it. Gloamux checks this again after every wait, so locking the workspace, revoking access, choosing **Restricted** or withdrawing a handover also stops a reply that is already on its way. Output you let through is that exact output for that one agent conversation. Another conversation, or new output from the same job, is decided anew. Only the end of a long output is read. Its first lines are left out when they may belong to a secret that starts earlier. When the server cannot send the whole answer, the reason is shown with **Retry**, and an agent gets `output_error` with the last known state instead of an empty output.

**Activity** lists every request, including refused ones and those made while the workspace is locked, and every command an agent ran, with its exit status. The same request repeated with the same result, such as an agent checking for shared text, shows once with a count. When the list is full, such checks go first, so they cannot push out refused requests. **Revoke all access** turns agent access off, removes allowed sessions and Runbook shares, and stops commands waiting for review.

To permanently delete the activity history of all agents in this workspace, choose **Clear** in **Activity**, then **Clear history**. Choose **Cancel** to keep the records.

**MCP or the command line.** MCP gives an agent only the allowed sessions, your review, secret removal, and the activity list. `gloamux` on the command line acts with your full access instead: `gloamux tabs read` returns terminal text as it is, and `gloamux tabs run` types without review (risky-command confirmation in tagged environments still applies). An agent that can run shell commands on this Mac can use either. To hold an agent to the MCP rules, deny it `gloamux` commands in the agent's own permission settings.

## 16. Updates

Choose **Gloamux › About Gloamux** to see the running copy’s version, build, installation path and update status. If **Check for Updates** is dimmed, About explains why. The release lets you turn on **Check for updates automatically** in **Settings › General**.

Choose **Gloamux › Check for Updates** to go straight to the latest version supported by your Mac and license, even if you missed several releases. Choose it again while an offer is open to check for a newer release. Downloads and installations already in progress continue.

When automatic checks are on, Gloamux checks at launch and shows a window only if a newer compatible release is available.

- **Close** or the red window button dismisses this reminder until the next launch.
- **Don’t Show Again** turns off automatic checks for all versions. You can still check manually or turn checks back on in **Settings › General**.
- **Update** downloads and installs the release, then restarts Gloamux. Save your work before choosing it.

Starting with 2.1.23, the update window shows English and Traditional Chinese update notes. See the [release history](https://gloamux.gloamkit.net/releases/) for earlier versions.

[Download Gloamux for Mac](https://updates.gloamux.gloamkit.net/Gloamux.dmg). Automatic and manual updates use AWS CloudFront. If it is unavailable, try again later. FTPS file transfers remain available.

**Gloamux Dev** has no update feed. Install the release as `Gloamux.app` and the development build as `Gloamux Dev.app` to keep both. They use separate preferences and default workspaces. Each app includes its own `Contents/Resources/bin/gloamux`. Run `gloamux --version --json` to check which copy your shell uses.

## 17. Menu reference

| Menu | Item | Shortcut |
|---|---|---|
| **Gloamux** | **About Gloamux** | |
| | **Check for Updates** | |
| | **Settings** | ⌘, |
| **File** | **New Window** | ⌘N |
| | **New connection** | ⇧⌘N |
| | **New local terminal** | ⌘T |
| **Edit** | **Find** | ⌘F |
| | **Find next** | ⌘G |
| | **Find previous** | ⇧⌘G |
| **View** | **Bigger text** / **Smaller text** / **Actual size** | ⌘+ / ⌘− / ⌘0 |
| | **Bigger app text** / **Smaller app text** / **App text actual size** | ⌥⌘+ / ⌥⌘− / ⌥⌘0 |
| | **Split side by side** | ⌘D |
| | **Split top and bottom** | ⇧⌘D |
| | **Maximize pane** / **Restore pane** | ⇧⌘↩ |
| | **Type into all panes** | ⌥⌘I |
| | **Close split view** | |
| **Terminal** | **Command palette** | ⇧⌘P |
| | **Previous prompt** / **Next prompt** | ⌘↑ / ⌘↓ |
| | **Select output of last command** | ⇧⌘A |
| | **Share with Agents** | |
| | **Enable shell integration** | |
| | **Start text recording** / **Stop text recording** | ⌥⌘R |
| | **Record window video** / **Stop window video** | ⇧⌘R |
| | **Recordings** | |
| | **Start session log** / **Stop session log** | ⌥⌘L |
| | **Session Log** | |
| | **Show session logs** | |
| | **Save output** | ⇧⌘S |
| | **Open output in text editor** | |
| | **Read-only** | |
| | **Paste from history** | ⇧⌘H |
| | **Copy mode** | ⇧⌘C |
| | **Show timestamps** | ⇧⌘E |
| | **Import color scheme** / **Import highlight set** / **Use default colors** | |
| | **Reset terminal** / **Clear scrollback** / **Send signal** / **Restart session** | |
| | **Text encoding** | |
| | **Runbooks** | |
| **Window** | **Show next tab** / **Show previous tab** | ⇧⌘] / ⇧⌘[ |
| | **Move session left** / **Move session right** | |
| | **Rename session** / **Duplicate session** | |
| | **Move session to new window** / **Move window to tab bar** | |
| | **Tab 1** to **Tab 8** / **Last tab** | ⌘1 to ⌘8 / ⌘9 |
| | **Lock workspace** | ⌃⌘L |

## 18. Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘N | New window |
| ⇧⌘N | New connection |
| ⌘T | New local terminal |
| ⌃⌘S | Show or hide the connection tree |
| ⌘, | Settings |
| ⇧⌘P | Command palette |
| ⌘F, ⌘G, ⇧⌘G | Find, find next, find previous, in the terminal or the browser panel page that has the keyboard |
| ⌘D, ⇧⌘D | Split side by side, split top and bottom |
| ⇧⌘↩ | Maximize or restore the pane |
| ⌥⌘I | Type into all panes |
| ⌘1 to ⌘8, ⌘9 | Select a tab, the last tab |
| ⇧⌘], ⇧⌘[ | Next tab, previous tab |
| ⌘↑, ⌘↓ | Previous prompt, next prompt (shell integration); in the files sidebar, ⌘↑ goes up a folder |
| ⇧⌘A | Select the last command's output |
| ⌥⌘R | Start or stop a terminal text recording |
| ⇧⌘R | Start or stop the window video |
| ⌥⌘L | Start or stop the session log |
| ⇧⌘S | Save output |
| ⇧⌘H | Paste from history |
| ⇧⌘C | Copy mode |
| ⇧⌘E | Show timestamps |
| Chosen in Settings | Show or hide the dropdown window from any app |
| ⌘+, ⌘−, ⌘0 | Session text size, or the zoom of the browser panel page that has the keyboard |
| ⌥⌘+, ⌥⌘−, ⌥⌘0 | App text size |
| ⌃⌘L | Lock the workspace |
| ⌘-click | Open a link in the terminal |
| Option-drag | Select text while a program uses the mouse |
| Control-click | Show the terminal menu when right-click pastes |
| Space | Quick Look in File Transfer; play or pause in Recordings |

## 19. Settings reference

Open Settings with **Gloamux › Settings** (⌘,). It opens on the pane you used last, and the window keeps one size: longer panes scroll. Larger app text makes the window larger. Changes apply at once. Each setting has a **!** button with more detail. Most settings can also be read and changed with `gloamux settings`; the name is in parentheses.

### General

The settings are grouped under **Application**, **Workspace**, **Quick access**, **Browser**, **Window video**, and **Backup**.

| Setting | What it does |
|---|---|
| **Language** (`language`) | The interface language, or the Mac's. |
| **Reopen tabs at launch** (`workspace.reopen-tabs`) | Opens the sessions and local terminals that were open when Gloamux quit. Each connects on its own. |
| **Lock the workspace** (`workspace.lock-after-minutes`) | Locks the workspace after this long without use, or **Never**. |
| **Show in menu bar** (`menu-bar-extra`) | The menu bar icon with quick connect, recent sessions, and tunnels. |
| **Dropdown window** (`dropdown-hotkey`) | A key (⌃\`, ⌥\`, ⌥Space, or F12) that shows a Gloamux window across the top of the screen from any app, and hides it again. Its tabs stay open while it is hidden. A warning shows when another app already uses the key. `gloamux layout dropdown` does the same. |
| **Check for updates automatically** (`updates.check-automatically`) | Checks at launch. Download and installation require you to choose **Update**. |
| **All settings** · **Export** / **Import** | Saves or restores everything in one file. See [Backup](#all-settings-in-one-file). |

#### Browser settings

These apply to the [browser panel](#browser-panel). **Browser settings** in the panel's **More** menu opens them.

| Setting | What it does |
|---|---|
| **Search with** (`web.search-engine`) | What the address field searches with when the text is not an address: **Google** (`google`, the default), **DuckDuckGo** (`duckduckgo`), or **Bing** (`bing`). |
| **Save downloads in** (`web.download-folder`) | The folder for downloads. **Downloads** by default (an empty value). |
| **Keep history** (`web.history`) | Adds the pages you open to **Browsing history**. On by default. Turning it off keeps the pages already listed; delete them with **Clear browsing data**. |
| **Keep sign-ins after quitting** (`web.keep-sign-ins`) | Keeps the panel's cookies, sign-ins, and caches when Gloamux quits, in website data only Gloamux uses, apart from Safari. Off by default: they last until Gloamux quits. Turning it off deletes the kept data and opens the pages again. |
| **Web Inspector** (`web.inspector`) | Adds **Inspect Element** to a page's shortcut menu, to look at its HTML, network requests, and console. Off by default. |

#### Window video settings

These apply to the next [window video](#window-video). Videos never include sound.

| Setting | What it does |
|---|---|
| **Format** (`video.format`) | **MP4** (`mp4`, the default) or **MOV** (`mov`). Both hold H.264 video. |
| **Quality** (`video.quality`) | **Standard** (`standard`) records the window at its size in points, for small files. **High** (`high`, the default) records every pixel of a Retina display. **Best** (`best`) also doubles the bit rate, so text stays sharp while it scrolls. |
| **Frame rate** (`video.frame-rate`) | `30` (the default) or `60` frames per second. 60 makes files about twice as large. |
| **Show the pointer** (`video.show-pointer`) | Shows the mouse pointer when it is over the window. On by default. |
| **Save videos in** (`video.folder`) | The folder for new videos. **Downloads** by default (an empty value). |

### Terminal

The settings are grouped under **New tabs**, **Shell integration**, **SSH connections**, **Screen and input**, and **Logs and history**, and the pane scrolls.

| Setting | What it does |
|---|---|
| **New tabs open** (`terminal.new-tab`) | What the **+** buttons open: **Default (127.0.0.1)**, a terminal on this Mac (`local`); the **New connection form** (`form`); or a saved session, which connects at once. The CLI takes the session's ID or a name only one session has. |
| **Local shell integration** (`shell-integration.local`) | zsh reports prompts, commands, exit status, and folders. |
| **SSH shell integration** (`shell-integration.ssh`) | Types a one-line hook into bash or zsh after an SSH terminal opens. |
| **Notify after long commands** (`notify-after-seconds`) | Notifies when a command that ran this long finishes in a tab you are not looking at, or **Off**. |
| **Check idle SSH connections** (`ssh.keepalive-seconds`) | After this long without output, asks the server for a reply, so routers keep the connection open and a dead one is noticed. |
| **Terminal type** (`terminal.type`) | What SSH and Telnet servers are told this terminal is. Defaults to `xterm-256color`, which almost every server already has, so nothing needs installing. Also `xterm`, `screen-256color`, and `tmux-256color`. **Legacy Device Compatibility** contains Linux Console (`linux`), `vt220`, and `vt100`. |
| **Reconnect automatically** (`ssh.reconnect`) | Reconnects dropped connections, saved or not, after 1, 5, 10, 15, and 30 seconds. |
| **Scrollback** (`terminal.scrollback`) | Lines kept above the screen in each terminal. |
| **Bell** (`terminal.bell`) | **Flash**, **Sound**, or **Off**. |
| **Bounce the Dock icon on the bell** (`terminal.bell-bounces-dock`) | While Gloamux is in the background. On by default. |
| **Ambiguous-width characters are wide** (`terminal.ambiguous-wide`) | Greek, Cyrillic, box drawing, and symbols such as ① take two cells, as many Chinese, Japanese, and Korean servers expect. Applies to new terminals. |
| **Show inline images** (`terminal.inline-images`) | Sixel, iTerm2, and kitty inline images. When it is off, programs that ask whether kitty graphics work get no answer. On by default. Applies to new terminals. |
| **ZMODEM file transfer** (`terminal.zmodem`) | Detects `sz` and `rz` by default. Approve each incoming batch of up to 32 files, 256 MiB per file and 512 MiB total. |
| **Save received files in** (`terminal.zmodem-folder`) | Where files from `sz` go. Downloads unless set. |
| **Word characters** (`terminal.word-characters`) | Characters that double-click keeps inside a word, besides letters and digits. Default `/-+\~_.`. |
| **Copy on select** (`terminal.copy-on-select`) | Copies text as soon as you select it. |
| **Middle-click pastes** (`terminal.middle-click-paste`) | On by default. |
| **Click to move the cursor in a command** (`terminal.command-cursor`) | A click in the command at a shell prompt moves the cursor there, and ↑ and ↓ move between its lines. On by default. |
| **Trim spaces when pasting** (`terminal.paste-trims`) | Removes spaces and line breaks around pasted text. |
| **Paste as one line** (`terminal.paste-joins-lines`) | Joins pasted lines with spaces. |
| **Confirm multiline paste** (`terminal.confirm-multiline-paste`) | Shows pasted text with line breaks before sending it. |
| **Send mouse to programs** (`terminal.mouse-reporting`) | vim, tmux, and htop get clicks, drags, and the wheel. |
| **Confirm before closing** (`terminal.confirm-close`) | Asks before closing a connected tab, or a local terminal running a command. |
| **Right-click pastes** (`terminal.right-click-paste`) | As in PuTTY. Control-click still shows the menu. |
| **Use Option as Meta** (`terminal.option-as-meta`) | Option and a key send Escape and the key, for word movement in shells and Emacs. |
| **Let programs copy to the clipboard** (`terminal.allow-clipboard-writes`) | Allows OSC 52 clipboard writes. Programs can never read the clipboard. |
| **Log every session** (`terminal.log-every-session`) | Logs every terminal from when it opens until it closes. |
| **Log format** (`terminal.log-format`) | **Plain text**, or **With escape sequences** to keep colors. |
| **Session logs** · **Show in Finder** | Opens the log folder. |
| **Keep connection history** (`history.enabled`) | Saves one record for each connection. On by default. |
| **Record commands** (`history.commands`) | Adds commands and their captured output to the connection record. On by default. |

With the default terminal type, the basic ANSI hues use a muted palette. The selected theme still sets the workspace appearance, terminal background, and default text color. A session color scheme takes precedence over the muted palette.

### Text

| Setting | What it does |
|---|---|
| **Application font size** (`app.font-size`) | Lists, forms, toolbars, and Settings, from 8 to 28 pt. |
| **Font** (`terminal.font`) | The session font, or **System monospaced**. |
| **Session font size** (`terminal.font-size`) | The terminal text size. |
| **Cursor** (`terminal.cursor`) | **Block**, **Underline**, or **Bar**. |
| **Blinking cursor** (`terminal.cursor-blinks`) | Programs such as vim can still change it while they run. |
| **Background opacity** (`terminal.opacity`) | Below 100%, what is behind the window shows through, blurred. |
| **Font ligatures** (`terminal.ligatures`) | Joins character pairs such as `->` and `!=` in fonts that have ligatures. Off by default, so each character keeps its cell. |
| **Line spacing** (`terminal.line-spacing`) / **Character spacing** (`terminal.character-spacing`) | From 0.8 to 2.0 times the font's own spacing. |
| **Minimum contrast** (`terminal.minimum-contrast`) | From 1 (off) to 7. Text whose color is too close to its background is lightened or darkened until it reaches this WCAG contrast ratio. |

### Triggers

**Output triggers**: **Add trigger**, **Edit**, or **Remove trigger**. See [Output triggers](#output-triggers).

### Safety

| Setting | What it does |
|---|---|
| **Confirm risky commands in** (`safety.confirm-environments`) | The environments where risky commands wait for confirmation. |
| **Patterns** (`safety.risky-patterns`) | One regular expression per line, ignoring case. **Restore defaults** resets them. |
| **Show host reachability** (`reachability`) | The reachability dots in the session tree. |
| **Host key history** · **Show** | Every host key decision. |

### Agents

The pane has three parts:

- **Access**: **Allow AI agents**, **MCP command** with **Copy**, **Browser panel** (Plus; lets agents use the browser panel), **Actions on their own pages** (Plus), **Agent Control Center** with **Open** (Plus), **Terminal output**, and **Revoke all access**.
- **Allowed sessions**: the list with **Rules** (Plus), **Add**, **Read-only commands**, the timer button for a time-limited permission (Plus), and **Remove**.
- **Activity**: the list with **Rollback**, **Reports**, and **File Changes** (Plus), and **Clear**.

See [AI agents](#15-ai-agents-mcp).

### Only from the command line

| Name | What it does |
|---|---|
| `spotlight` | Lists saved sessions in Spotlight. |
| `desktop.share-clipboard` | The clipboard sharing default for remote desktops that do not set their own. |

## 20. Command-line reference

While the app is open, the Mac owner approves each CLI operation for five minutes, scoped to the workspace and the process that launched the CLI. For example, approving `tabs read` permits reading tabs in this workspace. Sending input requires separate approval. Choose **Window → Revoke CLI access** or lock the workspace to end access immediately. MCP uses the agent review rules. Check the connection ID beside the name when granting temporary access to one agent. Reconnecting requires a new grant.

`Gloamux.app` includes the `gloamux` command, and `gloam` as a short name for it. Add it to your path:

```sh
export PATH="/Applications/Gloamux.app/Contents/Resources/bin:$PATH"
```

Workspace commands take `--workspace PATH` to use a separate Gloamux workspace. Utility commands such as `--version` and `completion` do not use a workspace. Management commands print JSON. Exit codes are 0 for success, 1 for a failed operation, 2 for invalid usage, and 130 when Ctrl-C stops a command. Run `gloamux COMMAND --help` for details.

While Gloamux is open, workspace commands run in the app. A command that waits for Touch ID or a host search does not hold up other commands. If Gloamux does not pick a command up within 20 seconds, the command is withdrawn and did not run, so it is safe to retry. If Gloamux picked it up but has not answered after 5 minutes, or quits while running it, the command says so and is not retried; check whether it took effect first. A setting that waits for Touch ID is not saved if the session changed during the wait; run the command again.

Use `gloamux history status` to check whether the log is readable and whether Gloamux has reported a storage problem. To export matching sessions, use `gloamux history export results.json "deploy"`. CSV gives summaries. JSON includes all recorded events for each match, including saved responses. `gloamux history log ID PATH` saves one session as text with its captured responses. Keep exported files private.

If only part of a damaged log is readable, `history log` and `history export` can still save the recovered records. Only the CLI result includes `"partial": true` and `"storageWarning": true`. The file format stays the same. If no records can be recovered from the damaged log, neither command creates a file.

In Free or Plus, add `--search-output` to `history list` or `history export` to include command responses in a text search. For example, `gloamux history list 20 "permission denied" --search-output` returns summaries without printing the responses. With Plus, use `--semantic` for a search by meaning. Choose one search mode per command.

| Command | Operations |
|---|---|
| `gloamux feedback` | Submit general feedback or a problem report. `--rating 1..5`, `--message TEXT` or `--message-stdin`, `--category feedback\|bug\|feature\|other`, `--area AREA`, `--steps TEXT`, optional `--email ADDRESS`, `--dry-run`. |
| `gloamux ssh SESSION` | Opens a saved SSH session's shell in this terminal and exits with the remote shell's status. Options: `--password-stdin`, `--vault-password-stdin`, `--host-key FINGERPRINT`, `--interactive`. |
| `gloamux files OP --session S` | `ls`, `pwd`, `stat`, `get`, `put`, `mkdir`, `mv`, `rm`, `rmdir`, `chmod`. Options: `--protocol sftp\|scp\|ftp\|ftps`, `--recursive`, `--overwrite`, `--resume`, `--allow-plain-ftp`, `--json`, and the sign-in options of `ssh`. Ctrl-C removes the partial file. |
| `gloamux sftp SESSION` | Signs in once and reads `sftp` commands (`ls`, `cd`, `get`, `put`, `mkdir`, `rename`, `rm`, `chmod`, and more) from the terminal or standard input. Also takes `sftp` options with a host, or a whole pasted command with `--command FILE\|-`. Options: `--password-stdin` (the password or session key), `--vault-password-stdin`, `--host-key FINGERPRINT`, `--overwrite`. |
| `gloamux history` | `status`, `list [COUNT [SEARCH]] [--search-output]`, `show ID`, `log ID PATH`, `export PATH.csv\|PATH.json [SEARCH] [--search-output]`, `remove`, `clear`. |
| `gloamux sessions` | `list`, `show`, `mkdir`, `add`, `edit`, `options` (`confirm` defaults to on. For saved SSH, FTP and FTPS sessions, `verify-owner=on` requires macOS verification even with an unlocked vault. Changing either setting requires Touch ID or the Mac password in Gloamux. With `agent=on`, SSH tries both the key file and the SSH agent.), `add-other`, `edit-other`, `serial-ports`, `rename`, `move`, `remove`, `env`, `auth`, `cert` (an FTPS certificate fingerprint, or `-` to forget it), `from-sftp`, `import`, `export`. |
| `gloamux hosts` | `list`, `history`, `clear-history`, `trust`, `replace`, `remove`, `export` (as `known_hosts`), `discover bonjour\|tailscale\|aws`. |
| `gloamux web` | The [browser panel](#browser-panel): `show [URL]`, `hide`, `list`, `open URL` (a new page), `private [URL]` (a private page), `select PAGE`, `close PAGE`, `status PAGE`, `go PAGE URL`, `back PAGE`, `forward PAGE`, `reload PAGE`, `stop PAGE`, `zoom PAGE PERCENT` (50 to 300), `external PAGE`, `find PAGE [TEXT [next\|previous]]` (no TEXT closes the find bar), `print PAGE` (the print panel), `pdf PAGE PATH`, `screenshot PAGE PATH [visible\|whole]`, `device PAGE fit\|phone\|small-phone\|tablet\|laptop\|rotate\|WIDTHxHEIGHT`, `appearance PAGE auto\|light\|dark`, `trust PAGE SHA256`, `refuse PAGE`, `history [TEXT]`, `remove-history ID`, `clear-history [hour\|today\|all]`, `bookmarks [TEXT]`, `bookmark PAGE`, `unbookmark ID`, `downloads`, `cancel-download ID`, `clear-downloads [hour\|today\|all]`, and `clear-data [hour\|today\|all]`. PAGE is `current` or a page ID from `list`. Needs the running app. |
| `gloamux servers` | The browser panel's [servers](#servers): `list [FOLDER]` (those saved in Gloamux and the project's, from FOLDER or the folder of the app's selected local terminal), `add NAME FOLDER PORT COMMAND [--path PATH]`, `add-remote NAME SESSION PORT [--path PATH]`, `edit SERVER name\|port\|path\|folder\|command\|connection VALUE` (`path -` removes the path), and `remove SERVER`. With the running app: `start SERVER [FOLDER]` (waits up to a minute for the port, then opens the page), `stop SERVER`, `open SERVER`, and `output SERVER [LINES]` (the last lines of its terminal, 100 by default). A project's servers are changed in its `.claude/launch.json`. |
| `gloamux tabs` | `list`, `show`, `open`, `open-window`, `connect`, `local`, `select`, `rename`, `duplicate`, `close`, `disconnect`, `reconnect`, `restart`, `reset`, `clear-scrollback`, `signal` (`INT`, `TERM`, `HUP`, `QUIT`, `KILL`, `BREAK`), `split`, `unsplit`, `workspace` (`status`, `rename NAME`, `session-bar on\|off`, `readonly on\|off`, `ungroup`, `close`), `broadcast`, `multiexec`, `window`, `attach`, `read`, `send`, `run`, `paste-history`, `readonly`, `session-bar`, `timestamps`, `copy-mode`, `zmodem TAB_ID` (`status`, `receive` for a pending `sz` batch with owner approval each time, `send PATH...` to answer `rz`, `cancel`), `log`, `record`, `encoding`, `integration`, `view`, `colors`, `highlights` (`-` for either goes back to the default colors). `connect USER@HOST[:PORT]` also takes `key=PATH`, `agent=on` (either or both) and the settings of `sessions options` except `confirm` and `verify-owner`. `run TAB ''` presses Return alone. `show` includes what the Terminal menu shows checked: timestamps, copy mode, recording, session bar, colors, highlight set, and workspace name and broadcast for a split. Needs the running app. |
| `gloamux forwards` | `list`, `add`, `remove` (saved rules); `live-list`, `start`, `stop` (running forwards). Kinds: `local`, `remote`, `dynamic`. |
| `gloamux commands` | `list`, `add`, `edit`, `remove`, `send`, `run` (quick commands). |
| `gloamux triggers` | `list`, `add`, `edit`, `enable`, `disable`, `remove`. Actions: `notify`, `sound`, `mark`. |
| `gloamux runbooks` | `list`, `show`, `create`, `import`, `delete`, `run`. Plus adds `unshare`. |
| `gloamux recordings` | `list`, `export` (as `.cast`), `remove`. |
| `gloamux videos` | `start [--window N] [--yes]`, `stop [--window N]`, `status`, `list`, `export FILE PATH`, `remove FILE`, `forget FILE`, `clear`. Window numbers are those of `gloamux tabs list`. `start`, `stop`, and `status` need the running app and Screen Recording permission; the first `start` needs `--yes`. Videos are saved in Downloads or `video.folder`; `list` gives each one's path and `exists`, false for a file moved or deleted outside Gloamux. `remove` moves the file to the Trash; `forget` and `clear` only change the list. |
| `gloamux appearance` | `list`, `get`, `set THEME_ID`. |
| `gloamux settings` | `list`, `get`, `set`, `reset`. Names are in the [settings reference](#19-settings-reference). |
| `gloamux layout` | `get`, `set default\|classic\|workbench`, `dropdown` (shows or hides the dropdown window). |
| `gloamux config` | `export PATH`, `import PATH` (quit Gloamux first). With Plus open, `sync-status`, `sync-now`. |
| `gloamux mcp` | Serves allowed sessions to an AI agent over MCP. |
| `gloamux agents` | `status` (with each session's read-only and terminal output settings), `manual-output [SESSION]` (a session's terminal, or every one, is shared by hand only; more is allowed in Gloamux), `history`, `clear-history`, `review SESSION` (every command waits for review again; letting read-only commands run is set in Gloamux), `revoke`, `off`. With Plus: `changes` (files agents changed, newest first), `diff ID`, `restore ID` (puts the file back, or removes a file the agent created, over a connected tab; a file that changed again since needs `--force`), `clear-changes`, `runs [TEXT]` (each agent connection, newest first, or those that mention TEXT), `report RUN [PATH]` (as JSON, or written to PATH as Markdown, or JSON for a `.json` path), `clear-reports`, `grants` (time-limited permissions in force; they are given in Gloamux), `end-grant [ID]` (one, or all), `rules` (set in Gloamux), `browser-off` (agents can no longer use the browser panel; `status` shows whether they can, which is allowed in Gloamux), `browser-review` (actions on agents' own pages wait for review again). |
| `gloamux vault` | `status`, `lock`. |
| `gloamux signins` | `list`, `remove` (after Touch ID or the Mac password; passwords are never printed). |
| `gloamux workspace` | `lock`. |
| `gloamux xserver` | `status`, `start` (XQuartz). |
| `gloamux completion` | `zsh`, `bash`. |
| `gloamux benchmark` | Measures terminal throughput, redraw, and echo time. |
| `gloamux --version [--json]` | Prints the app version. Add `--json` for the build, installation path and update configuration. |
| `gloamux --self-test` | Checks the nine bundled feature contracts. |

Examples:

```sh
gloamux sessions add "Work server" ssh server.example.com deploy
gloamux sessions options "Work server" jump=Bastion x11=on
gloamux sessions options "Work server" jump=Bastion,Inner   # through Bastion, then Inner
gloamux sessions options "Old switch" algorithms=compatible
gloamux ssh "Work server"
gloamux files get --session "Work server" /var/log/app.log ./app.log
gloamux files put --session "Work server" ./build.tar.gz /srv/releases/ --overwrite
gloamux tabs list
gloamux tabs run TAB_ID "uptime"
gloamux tabs connect deploy@server.example.com key=~/.ssh/id_ed25519 jump=Bastion
gloamux forwards start TAB_ID local 8080 localhost 80
gloamux hosts discover bonjour
gloamux settings set terminal.font-size 14
```

For shell completion, run `source <(gloamux completion zsh)` in zsh (after `autoload -Uz compinit && compinit`), or save `gloamux completion bash` to a file and `source` it in bash.

### Feedback

`gloamux feedback` submits directly over HTTPS without opening a workspace or the App. General feedback accepts a rating from 1 to 5, text, or both. A bug report requires a problem description and `--area connection|terminal|file_transfer|remote_desktop|other`; `--steps` adds optional reproduction steps. The older `feature` and `other` categories require text. Results are JSON with the report ID. Notification failure does not invalidate an already saved report.

```sh
gloamux feedback --rating 5 --dry-run
gloamux feedback --message 'A useful feature' --dry-run
gloamux feedback --category bug --area terminal --message 'Describe the problem' --steps 'Describe how to reproduce it' --dry-run
```

`--dry-run` prints the exact payload and sends nothing. Remove it only when ready to submit. `--message-stdin` reads a bounded UTF-8 message instead of putting its text in shell arguments. Contact email is optional. The command sends supplied content, rating, problem area, source (`cli`), and the app version to the feedback service. It does not attach terminal output, hosts, credentials or logs. There is no automatic retry; an uncertain result might already have been saved.

## 21. Help, feedback, and troubleshooting

### Help and feedback

**Help › Gloamux Help** (⌘?) and the matching command palette item open the manual bundled with this app in your browser. It works offline. The manual follows the interface language and falls back to English if needed. Use the links at the top to switch languages or press ⌘F to search.

**Help › Send Feedback** opens a small window: choose one to five stars, add a comment if you like, and press **Send**. **Help › Report Problem** opens another: choose the problem type (connection, terminal, file transfer, remote desktop, or something else), describe what happened, and optionally add the steps to reproduce it and an email address for a reply. The command palette has both. After sending, the window thanks you for the feedback. If the service cannot be reached, nothing is lost: the window keeps what you wrote, says whether anything was sent, and offers **Email Instead**, which opens a prefilled message to support@gloamkit.net in your mail app.

Gloamux asks at most twice, 60 days apart, whether you would like to send feedback: only after 14 days and seven days of use, at launch, while Gloamux is in front and nothing is connected. **Don't ask again** or sending a report stops it. The reminder is kept on this Mac and sends nothing by itself.

Neither the windows nor `gloamux feedback` (see [Feedback](#feedback)) attach terminal output, hosts, files, or logs. Useful reports include your macOS version, Mac model, the kind of connection, the server software if you know it, and a screenshot or short recording for interface problems. Leave out host names, user names, and keys you do not want to share.

### Troubleshooting

- **macOS says “Gloamux” Not Opened.** Approve it once in **System Settings › Privacy & Security**, as in [Install and first launch](#install-and-first-launch).
- **A server's key changed.** Gloamux blocks the connection. Check with the server's administrator before accepting the new key; see [Host keys](#host-keys).
- **An older server or network device refuses to connect.** Set **SSH algorithms** to **Compatible** in **Session properties**.
- **A command says “Open Gloamux first”, or an agent says Gloamux is not open.** `gloamux tabs`, `gloamux web`, and AI agents act on the running app: open Gloamux, and unlock the workspace if it is locked.
- **An AI agent cannot see a session.** Turn on **Settings › Agents › Allow AI agents** and add the session under **Settings › Agents › Allowed sessions**. A command that waited more than 15 minutes for review has expired; ask the agent to send it again.
- **Something else.** Choose **Help › Report Problem**.

## Development build quick reference

- Compare the same command across hosts with `gloamux agents compare --differences`. Check potential overlapping writes with `gloamux agents conflicts`.
- Find a job with `gloamux jobs list` and query the server with `gloamux jobs check JOB`. Jobs may continue after disconnect. Verify effects before retrying an `unverified` job.
- After restarting, use `gloamux transfers unfinished`, then `gloamux transfers check ID`. Verify the source, destination and temporary copy before running `gloamux transfers resume ID`. In the running app, `gloamux transfers list` shows each row's `recovery` and `final-name`, `retry ID [--start-over]` tries one again, and `remove ID` takes an ended one off and deletes its copy.
- List saved layouts with `gloamux arrangements list`. Generate a masked report with `gloamux hosts diagnose SESSION --report` and review it before sharing. With a proxy or a jump host, the diagnosis names it and says whether the problem is there or at the server behind it.
- Preview cleanup with `gloamux storage preview all`. Clearing local job records leaves remote job files in place.
- `gloamux storage clean KIND --yes` lists what was removed, what stayed because it was in use or had changed, and what could not be removed with the reason. `gloamux storage list` shows the last automatic cleanup. Gloamux retries a failed automatic cleanup after 10 minutes and once more an hour later, then waits for the next round, six hours on, or your **Retry**.

### Check your plan and launch pricing

Free works offline without signing in. In Settings → Account, start a 30-day Plus trial without an account or card. You can request a full refund within 14 calendar days of your first Plus purchase. The refund window starts on the purchase date, independently of the trial. When the trial ends, you can still export your data. Plus is US$49 once for up to 2 Macs, including one year of updates. Your installed version keeps working after that year. Team requires an account and includes Plus at US$5 per seat per month. The annual option at US$49 per seat is planned. Checkout is disabled during preview.

When checkout opens, you’ll be able to buy Plus without signing in. Check your email address before paying. Keep the serial we send you and enter it to activate Plus. You can link it to an account or verify your purchase email to replace a lost serial. If you buy while signed in to the app, Plus is linked automatically and a backup serial goes to your account email. Deactivate your old Mac before switching. A signed license allows offline use for up to 90 days for personal purchases or 7 days for Team, subject to seat expiration. Reconnect to refresh.

Starting with 2.1.18, Gloamux checks for revoked serials when it starts and about every five minutes while running online. Once confirmed, all windows lose the rights supplied by that serial. Team membership, independent paid seats and any remaining trial stay intact.

Enter your email, choose Send code, then enter the six-digit code. If your account fails to load after verification, choose Retry. The three plan prices appear side by side, or one per row in a narrow window.

If you close the account panel after requesting a code, reopen it in the same app session to finish signing in. Use **Change email** to correct the address. The countdown only limits sending another email.

Choose **Manage license → Unlink license** and confirm. The original serial goes to the purchase email, or the signed-in account for a manually issued serial. Enter the original serial if prompted. If sending fails, the link stays in place. Activated Macs keep Plus. You lose any Team seat provided by that serial. Unlinking does not request a refund.

In **Account & Subscription**, enter your serial, license key or promo code in the same field under **Gloamux Plus**. Press Return or choose **Redeem**. You can activate a web purchase without signing in. Sign in before redeeming a promo code so it applies to the right account. If the result is uncertain, choose **Refresh** before trying again.

When you reopen Gloamux, the sidebar keeps your last sign-in name while the app checks your account in the background. If you see **Offline**, Gloamux retries when the network returns. You can also choose **Retry** in Account. Sign in again if your session has expired.

If you had an active seat, Team keeps its place in the top switcher and becomes available once your seat is verified. If you have only a personal purchase, a trial or a pending invitation, sign in and use Settings → Account → Create or join a team. Losing the last seat while viewing Team returns that window to Terminal.

On versions with individual Team seats, sign in after activating a Plus + Team serial and choose **Activate Team**. Confirm the email address before linking. This assigns the Team qualification to one account. An older activation may show **Link license for Team**. A linked license does not add other people to a team.

The Team header separates the member count from team-paid seats. An invited member who already has an eligible individual Team plan or a linked Plus + Team license joins without using a team-paid seat. For example, a team with five sponsored members including the owner and two members with their own plans shows seven members and **5 / 5** team-paid seats. A seat paid for by another team does not transfer. If an individual plan expires, the team is not billed automatically.

Use **+** to create or join another team. Choose the team name to switch teams. After an invitation is sent, **Invitations** shows its status and offers resend and revoke actions. Larger teams can search the member list by email.

When a seat expires, you lose access to that team's assets. A personal purchase or another valid seat keeps Plus available. Choose Reload after reconnecting to refresh your access.

### Use Team Sessions (2.1.17)

1. In **Team**, choose **Team Sessions** to use the full Terminal sidebar. Click the inward diagonal arrows to restore the combined sidebar. The team list stays open. Click the left chevron or title to collapse the list, or click the outward diagonal arrows in the same spot on the right to use the full sidebar again. If you have multiple teams, click the team name or **Switch** to choose another team.
2. Search or expand folders. Double-click an SSH or SFTP session or press Return. Check the host and port, then connect with your own username and local authentication method.
3. Choose **+ → New personal folder** or right-click a folder to nest another one. Drag sessions or choose **Move to folder**. Your folders, sort order and expansion state are private to this workspace, account and team on this Mac. Deleting a folder moves its contents up one level. Owners and admins can remove a shared session for everyone in Team Workspace.
4. Owners and admins can choose **+ → Add shared session**. To share saved SSH or SFTP sessions, Command-click individual entries or Shift-click a range in Session Manager. Right-click and choose **Share with team**. If you belong to multiple teams, the submenu lists the teams you can share with. Your active team stays selected.
5. Review the destination and entries before sharing. Members receive only the name, protocol, host and port. Identical entries are skipped. If a batch stops, refresh the destination and check which items remain before retrying. Moving or deleting personal sessions leaves shared copies intact.

### Rename, transfer or delete a team

Owners can use **…** in Team or right-click the team in the sidebar to rename or delete it. Renaming keeps existing members and connections. Deleting revokes access for everyone and permanently removes shared assets and invitations. Personal sessions stay on each Mac. With other members present, type the complete team name to confirm. Active subscriptions and pending checkouts block deletion.

To keep the team, choose **Transfer ownership** from an active member’s menu. If you are alone, invite a successor and wait for them to join. You become an admin. Personal purchases stay with their account and legacy seats backed only by that account expire on transfer. Resolve ownership of all teams before deleting your cloud account.
