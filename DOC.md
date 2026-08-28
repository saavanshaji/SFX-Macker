# SFX Maker — Documentation

This project is a student-built procedural sound design studio (demo). Files included:

- `index.html` — main web UI (contains the studio and logic).
- `LICENSE` — MIT license (open in Notepad on Windows or view in browser).
- `config.yaml`, `config.json`, `config.toml`, `config.xaml` — example configuration files.

Usage
1. Open `index.html` in a modern browser.
2. Click "ENTER STUDIO".
   - On Windows you'll be prompted: "Do you want to check LISCENCE?".
     - Click "LISCENCE" to open a downloadable `LICENSE.txt` and a preview (browsers cannot reliably launch Notepad).
     - Click "No" to close the prompt and continue to the studio.
   - On non-Windows platforms the prompt is not shown (per the requested behavior); license can be viewed via the license viewer if implemented.

Notes on Notepad behavior
- Browsers can't programmatically launch arbitrary native apps for security reasons.
- For Windows we attempt to call `navigator.msSaveOrOpenBlob` where available (legacy IE/Edge) which offers an "Open" option.
- On modern browsers we provide a download and open the license in a new tab so the user can open it with Notepad manually.

Development
- Presets: there are 40 curated presets and additional auto-generated presets to reach 90 total.
- The presets UI shows a collapsed subset by default — click SHOW MORE to expand.

License
- MIT (see LICENSE file)