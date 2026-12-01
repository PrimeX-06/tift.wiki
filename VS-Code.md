# tift for VS Code

The tift extension formats LaTeX and BibTeX documents and selections in a trusted VS Code workspace. The first release includes tift 0.2.4 for Windows x64, Linux x64 (glibc), and both Intel and Apple Silicon Macs. Use VS Code 1.110 or later.

## Install

Download the matching `.vsix` from the [extension releases](https://github.com/PrimeX-06/tift-vscode/releases/latest). In VS Code, run **Extensions: Install from VSIX…** and select the file. Open a `.tex` or `.bib` file, run **Format Document With… → Configure Default Formatter**, and choose **tift**. LaTeX Workshop can still compile and preview your document.

## Workspace settings

Run **Preferences: Open Workspace Settings (JSON)** and merge these settings to format both file types on save.

```json
{
  "[latex]": {
    "editor.defaultFormatter": "primex06.tift-vscode",
    "editor.formatOnSave": true
  },
  "[bibtex]": {
    "editor.defaultFormatter": "primex06.tift-vscode",
    "editor.formatOnSave": true
  }
}
```

For manual formatting, set `editor.formatOnSave` to `false` and run **Format Document** or **Format Selection**. Selection formatting uses the whole document as context.

## Executable and configuration

The extension uses `tift.executablePath` when set. Otherwise it looks for `tift` on `PATH`, then uses its bundled executable. Set `tift.executablePath` to an absolute path if you want to select a specific CLI version.

The extension passes the document's actual filename to tift, so `tift.toml`, filename overrides, and `% !TEX root` resolve from that file. Project and global TOML entries override editor preferences key by key. Use **Tift: Show Effective Configuration** to inspect the values for the active file. [Project configuration](Configuration-Guide) · [Project context](Project-Context)

## Troubleshooting

| Symptom | Check |
|---|---|
| Formatting is unavailable | Verify workspace trust and the language mode, then select **tift** as the default formatter. |
| An unexpected CLI version runs | Check `tift.executablePath` and your `PATH`. Restart VS Code after changing `PATH`. |
| Prose keeps its original line breaks | Enable `wrap.mode = "wrap"` in `tift.toml` or set `tift.format.wrapMode`. |
| A chapter's syntax is misread | Check the root path in `% !TEX root` and the project's declarations. |

Run **Tift: Show Output** for diagnostics and enable `tift.trace` for stage details. For all editor settings and commands, see the [extension repository](https://github.com/PrimeX-06/tift-vscode).
