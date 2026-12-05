# Markdown Table Generator

A tiny single-file web tool that turns pasted spreadsheet data into a clean
Markdown table — handy for GitHub READMEs, docs, and notes.

## Features

- Paste tab-, comma-, or semicolon-separated data (auto-detected)
- Optional header row, left / center / right alignment, even cell padding
- Live preview of the rendered table
- One-click copy of the Markdown output
- Fully client-side: no server, no dependencies, no data leaves your browser

## Usage

1. Open `index.html` in any browser (or serve it with any static host).
2. Paste your data into the text area — for example:

   ```
   Language	Year	Creator
   Python	1991	Guido van Rossum
   JavaScript	1995	Brendan Eich
   ```

3. Click **Generate Markdown** (or just type — it updates live).
4. Click **Copy Markdown** and paste the result into your document.

Output example:

```markdown
| Language   | Year | Creator          |
| ---------- | ---- | ---------------- |
| Python     | 1991 | Guido van Rossum |
| JavaScript | 1995 | Brendan Eich     |
```

## Notes

- Quoted CSV fields (`"a, b"`) are handled correctly.
- `|` inside a cell is escaped automatically as `\|`.
- If the first row is not a header, uncheck "First row is header" and
  generic `Column 1`, `Column 2`, … headers are generated for you.

## License

MIT — do whatever you like with it.
