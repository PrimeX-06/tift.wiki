# tift for VS Code

Use the tift extension as the default formatter for LaTeX and BibTeX. Version 0.1.8 bundles tift 0.5.0 for Windows x64, Linux x64 (glibc), and Intel and Apple Silicon Macs. Use VS Code 1.110 or later.

## Install

Install [tift from the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=PrimeX-06.tift-vscode). For offline installation, download your platform's `.vsix` and run **Extensions: Install from VSIX…**. Choose **tift** under **Format Document With… → Configure Default Formatter**. [Offline downloads](https://github.com/PrimeX-06/tift-vscode/releases/latest)

## Workspace settings

Run **Preferences: Open Workspace Settings (JSON)** and merge these settings to format both file types on save.

```json
{
  "[latex]": {
    "editor.defaultFormatter": "PrimeX-06.tift-vscode",
    "editor.formatOnSave": true
  },
  "[bibtex]": {
    "editor.defaultFormatter": "PrimeX-06.tift-vscode",
    "editor.formatOnSave": true
  }
}
```

## Preview and apply formatting

Run **Tift: Preview Formatting Changes** from the Command Palette to compare the current document, including unsaved edits, with the formatted result in a read-only diff. Run **Format Document** to apply formatting to the file, or **Format Selection** to format selected lines using the whole document as context. Set `editor.formatOnSave` to `false` for manual formatting only.

Run **Tift: Apply Pangu Spacing** to apply Pangu spacing to the active TeX buffer while preserving its layout.

## Executable and configuration

The extension uses `tift.executablePath` when set. Otherwise it looks for `tift` on `PATH`, then uses its bundled executable. Set `tift.executablePath` to an absolute path if you want to select a specific CLI version.

The extension passes the document's actual filename to tift, so `tift.toml`, filename overrides, and `% !TEX root` resolve from that file. Project and global TOML entries override editor preferences key by key. Use **Tift: Show Effective Configuration** to inspect the values for the active file. [Project configuration](Configuration-Guide) · [Project context](Project-Context)

## Troubleshooting

The formatter reads unsaved edits using the encoding magic comment, the project encoding, or the encoding displayed in VS Code, in that order. Enable `tift.jumpToError` to move the cursor to the first formatting error with a known position in the active document. The default is `false`.

| Symptom | Check |
|---|---|
| Formatting is unavailable | Verify workspace trust and the language mode, then select **tift** as the default formatter. |
| An unexpected CLI version runs | Check `tift.executablePath` and your `PATH`. Restart VS Code after changing `PATH`. |
| Prose keeps its original line breaks | Enable `wrap.mode = "wrap"` in `tift.toml` or set `tift.format.wrapMode`. |
| A chapter's syntax is misread | Check the root path in `% !TEX root` and the project's declarations. |

Run **Tift: Show Output** for diagnostics and enable `tift.trace` for stage details. For all editor settings and commands, see the [extension repository](https://github.com/PrimeX-06/tift-vscode).

## LaTeX Workshop fallback

LaTeX Workshop can run tift through its configurable `latexindent` adapter. The adapter passes a temporary copy of the LaTeX buffer to tift and reads the result from stdout.

Install the tift CLI and LaTeX Workshop. Verify `tift --version` in the VS Code terminal and restart VS Code after changing `PATH`. You can also set `latex-workshop.formatting.latexindent.path` to an absolute path, such as `C:/Tools/tift/tift.exe`. [Install tift](Getting-Started) · [Install LaTeX Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)

Run **Preferences: Open Workspace Settings (JSON)** and merge the following settings:

```json
{
  "latex-workshop.formatting.latex": "latexindent",
  "latex-workshop.formatting.latexindent.path": "tift",
  "latex-workshop.formatting.latexindent.args": ["--print", "%TMPFILE%"],
  "[latex]": {
    "editor.defaultFormatter": "James-Yu.latex-workshop",
    "editor.formatOnSave": true
  }
}
```

Open a `.tex` file in LaTeX language mode and run **Format Document**. Set `editor.formatOnSave` to `false` for manual formatting. `--print` writes the result to stdout, and `%TMPFILE%` supplies the temporary input. Use the `latex-workshop.formatting.latexindent.*` settings for the adapter.

### Project formatting rules

The adapter creates its temporary file in the document directory. Configuration discovery starts there, and filename-specific overrides match the temporary name. Keep `% !TEX root` comments relative to the chapter. [Project configuration](Configuration-Guide) · [Project context](Project-Context)

To use a specific config file, replace the adapter's `args` array with:

```json
["--print", "--config", "C:/Projects/paper/tift.toml", "%TMPFILE%"]
```

### Troubleshoot the adapter

| Symptom | Check |
|---|---|
| Executable not found or `ENOENT` | Verify `tift --version`, restart VS Code after changing `PATH`, or use an absolute executable path. |
| Wrong formatter or no format on save | Check the LaTeX language mode and `[latex].editor.defaultFormatter` and `editor.formatOnSave`. |
| Unknown CLI option | Replace the adapter's argument list with `--print` and `%TMPFILE%` before adding tift flags. |
| Docker adapter runs a different executable | `latex-workshop.docker.enabled = false` selects local execution and also affects LaTeX Workshop builds. |

Open **View: Toggle Output** and select **LaTeX Workshop** for adapter diagnostics. Use `tift --show-config path/to/main.tex` to inspect CLI configuration for the original file.
