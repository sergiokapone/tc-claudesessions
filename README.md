## ClaudeSessions 1.12 — Total Commander plugins for Claude Code sessions

### What's new in 1.12
- **External localizations (`lang\*.lng`).** All UI strings (file system, Lister, content columns, settings window, message boxes) now live in UTF-8 `lang\*.lng` files (`en.lng` template, `uk.lng`, `ru.lng`) with built-in English fallback and format-specifier validation. The Settings window discovers new `lang\*.lng` files automatically — copy `lang\en.lng` to `lang\<code>.lng` to add a language.
- **GDI+ smooth dialogs and icons.** Message boxes now draw anti-aliased round icon badges (`?`, `!`, `i`, `×`), DPI-scaled rounded buttons, scrollable text for long messages, `Ctrl+C` copy, and monitor work-area clamping. The Settings window DPI-scales checkboxes, tabs and buttons cleanly (`Ctrl+Tab` switches tabs) with localized Theme and Language drop-downs.
- **Crisp icons:** added a dedicated magnifying-glass icon for **Search** (`cs_search.ico`) and rebuilt `cs_plugcfg.ico` with 4× supersampling (16–256 px).

### What's new in 1.11.2
- Buttons, tabs and check boxes of the settings window and of the dialogs are drawn smooth (anti-aliased, rounded) in the dark and the light theme.

### What's new in 1.11.1
- **Fixed the Markdown export** (F5 with ExportMd=1, and *Save as Markdown* in the viewer): messages longer than about 1 KB were cut, often in the middle of a character, so editors refused to open the file as UTF-8. Long messages are now exported whole.
- The all-in-one zip now contains the three installers (WFX, WLX, WDX); open it and press Enter on each one.

### What's new in 1.11
- **Settings window**: the row **Plugin settings** in the root (or Properties / Alt+Enter on the plugin folder in Network Neighborhood) opens a window with all the keys of `ClaudeSessions.ini` on three tabs (start, panel, export and viewer): check boxes, fields with the default shown in grey, lists. Only changed keys are written; the viewer keys, theme and language go into the Lister's ini too. `SettingsEntry=0` hides the row.

### What's new in 1.10
- File system: **Sessions trash** is a folder inside the plugin now: the sessions you removed with F8 are listed like any others (title, date, size, the plugin's columns); F3 views them, F5 copies them. **F6** (or Alt+Enter › *Restore the session into its project*) puts a session back into its project; nothing is overwritten. The line **→ Go to the trash folder** shows the real folder; F3 on it gives the totals. **F8** in the trash deletes a session for good (Total Commander asks first).

### What's new in 1.9
- **A moved or renamed project folder** no longer leaves its sessions stranded. Resuming such a session offers to move its sessions to the new folder (a folder with the same name nearby is suggested, or you choose one) and then resumes it. The project folder has a **The project has moved…** entry, and the Alt+Enter menu has the same command. The sessions data folder is renamed (memory goes with it) and only the `cwd` field in the session files is replaced: the conversations do not change and nothing is overwritten. Close running Claude sessions of that project first; Claude Code may ask again whether you trust the folder.
- Messages and the folder picker follow Total Commander's dark / light theme.
- The **Overview** entry has no ⓘ in its name any more (it has its icon) and comes first among the files when sorted by name.

### What's new in 1.8
- File system: **⌕ Search…** in the root: going into the folder asks for a text and lists the sessions that contain it (any case, Latin and Cyrillic; nothing is indexed, about a second for 1 GB of sessions). The first line shows the text; Enter on it asks for another. A session opened from there (F3) is shown with the text highlighted, the first hit selected, and a line "⌕ «text» 3 / 17" above it; `]` / `[` jump to the next / previous hit. `Search=0` removes the folder.
- Properties of a session show the model it ended with (not the first one it started with).

### What's new in 1.7
- Titles given with `/rename` in Claude Code are shown (they win over the automatic title).
- File system: **▶ New session** in every project folder: Enter starts `claude` in the project folder (`NewSession=0` removes it). Alt+Enter on a session has **Resume as a copy** (`--fork-session`: the original stays as it is).
- File system: **→ Working folder** opens the project folder in the other panel, and is dated so that it comes last when sorted by date.

### What's new in 1.6
- File system: every project folder has a **→ Working folder** entry; Enter shows the project folder in the other panel (`WorkDir=0` in `[fs]` removes it).
- File system: Enter on a session of a project in a drive root (`C:\`) resumes it again (Windows Terminal got a broken start folder).

### What's new in 1.5
- Version information in the DLLs (Properties › Details: version, author, copyright, description), for plugin managers.

### What's new in 1.4
- File system: every folder has an **ⓘ Overview** entry (Total Commander cannot show a folder of a file system plugin with F3): All sessions, Projects, a project, Settings, Skills, Agents, Memory. F3 or Enter opens it in Lister.
- File system: F3 on **Sessions trash** lists the sessions in it per project.
- Lister: the texts of the file system (overviews, version, trash, limits) open in ClaudeSessions too, so Quick View moving on to a session no longer ends up in another text viewer. New Lister detect string: `EXT="JSONL" | ([0]=239 & [1]=187 & [2]=191)` (an entry from an earlier version keeps the old one: change it under Configuration › Options › Plugins › Lister, or remove the plugin there and install the zip again).
- File system: a path opened with a trailing `\` (`\\\Claude sessions\...\`) works again for skills and settings files.
- `Log=1` in the `[fs]` section writes what Total Commander asks the plugin for into `ClaudeSessions.log` (for bug reports).

### What's new in 1.3
- File system: the root shows the installed **Claude Code version** (`Claude Code 2.1.330 → 2.1.332` when a newer one exists). **Enter on it updates Claude Code** in a console window.
- File system: a **Settings** folder: environment variables that matter to Claude Code (secrets masked), **skills** and **agents** named after their description, **MCP servers**, `CLAUDE.md`, `settings.json`, `keybindings.json`. F3/F4 work on the real files.
- File system: every project has a **Memory** folder (the auto-memory files of that project).
- File system: **Sessions trash — N** in the root (Enter goes to the real folder); weekly Opus/Sonnet limits and the plan in the limit details, when the subscription has them.
- New icons for all of them.

### What's new in 1.2
- File system: the root shows the **5-hour and weekly limits** of the Claude subscription under the two folders (`5-hour limit — 26%`, `Weekly limit — 32%`), with the reset time in the date column and own icons (a clock and a calendar). The same data as `/usage` in Claude Code; nothing to set up.

### What's new in 1.1
- File system: the root has two folders, **All sessions** (every session of every project in one list) and **Projects**; own icons for them, for the project folders and for the sessions.
- File system: content plugin columns (any WDX, including ClaudeSessions' own fields) now work inside the virtual folder too.
- File system: **Alt+Enter** opens a small menu: go to the real project folder, resume, properties.
- File system: **F8** moves a session to `sessions-trash` next to `projects` (restorable) instead of being refused.
- Resume: finds `claude` also when Claude Code was installed after Total Commander started (PATH, `%USERPROFILE%\.local\bin`, `%APPDATA%\npm`), and says so clearly when it is missing; the Claude Code session markers of a parent process are removed from the environment, so the resumed session keeps saving its transcript.
- Content: new fields **Tokens**, **OutputTokens**, **CacheReadTokens**; field names follow the language of Total Commander (English, Russian, Ukrainian).

Claude Code (Anthropic's CLI) saves every conversation as a `*.jsonl` file in its `projects` folder. Those files are large, unreadable by eye and have no names. **ClaudeSessions** makes them usable inside Total Commander. It is **one DLL that works as three plugins**: copy it as `.wlx64` (Lister), `.wfx64` (file system) or `.wdx64` (content). Total Commander loads only the functions it needs from each copy. 32-bit (`.wlx/.wfx/.wdx`) and 64-bit builds are included. Only system DLLs are used, no other software is required. Freeware (closed source).

### File system plugin "Claude sessions" (WFX)
A virtual folder in *Network Neighborhood* (the "Network" button of the drive bar, or `\\\Claude sessions` in the command line). It **finds the Claude Code data by itself**: `CLAUDE_CONFIG_DIR`, a `Programs\Claude\data` layout, `%USERPROFILE%\.claude`, or `Path=` in the ini.

**The root** has two folders with their own icons: **All sessions** and **Projects**. Inside **Projects** there is one folder per project, named after the real project path (`W › Work › weather-app` for `W:\Work\weather-app`); inside it the sessions of that project. Every session is shown as `Session title [first 8 characters of the id].jsonl`, so you see what a conversation was about instead of a bare id.

![Root of the file system and the sessions of one project](https://raw.githubusercontent.com/sergiokapone/tc-claudesessions/main/screenshots/screenshot-fs-root-en.png)

**All sessions** lists every session of every project in one place: sort by date (or by *Last active*) to find the latest conversation wherever it was started. The fields of the content plugin work as columns here (and so do other content plugins): below a column set with *Model*, *Tokens*, *Prompts* and *Last active*; the right panel shows the project folders.

![All sessions with a custom column set; the Projects folder](https://raw.githubusercontent.com/sergiokapone/tc-claudesessions/main/screenshots/screenshot-fs-dark-en.png)

Available fields: Title, Started, LastActive, Messages (prompts), Project, Model, Id, Tokens, OutputTokens, CacheReadTokens. Info is read quickly (head and tail of the file) and cached; the prompt and token counts need the whole file and are calculated in the background. To make a column set: *Configuration › Options › Custom columns › New*, then add fields from the `claudesessions` plugin. (Tip: with the *Ext* column hidden, Total Commander may show `..` in the first custom column; put a text column such as Model first.)

**Limits.** Under the two folders the root shows how much of the Claude subscription's **5-hour** and **weekly** limit is used, for example `5-hour limit — 26%` and `Weekly limit — 32%`; the date column shows when the limit resets. Enter, Alt+Enter or F3 shows the details (percent, reset time, when the data was read). The names follow the language of Total Commander.
- The numbers are the same as `/usage` in Claude Code and come from the same place: the plugin reads the Claude Code login token from `.credentials.json` in the Claude data folder and asks `api.anthropic.com` (the address Claude Code itself uses for `/usage`). The token is only read: it is never refreshed, stored or sent anywhere else.
- At most one request a minute, in the background; Ctrl+R in the root shows the newest numbers.
- No login with a subscription (an API key has no such limits), an expired token (Claude Code not started for some hours) or no network: the entries keep the last values or are not shown. `Limits=0` in the `[fs]` section of the ini switches them off.

**Claude Code version.** The root shows the installed version (read from `claude.exe` or the npm package, without starting it). Every 6 hours the plugin asks the npm registry for the newest version of your update channel (`latest` or `stable` from `settings.json`; no login, nothing about you is sent) and shows `Claude Code 2.1.330 → 2.1.332` when there is one. Enter shows the details and offers to update: a console window runs `update.cmd` next to a portable `claude.cmd` launcher if there is one, otherwise the official `claude update`. Installed with winget or another package manager, or a portable `claude.exe` with its own updater: set `UpdateCommand=` in the ini (`{claude}`, `{version}`, `{channel}`). Ctrl+R afterwards shows the new version.

**Settings** (a folder in the root):
- **Environment**: the variables that matter to Claude Code as `NAME = value`, from `settings.json` (`env`), the Windows variables of the user and the system, and the environment of Total Commander. API keys, tokens and passwords are masked (`sk-a…1234`). F3 shows a short description, every source and which one applies. Read-only.
- **Skills** and **Agents**: `name — description.md`; F3 views, F4 edits the real `SKILL.md` / agent file, Enter opens it with its program, Alt+Enter goes to the real folder. The *Title* column shows the full description.
- **MCP servers** (when there are any): user, local and project (`.mcp.json`) servers with type and command or URL; names of variables and headers only, never their values. Read-only.
- `CLAUDE.md`, `settings.json`, `keybindings.json`: the real files (F3, F4).

An edited file is written back only over an existing skill, agent, memory or settings file; nothing new is created there and sessions are never written.

**Memory.** Every project folder has a **Memory** folder with the auto-memory files of that project (F3, F4 on the real files).

**Sessions trash** appears in the root when F8 has moved sessions there: a folder with the removed sessions (F3 views, F5 copies, F6 restores, F8 deletes for good) and the line *→ Go to the trash folder*. Characters Windows does not allow in names (and dots, which Total Commander would take for an extension) are shown as look-alikes (`D∶∖Programs`, `2․1․330`).

**Overview.** Total Commander does not ask a file system plugin to show a folder with F3, so every folder has an **Overview** entry: F3 or Enter sums the folder up in Lister.
- **All sessions**: number and size of the sessions, the first and the last one, active ones in the last 7 and 30 days, activity of the last 14 days as a bar chart, models, tokens (of the sessions already counted by the token columns), the biggest sessions.
- **Projects**: every project with its sessions, size, last activity, memory and `CLAUDE.md`; projects whose folder no longer exists (resume will not work there).
- **A project**: its folder, the same statistics, the newest sessions, its memory files, Claude files in the project folder (`CLAUDE.md`, `.mcp.json`, `.claude\settings.json`, ...).
- **Settings**: what `settings.json` and `settings.local.json` set (model, update channel, permission rules, hooks, plugins, status line, env), numbers of skills, agents, MCP servers and variables.
- **Skills**, **Agents**: every one with its full description. **Memory**: the memory files with their descriptions and `MEMORY.md`.

`Version=0`, `UpdateCheck=0`, `Settings=0`, `Overview=0` in the `[fs]` section of the ini switch these parts off.

**Keys inside the file system**
- **Enter** resumes the session: opens a terminal in the project folder and runs `claude --resume <session id>` (Windows Terminal if present, otherwise cmd). Configurable: terminal, launcher, or your own command line with `{cwd} {id} {claude}`; Enter can also be set to copy instead.
- **Alt+Enter** opens a small menu: **Go to the project folder** (the active panel jumps to the real folder the session was started in), **Resume the session**, **Properties** (title, project, model, dates, prompts, file).

![Alt+Enter menu on a session](https://raw.githubusercontent.com/sergiokapone/tc-claudesessions/main/screenshots/screenshot-fs-menu-en.png)

- **F3** shows the conversation in the Lister plugin (below).
- **F5** copies the `.jsonl` (or a Markdown version with `ExportMd=1`).
- **F8** moves a session to `sessions-trash` next to `projects`, in a subfolder per project (restorable; Total Commander asks first). Nothing is deleted for good, renamed or moved otherwise.

### Lister plugin (WLX)
F3 on any `*.jsonl` shows the conversation in its own terminal-style window:
- colours per role (you / Claude / tools / errors), box-drawing headers with the session title, project, model and dates;
- tool calls (`>`) with their results, light Markdown (headings, lists, code blocks, **bold**, `code`), long lines wrap;
- **R** cycles tool results (hide / short / full), **T** shows or hides the model's thinking, Ctrl+F / F7 search, N / P next and previous file;
- right click: the same options, Copy, Select all and **Save as Markdown…**;
- light/dark theme and language (English, Russian, Ukrainian) follow Total Commander. Big sessions (800 KB+) open in well under a second.

![Lister plugin, dark theme](https://raw.githubusercontent.com/sergiokapone/tc-claudesessions/main/screenshots/screenshot-viewer-dark-en.png)

### Content plugin (WDX)
Title, Started, LastActive, Messages (prompts), Project, Model, Id, Tokens, OutputTokens, CacheReadTokens for `*.jsonl` files in ordinary folders too (search, sort, columns, tooltips). The field names follow the language of Total Commander (English, Russian, Ukrainian).

### Install
Download one of the installers (`ClaudeSessions-WFX/WLX/WDX-1.8.zip`), open it in Total Commander (Enter) and confirm, or take `ClaudeSessions-1.8.zip` with everything and register the files by hand. Lister detect string: `EXT="JSONL" | ([0]=239 & [1]=187 & [2]=191)` (the UTF-8 BOM part is for the texts of the file system: overviews, version, trash, limits; the plugin takes only its own, so Quick View moving on to a session stays in this plugin). Settings: `ClaudeSessions.ini` next to the DLL (see `ClaudeSessions.ini.example`).

### Notes
- Sessions can contain private data (paths, command output, file contents); a Markdown export contains it too. Share exports with care.
- Resuming finds `claude` by itself: a portable `claude.cmd` next to the data folder, PATH, `%USERPROFILE%\.local\bin` or `%APPDATA%\npm` (or `Claude=` in the ini).
- Resuming needs the original project folder to exist (Claude Code finds a session by the folder it was started in).
- Tested with 64-bit Total Commander; the 32-bit build comes from the same source and has had less testing.
- Bug reports and ideas: GitHub Issues.
- If it is useful to you, you can support the work: https://send.monobank.ua/jar/7EiyaxfeWZ
