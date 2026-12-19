# Study Library — offline copy

A full offline copy of the Course Reader study library: 42 courses (7 learning paths and
35 courses), with every lesson and diagram. It needs no login and no internet connection.

## How to open it

### Option 1 — double-click (easiest)

Open this folder in Finder and double-click **`index.html`**. The library opens in your
browser. Click any course to start reading.

Chrome or Safari works best for this.

### Option 2 — run a small local server (most reliable)

Use this if something doesn't load, or if your progress doesn't show on the library page
after a double-click. Open Terminal and run:

```bash
cd ~/Documents/personal/study_material
python3 -m http.server 8777 --bind 127.0.0.1
```

Then open **http://127.0.0.1:8777/** in your browser.

- Keep the Terminal window open while you read.
- Press `Ctrl+C` in Terminal to stop the server.
- If you see "Address already in use", another program has that port. Pick another number,
  such as `8778`, and use it in the address too. (Port 8000 is taken by Docker on this Mac.)
- `--bind 127.0.0.1` keeps the library visible to your Mac only, not to other devices on
  your network.

## Your progress, stars and notes

The reader saves your completed lessons, stars and notes in the browser itself, not in this
folder. That means:

- Each browser keeps its own progress. Chrome and Safari don't share it.
- Double-click (Option 1) and the server (Option 2) also keep separate progress.
- Clearing your browser's site data erases it.

To move or back up progress, open a course, open its menu, and use **Export progress**
(this saves a file) and **Import progress** (this loads one). The same buttons on the online
site let you bring your progress from there into this copy.

## Keyboard shortcuts (inside a course)

| Key | What it does |
|---|---|
| `→` / `←` | Next / previous lesson |
| `D` | Mark the lesson as completed |
| `S` | Star the lesson for revision |
| `/` | Search this course |
| `G` | Back to the library |
| `[` | Show / hide the course outline |
| `]` | Open / close notes |
| `N` | Add a note on the selected text, or a lesson note |
| `T` | Change the theme |
| `+` / `−` | Bigger / smaller text |
| `Space`, `F`, `Home`, `End` | In a slideshow: play / pause, full screen, first / last step |
| `?` | Show every shortcut |

## What's in this folder

```
study_material/
├── index.html                      the library home page (start here)
├── README.md                       this file
└── <course-name>/                  one folder per course (42 in total)
    ├── index.html                  the reader for that course
    ├── data.js                     all the lesson text for that course
    ├── lessons/                    diagrams and images, one folder per lesson
    └── icon-*.png, app.webmanifest app icons
```

Keep the folders together. The pages find each other by their place in this folder, so
moving a single course folder out on its own breaks its "back to library" link. You can
move or copy the whole `study_material` folder anywhere, including another computer or a
USB drive. It's about 1.1 GB.

## Things that don't work offline

- Some lessons link to pages on the original course platform (addresses starting with
  `/courses/...`). Those links lead nowhere in this copy.
- One lesson shows an image hosted on another website, so it only appears when you're online.

Everything else, including all lesson text, diagrams, search and progress, works offline.
