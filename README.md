<h1 align="center">Altair Compose 2024 - Numerical Computation and Scripting Environment on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3fb950?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>Altair Compose 2024 - numerical computation, matrix math, data visualization, OLE automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Altair Compose 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Open the Setup Guide</h2>
​
<p align="center">
  <a href="https://krisna-yadav1.github.io/altair-compose-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* A matrix-based numerical computation and scripting environment built for engineering math, plotting, and automation.
* On day one you write OML scripts to crunch matrices, plot results, and call external tools through OLE.
* After you press Run, results land in the console and plots render in docked figure windows.
  
## First 3 clicks

1. Click **File > New > Script** to open a blank OML editor tab.
2. Type a short expression such as `A = magic(4)` then `disp(A)` on the next line.
3. Press **F5** (or click **Run**) to execute the script and view output in the Command Window.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl+N | New script file |
| Ctrl+S | Save current script |
| Ctrl+O | Open an existing script |
| F5 | Run current script |
| F9 | Run selected lines only |
| Ctrl+Enter | Execute current line in Command Window |
| Ctrl+Shift+C | Comment selected lines |
| Ctrl+Space | Trigger code completion |
| F1 | Open context help for the token under cursor |
| Ctrl+F | Find and replace in the editor |
​
## Next steps

* **Customize the working folder** - Point the default path at your project directory so scripts and data stay together.
* **Explore OLE automation** - Connect Compose to Excel or another COM server and exchange arrays across applications.
* **Build a plotting template** - Save a figure layout as a reusable function and call it from every new script.
​
## FAQ

### Can Compose exchange variables with Excel through OLE?
Yes. Compose acts as an OLE automation client, so you can open an Excel workbook, push matrices into cells, and read ranges back into workspace variables.

### What language do the scripts use?
Scripts use OML (Open Matrix Language), a matrix-oriented syntax with familiar operators, indexing, and built-in math and plotting functions.

### Can I run a script without opening the editor?
Yes. You can launch a saved OML script from the command line or call it from another Compose session, which is handy for scheduled or batch jobs.

## Notes

Altair Compose is a product of Altair Engineering, Inc. All trademarks and registered names belong to their respective owners. Feature availability and behavior may differ between releases.

<!-- m:a4067fb986 -->

