# How graphify-review works

graphify-review opens a plan or an explanation as a canvas of diagrams in a browser tab,
where you comment on it and every name it shows links to its code. The agent runs one
program, the broker (`skill/graphify-review/review.cpp`), which serves the page
(`skill/graphify-review/page.html`) that draws the canvas, finds its names in your code,
and hands your verdict back as one block of text. This keeps a review to one small program
and one tab, without the language servers the VS Code viewer it replaced needed.

**Review:** "graphify this plan" → Agent → frames 1–5 → your verdict → Agent

**Names:** hover or click a name → page → broker (frame 6) → definition, or your editor

Core: **1** which skill, **2** one round, **3** broker, **4** browser, **5** page, **6**
names. Reference: **7** failures, **8** why, **9** before, **A** VS Code names, **B** VS
Code windows.

Legend: orange name = found in the code.

## 1. plan-review runs by default; graphify-review only when named

```mermaid
flowchart LR
  ASK["you ask for a review<br/>or the agent is about to leave plan mode"]
  PRS["plan-review<br/>its own repository"]
  GRS["skill/graphify-review/SKILL.md"]
  FMT["skill/graphify-review/FORMAT.md"]
  GB["the broker<br/>frames 2 to 4"]
  ASK -->|"by default"| PRS
  ASK -->|"asked for by name"| GRS
  PRS -.->|"hands plan mode over<br/>when graphify was asked for"| GRS
  GRS -->|"has the agent write the plan as"| FMT
  FMT -->|"then runs review"| GB
```

- **`skill/graphify-review/SKILL.md`**: the steps the agent follows, so every review runs
  the same way.
  - Section 0: takes plan-review's checkpoint in front of the plan-approval gate.
  - Names the file for the session: 2–5 kebab-case words, never `plan.md`.
  - Runs `review` in the background and acts on the block of text that comes back.
- **`skill/graphify-review/FORMAT.md`**: the rules the agent writes the canvas by, so the
  page can draw it and link its names. This file follows them.
  - Code-flow flowcharts whose boxes are real places in the code.
  - A card per box: a list item starting with the box's name, moved into the box.
  - Names written in forms the page can find in the code.

- **Skill:** an Agent Skill, a folder the agent reads plus a small C++ program it runs.
  The agent's skills folder links to `skill/graphify-review/`.
- **Default:** the classic review, where the plan opens as a document and you comment on
  its text.
  - It runs on `/plan-review`, and on its own before the host's plan-approval gate
    (`exit_plan_mode` in Claude Code): a checkpoint in front of the gate, not a
    replacement.
- **Handover:** plan-review steps aside so the plan isn't reviewed twice.
- **Origin:** graphify-review's broker began as plan-review's, before sessions, viewers
  and names.
- **Upkeep:** open this file as a canvas with `skill/graphify-review/review ARCHITECTURE.md`
  from the repository root. When the architecture changes, change this file.

## 2. The agent runs one command and reads one block of text back

The example: you review `migrate-auth.md`, request 2 changes in round 1, and approve
round 2.

```mermaid
sequenceDiagram
  participant A as Agent
  participant L as review launcher
  participant B as Broker, bin/review
  participant S as sessions folder
  participant V as Browser tab
  participant U as You
  A->>L: review migrate-auth.md, in the background
  L->>L: cksum of review.cpp against bin/review.stamp, compile if they differ
  L->>B: exec bin/review
  B->>B: listen on 127.0.0.1, a free port, under a random path
  B->>S: migrate-auth.json with the url, root, round 1 and pid
  B->>V: open the tab
  V->>B: GET the page, then GET session
  B-->>V: plan text, title, round 1
  alt you send a verdict
    U->>V: 2 comments, then Request changes
    V->>B: POST feedback, each comment with its anchor
  else you close the tab
    V->>B: an end marked as leaving, held 2 s so a reload takes the review back
  end
  B->>S: migrate-auth.round gets 1 and changes, migrate-auth.json goes
  B-->>A: CHANGES REQUESTED and 2 numbered comments on stdout, then exit
  Note over A,U: The agent revises the same file and runs review again, round 2 under the same key
```

- **Verdict:** `APPROVED`, `APPROVED WITH NOTES`, `CHANGES REQUESTED` with numbered
  comments, or `ENDED`, then any diagrams that didn't draw (frame 7).
  - Ports, tabs and windows are the broker's business, not the agent's.
- **Launcher:** a shell script beside `SKILL.md`. It builds to a temporary path and moves
  the binary into place, so a running broker is never overwritten.
- **Token:** the URL's path is a random 22-character token, so another local page can't
  read the plan or post feedback.
- **Lockdown:** the broker answers only requests addressed to 127.0.0.1 and its port, and
  refuses a POST from another page's origin.
  - Its Content-Security-Policy keeps the page from loading or sending anything off the
    machine: a plan's remote image doesn't load.
  - Session files are readable by you alone.

## 3. The broker holds one round and wakes on the first verdict

Every box here is in `skill/graphify-review/review.cpp`.

```mermaid
flowchart TD
  MAIN["main()"]
  ROOT["find_root()"]
  RND["next_round()"]
  SRV["serve()"]
  VIEW["the browser opens<br/>frame 4"]
  NAMES["names → code<br/>frame 6"]
  FIN["finish()"]
  REN["render()"]
  MAIN --> ROOT
  MAIN -->|"migrate-auth, round 1"| RND
  MAIN -->|"url"| VIEW
  MAIN -->|"accept loop"| SRV
  SRV -->|"POST resolve, hover, open"| NAMES
  SRV -->|"POST feedback: changes, 2 comments"| FIN
  FIN -->|"wakes"| MAIN
  MAIN -->|"CHANGES REQUESTED"| REN
```

- **`main()`**: runs one round, start to finish, and sleeps until a verdict arrives or the
  viewer has left (frame 2).
  - Builds the page once, marked pasted in at its placeholder.
  - Listens on port 0, then opens the browser.
- **`find_root()`**: the folder names are looked up in: `--root`, else the top of the git
  repository the review runs in, else the current folder.
- **`next_round()`**: the key is the file name without `.md`, and the same plan back
  within a day is the next round.
  - The session file is written beside its target and renamed over it, so a viewer never
    reads half of it.
- **`serve()`**: one request per connection, each on a thread of its own.
  - GETs serve the page, the session and Pele, the diagram renderer, which only a canvas
    with diagrams fetches.
  - POSTs carry JSON, read by the broker's own small parser.
  - `POST drawn` keeps the diagrams the page couldn't draw, for `not_drawn()` to tell the
    agent.
- **`finish()`**: the first verdict wins and wakes `main()`. A viewer that went away sets
  `set_leaving()` instead, which a reload clears.
- **`render()`**: writes the text the agent reads: the verdict and each numbered comment,
  with `where()` saying what it's about: quoted prose, a diagram's box, or lines of code.

## 4. The review opens in the browser you set, else the default one

**Set:** `open_browser()` → `PLAN_REVIEW_BROWSER` → `open -a "Brave Browser" URL`

**Unset, or not found:** `open_browser()` → `open URL` → the default browser

- **Setting:** an app name on macOS, a command on Linux. Here it's Brave, so reviews stay
  out of the default browser.
- **First:** the broker prints `Review open at URL` on stderr before any browser opens
  (frame 7).
- **Archived:** `PLAN_REVIEW_VIEWER=vscode` once opened the review in VS Code here instead
  (frames A and B).

## 5. The page draws the canvas and asks `host` for everything else

Each box is a function of `skill/graphify-review/page.html`.

```mermaid
flowchart TD
  HS["host.session()"]
  SH["show()"]
  FN["findNames()"]
  DN["describeNodes()"]
  FR["frames()"]
  DD["drawDiagrams()"]
  SC["shapeCards()"]
  TB["textBesideTall()"]
  RN["resolveNames()"]
  HOST["host<br/>the broker, or a viewer's planHost"]
  AC["addComment()"]
  SUB["submit()"]
  HS -->|"plan text, round 1"| SH
  SH -->|"markdown rendered"| FN
  FN --> DN
  DN --> FR
  FR --> DD
  DD --> SC
  SC --> TB
  TB -->|"canvas arranged"| RN
  RN -->|"host.resolve(), then hover and open"| HOST
  SH -.->|"select text, or double-click a box"| AC
  AC -->|"Approve or Request changes"| SUB
  SUB -->|"host.feedback()"| HOST
```

- **`host.session()`**: fetches the plan text and round. The page never talks to the
  broker itself, only to `host`.
  - In a browser tab, `host` is the page's default object, which calls the broker that
    served the page.
  - A viewer that hosts the page itself, as the archived VS Code viewer did, sets
    `window.planHost` first and answers the same calls.
- **`show()`**: resets the page for a round, renders the canvas with marked, and turns
  each mermaid block into a diagram waiting to be drawn.
- **`findNames()`**: wraps each name written in the format in a span carrying its key: an
  HTML span in prose, an SVG tspan in a drawn box.
- **`describeNodes()`**: moves a list item that starts with a box's name into that box,
  which is what makes the cards.
  - It looks only between the diagram and the next diagram or heading (`entriesAfter()`),
    so bullets elsewhere never land in a box.
- **`frames()`**: makes the text before the first heading the intro card, and each section
  a frame, in one column.
  - `arrange()` opens it at the zoom where the widest frame fits beside the comments
    panel, never below 60%.
- **`drawDiagrams()`**: Pele (`pele.min.js`) draws each block as SVG, in the page's
  colours through its `--pele-*` variables, so dark mode needs no redraw.
- **`shapeCards()`**: puts a carded box's title over a rule and its lines left-aligned
  under it, since Pele centres every line.
- **`textBesideTall()`**: moves the text and tables after a diagram taller than it is wide
  into a column beside it, so the text starts level with the boxes it explains.
  - A table there takes the width of the text above it, 480 to 760 px, so the canvas
    still opens at a readable zoom.
  - A wide diagram keeps its text under it.
- **`resolveNames()`**: asks once for all names, with the files the canvas mentions as
  places to look first.
  - The broker answers the first time and keeps its misses, so retries at 3, 10 and 30 s
    cost nothing.
  - The retries were for the archived viewer's language servers, still starting.
- **`addComment()`**: `anchorOf()` says what a comment is about: quoted prose, or a
  diagram and its box.
- **`submit()`**: sends the verdict. Closing the tab sends an end through `host.leave()`,
  as a beacon.

## 6. The broker finds names by reading text; your editor opens them

All in `skill/graphify-review/review.cpp`, like frame 3.

```mermaid
flowchart TD
  RS["POST resolve<br/>the names and the files the canvas mentions"]
  SRF["search_root_for()"]
  RF["root_files()"]
  PO["place_of()"]
  LOC["locate()"]
  FF["find_files()"]
  SL["scan_lines()"]
  DR["definition_rank()"]
  PK["pick()"]
  HM["hover_markdown()"]
  OE["open_in_editor()"]
  RS -->|"every bare name"| SRF
  SRF --> RF
  RS --> PO
  PO --> LOC
  LOC -->|"a file given, or one the canvas mentions"| FF
  FF --> SL
  SL --> DR
  LOC -->|"anywhere else"| SRF
  SRF -->|"lines holding the name"| DR
  DR -->|"candidates"| PK
  PO -.->|"you hover: POST hover"| HM
  PO -.->|"you click: POST open"| OE
```

- **`search_root_for()`**: reads every file once, for all bare names in one pass, on up to
  8 threads, checking only lines that hold a wanted identifier.
  - 0.28 s on 7,000 files, where `git grep` with a pattern per name took 3 s.
- **`root_files()`**: git's files, tracked or not ignored; outside git, a walk that skips
  hidden, dependency and build folders.
- **`place_of()`**: keeps each answer for the broker's life, so a hover or a click never
  searches again.
- **`locate()`**: a name with a file looks only there; a bare name tries the files the
  canvas mentions in order, then the whole root.
  - A qualified one, like `Review.find()`, first has to be inside that class.
- **`find_files()`**: the path from the root, or every file whose path ends in it,
  shortest first.
- **`definition_rank()`**: reads a line the way definitions look in most languages: a
  keyword, a signature, a field. A use, a call or a `return` of the name doesn't count.
- **`pick()`**: the surest shape, then the shortest path, then the earliest line.
  - Text can't follow imports, so a library's functions stay unlinked.
- **`hover_markdown()`**: what a hover shows: the definition's lines, to where its first
  block closes, at most 15. No types, since no language server runs.
- **`open_in_editor()`**: what a click does: runs `PLAN_REVIEW_EDITOR` with path:line
  (here, Zed); unset, Zed, else VS Code, else the file's default app.

## 7. Each failure ends shown to you, told to the agent, or cleaned up

**No browser:** `open_browser()` fails → URL already on stderr → you open it

**Bad block:** `drawDiagrams()` → source and error shown → `host.drawn()` → agent

**Quiet connection:** `serve()` → nothing for 5 s → connection dropped

**Broker killed:** signal → handler removes `migrate-auth.json` → no dead review shown

- **Bad block:** the agent gets each such diagram's number and Pele's error after the
  verdict, and you see the block's source in its place.

## 8. Built for memory: one small program and one tab, not an editor

- **Memory:** RAM is the measure. A browser review costs the broker (1.5 to 7 MB in
  testing) and one tab.
  - VS Code's language servers took about 2.8 GB on a large Angular repository even in
    the lean review instance, and about 7 GB with a full set of extensions.
- **Drawing:** Pele, not Mermaid, draws the diagrams. On this canvas, when it had nine,
  Pele drew them all in under 10 ms, where Mermaid took 110 to 150.
  - 680 KB of JavaScript against 3.5 MB, and a 4.3 MB JavaScript heap against 8.1 MB.
- **Install:** nothing but a C++17 compiler: the standard library and POSIX sockets,
  marked and Pele bundled, everything offline on 127.0.0.1.
- **Any agent:** Claude Code, Codex, Gemini CLI or Cursor, any that reads `SKILL.md`,
  because all it does is run one command and read its output.
- **Any viewer:** anything that speaks the session protocol: find the session file, then
  GET session, POST feedback and, for names, POST resolve, hover and open.
  - The README documents it, for writing another.
- **Zed:** its extensions add no UI, so it can't host the canvas; it gets the clicks
  instead, a name opening there at its line.

## 9. The browser beat VS Code on memory; only hover types were lost

The same broker, page and format. What changed is who answers the page's questions about
the code, and where a click goes.

| | Now: the browser | Before: VS Code |
| --- | --- | --- |
| The canvas opens in | a tab in the browser you set | a tab in a separate VS Code, the review instance |
| Names are found by | the broker, reading the code's text | VS Code's language servers |
| Names link | about 0.3 s after the page draws, on 7,000 files | once the language servers have started |
| Names found on a 45-name plan | 41 | the same 41 |
| A hover shows | the definition's lines, up to 15, without types | the language server's hover: signature, types, docs |
| A click opens | Zed, at the file and line | the definition in VS Code, beside the plan |
| Comments go on | the plan's prose and its boxes | those, and lines selected in the editor |
| Round 2 | opens in a new tab; the old one says it's done | reloads in the same tab |
| When it's over | you close the tab | the window closes itself (frame B) |

## Archived A. VS Code found names through its language servers

Its code is in `archive/vscode/`, and `archive/vscode/README.md` says how to run it again.
Every box here is in `archive/vscode/extension.js`.

```mermaid
flowchart TD
  BR["extension.js: BRIDGE"]
  HD["Review.handle()"]
  LC["Review.locate()"]
  FD["Review.find()"]
  IF["Review.inFile()"]
  FS["Review.fileSymbols()"]
  SY["findSymbol()"]
  WS["workspace symbol search<br/>vscode.executeWorkspaceSymbolProvider"]
  HV["Review.hover()"]
  RV["Review.reveal()"]
  BR -->|"postMessage"| HD
  HD -->|"resolve"| LC
  LC --> FD
  FD -->|"a file given, or one the plan mentions"| IF
  IF --> FS
  FS --> SY
  FD -->|"anywhere else"| WS
  HD -->|"hover"| HV
  HD -->|"open"| RV
```

- **`BRIDGE`**: put in front of the page in the webview as `window.planHost`, it turns
  each `host` call into a message to the extension and back.
  - The page is the same file the browser shows, loaded from the skill's folder.
- **`Review.handle()`**: session and feedback go on to the broker over HTTP; resolve,
  hover and open it answers itself.
- **`Review.locate()`**: keeps each answer for the round, but not a miss: the language
  server may still be starting.
- **`Review.find()`**: the broker's order (frame 6), through the language servers.
- **`Review.fileSymbols()`**: document symbols work even where workspace search can't, as
  in plain JavaScript with no jsconfig.
- **`Review.hover()`**: the language server's own hover, with the types and docs the
  browser can't show.
- **`Review.reveal()`**: opens the code beside the plan, at the price of the language
  servers' memory (frame 8).

## Archived B. VS Code watched for sessions and closed its own windows

Its boxes, like frame A's, are in `archive/vscode/extension.js`.

```mermaid
flowchart TD
  ANN["$XDG_STATE_HOME/plan-review/sessions<br/>KEY.json while waiting, KEY.round after"]
  ACT["activate()"]
  RF["refresh()"]
  RS["readSession()"]
  TAB["extension.js: Review"]
  REV["Review.revise()"]
  VO["verdictOf()"]
  ST["settle()"]
  LW["liveWindows()"]
  ACT -->|"watches"| ANN
  ANN -->|"any change"| RF
  ACT -->|"vscode:// URI from the broker"| RS
  RF -->|"a new review for this folder"| TAB
  RS --> TAB
  RF -->|"same key, new url"| REV
  RF -->|"its session file is gone"| VO
  VO --> ST
  ST -->|"nothing waiting here"| LW
```

- **`activate()`**: watches the sessions folder and takes the broker's URI.
  - It brings back a review tab VS Code had open when it quit, if its round is still
    waiting.
- **`refresh()`**: a new round reloads its tab, a round that ended elsewhere is marked
  ended, and the status bar counts reviews not shown here.
- **`readSession()`**: ignores a session whose broker's pid is dead.
- **`extension.js: Review`**: one webview tab per plan, kept alive while hidden.
- **`verdictOf()`**: reads `KEY.round`: the round, and once it ends, its verdict on a
  second line, so a window tells finished from coming back.
- **`settle()`**: closes a review window with nothing waiting after 1.5 s, or 10 minutes
  after you request changes if no revision came.
- **`liveWindows()`**: the last review window quits the instance, which on macOS would
  otherwise keep running with no window.

- **Instance:** the review instance is a separate VS Code (`--user-data-dir`), not a
  profile, because `--profile` ties the folder to that profile for good.
