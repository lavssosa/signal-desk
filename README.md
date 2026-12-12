# Signal Desk

[Open the live demo](https://lavssosa.github.io/signal-desk/)

A small, interactive lead inbox built with HTML, CSS and vanilla JavaScript. This is a front-end portfolio demo: contact records are fictional, no account is needed, and there is no server or analytics. Do not enter real personal data.

## Run locally

Open `index.html` in a modern browser, or start a development server in this folder:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`. The server option gives localStorage a predictable origin; browsers may handle persistence differently on `file:` URLs.

## Try it

- Switch between Inbox, Priority and Closed. Priority means open with a follow-up date due by tomorrow.
- Search a name or company, and combine the stage and source filters.
- Open a row to edit its stage, value, follow-up or note; add a lead with **New lead**.
- **Export CSV** downloads the currently displayed results. The file is UTF‑8 with a BOM, Excel-compatible quoting, and spreadsheet formula-injection protection for text.
- Edits stay in the current browser when localStorage is available. **Reset** asks for confirmation before replacing them with the original samples.

All assets are local, with no build step or external dependencies. The interface supports keyboard focus, reduced widths, status feedback and native dialog semantics.
