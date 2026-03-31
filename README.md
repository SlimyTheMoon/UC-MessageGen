# The Unione Corse — WebRP Message Generator

BBCode message generator for The Unione Corse roleplay. Fill in the form, pick a template, and get ready-to-paste forum BBCode.

---

## Quick Start

```bash
go run server.go          # serves on http://127.0.0.1:8080
```

Or use Docker:

```bash
docker build -t theunionecorse-webrp .
docker run -p 8080:8080 theunionecorse-webrp
```

---

## Template Placeholders  (`template.md`)

Templates live in `assets/templates/`. Each `.md` file contains raw BBCode with `{{PLACEHOLDER}}` tokens that get replaced by form values at runtime.

| Placeholder            | Form Field            | Description                                          |
|------------------------|-----------------------|------------------------------------------------------|
| `{{HEADERIMG}}`        | Header Image          | URL for the image shown at the top of the message    |
| `{{FROM}}`             | Sender Name           | Character name of the sender                         |
| `{{RANK}}`             | Rank                  | Rank/title (also available as `{{POSITION}}`)        |
| `{{POSITION}}`         | Rank                  | Alias for `{{RANK}}`                                 |
| `{{NICKNAME}}`         | Sender Name           | Alias for `{{FROM}}`                                 |
| `{{TO}}`               | Recipient(s)          | Who the message is addressed to                      |
| `{{SUBJECT}}`          | Subject               | Message subject line                                 |
| `{{SPACELOCATION}}`    | Location              | In-universe location (also available as `{{CHARPOSITION}}`) |
| `{{CHARPOSITION}}`     | Location              | Alias for `{{SPACELOCATION}}`                        |
| `{{ENCRYPTION}}`       | Encryption            | Encryption string (auto-generated if left blank)     |
| `{{DATE}}`             | *(auto)*              | Current date in DD/MM/YYYY RP-year format            |
| `{{MESSAGE}}`          | Body                  | Main message content                                 |
| `{{ATTACHMENT_TITLE}}` | Attachment Title       | Title shown above attached content                   |
| `{{ATTACHMENT}}`       | Attachment Content     | Text placed inside a spoiler/quote block             |

---

## Creating a New Template

1. Create a new `.md` file in `assets/templates/` (e.g. `threat.md`).
2. Write your BBCode layout using any of the `{{PLACEHOLDER}}` tokens above.
3. Register it in `assets/js/preset.js` — add an entry to the `templateFiles` array:

```js
var templateFiles = [
    { path: 'assets/templates/template.md', name: ' The Unione Corse' },
    { path: 'assets/templates/threat.md',   name: 'Threat Letter' },
];
```

The file can be either:
- **Raw BBCode** (no `---` separators) — treated as a single template with `{{PLACEHOLDER}}` substitution.
- **Multi-section YAML** — separated by `---` lines, with `key: value` pairs that auto-fill the form fields. Supported keys:

```
name, position, header-image, footer-image, recipient,
cc-recipient, bcc-recipient, subject, encryption,
charposition, message, attachment-title, attachment,
is-hiring
```

---

## Presets

Presets are defined in `assets/js/preset.js` inside the `getval()` function. Each preset number pre-fills the form fields. To add a new preset:

1. Add a new `<option>` in `index.html` under the preset `<select>`:
   ```html
   <option value="4">Preset 4 &ndash; Consigliere</option>
   ```
2. Add a matching `if (sel.value == 4)` block in `getval()` with the desired default values.

---

## Project Structure

```
index.html                    Main app page
server.go                     Go file server
assets/
  css/main.css                Styles (indigo/purple The Unione Corse theme)
  js/main.js                  UI logic (toggles, modal, copy, events)
  js/preset.js                Presets, BBCode builder, template parser & renderer
  templates/template.md       Default The Unione Corse BBCode template
images/
  bg.jpg                      Background image
  overlay.png                 Overlay texture
```

---

## Colour Reference

The UI theme is built around the template's accent colour `#4335b0` (deep indigo). Key CSS custom properties in `main.css`:

| Token             | Value                        | Usage                  |
|-------------------|------------------------------|------------------------|
| `--gold`          | `#4335b0`                    | Primary accent         |
| `--amber`         | `#352a8a`                    | Buttons, active states |
| `--bg-dark`       | `#0a0a1a`                    | Page background        |
| `--bg-card`       | `rgba(12,12,28,.88)`         | Card background        |
| `--text`          | `#d5ddef`                    | Body text              |
| `--text-label`    | `#9a92c4`                    | Field labels           |
