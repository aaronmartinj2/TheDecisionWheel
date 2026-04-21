# The Decision Engine

A pair of decision-making randomizers with saved label sets and per-label win tracking. No build tools, no dependencies — three plain HTML files that run anywhere.

## Live modes

| Mode | File | Description |
|------|------|-------------|
| 🎡 Decision Wheel | `wheel.html` | Spin a labeled wheel, pointer selects winner |
| 🏇 Decision Derby | `derby.html` | Animated horse race, physics-driven finish |

## Features

- **Up to 20 labels** per set
- **Named saved sets** — save, rename, delete, and switch between label collections
- **Win tracking** — every result is recorded per label with a bar chart view
- **Clear win record** — reset counts without touching the labels
- **Shared storage** — both modes read from the same `localStorage` key, so sets and win records are consistent across wheel and derby

## Deploy to GitHub Pages

1. Create a new GitHub repository (public)
2. Drop `index.html`, `wheel.html`, and `derby.html` into the root
3. Go to **Settings → Pages → Source** and select `main` branch, `/ (root)`
4. Your site will be live at `https://<username>.github.io/<repo-name>/`

## Local use

No server needed. Just open any file directly in a browser:

```
open index.html
```

Or serve locally if you prefer:

```bash
npx serve .
# or
python3 -m http.server
```

## File structure

```
/
├── index.html   ← Hub page (links to both modes)
├── wheel.html   ← Decision Wheel
├── derby.html   ← Decision Derby
└── README.md
```

## Data storage

All data lives in `localStorage` under the key `decision-wheel-v1`. Nothing is sent anywhere. Clearing browser storage or using a private/incognito window resets everything.
