# Export: the one-button export (Revit 2022 and later)

English · [Polski](README.pl.md)

pyRevit button that exports Revit models with Autodesk's native Revit Extractor, with **no model open** in Revit. You pick models from your folders, optionally pick the views of one model, and start the export. The command returns at once; a status window shows progress and the result.

**Status: tested in Revit 2022; export did not work in Revit 2025 on the test machine; 2026 and later untested.** See Validation.

## Install

Clone the repository and add `<clone>\pyRevit` as a custom extension folder in pyRevit's settings, then **Reload pyRevit**. The button is `Export` on the RevitExtractor tab, Setup panel. The button needs `lib\` of this extension, so it cannot be copied alone. The old `ExportSetup` and `ExportSetupLegacy` buttons are untouched and still work.

Exporting needs only Revit, pyRevit and the Extractor that ships with Revit. **Node.js is optional**: it is used only by "Open in Analyzer" with the local Analyzer.

**Known limit:** Revit 2025 and later run on .NET 8, where some .NET types need an extra assembly reference (`libx_dotnet.py` adds them). This is untested on Revit 2025+ until the owner confirms it; on Revit 2022-2024 nothing changes.

For the local Analyzer:
1. Install Node.js 24 or later yourself, or from the Company Portal. Restart Revit afterwards so it sees the new `PATH`.
2. Double-click `Analyzer\Start-Analyzer.cmd` once. It installs the npm packages (Internet needed) and trusts the Windows certificate store, so a company proxy that re-signs HTTPS works without extra setup; certificate checking stays on. If `npm ci` still reports a certificate error, ask IT for the company root certificate and run `npm config set cafile "<path to root.pem>"`. Do not turn off `strict-ssl`.

Without Node.js and the packages the button opens the output folder and the website instead, after a notice you can switch off with "Don't show this again".

## Use

1. With no model open, click **Export**. With a model open the button is greyed; if it is clicked anyway you get a message, and nothing is read.
2. **Add folder…** (one or more root folders, searched recursively; local disks or a file server). The list fills while it is scanned. Backup files (`*.0001.rvt`), `Backup` folders and local copies of centrals are skipped. Models saved in a newer Revit are greyed; older ones can be exported with a warning (the export upgrades a copy). Files whose version cannot be read are greyed with a tooltip.
3. Tick models. The search box takes words in any order, or a regex; ▾ on the Folder and Revit version headers filters. **Select all shown** touches only shown, enabled rows.
4. Choose the **output folder** (default `%USERPROFILE%\RevitExtractor`, outside OneDrive; a warning shows when the chosen folder is synced by OneDrive; each export gets its own `export-<date>-<id>` folder) and the scope: **Extractor default scope**, or a **Shared index.json** (refused with several models if it lists view ids).
5. **Export** queues one export per ticked model. The window **stays open**: the ticks are cleared and a line says how many exports were queued, so you can tick more and queue them without reopening the button (the same model may be queued again). If the hand-over fails, the red error line says why and the ticks stay for a retry. Close the window when you are done; closing queues nothing more. **Choose views…** (exactly one model ticked) reads that model in the background (detached, read-only, worksets closed, never saved) and opens the view window: tick 2D views, sheets and 3D views, switch the SQLite database and options, **Save index.json…**, **Back** or **Export**.
6. The **status window** lists the exports one by one with state, progress and time. Open output folder, Open in Analyzer and Cancel export act on the highlighted row; right-clicking a row selects it and offers Show model in File Explorer and Show export folder in File Explorer. Clear finished removes the finished, failed and cancelled rows from the list; running and waiting exports stay and no files are deleted. While the model window is open the status window keeps updating but does not take clicks (the model window is modal): close the model window to use Cancel export, Clear finished or the row menu. Closing the status window with X minimises it while exports are queued or running. Exports keep running when it is closed or when Revit closes; not-yet-started ones are dropped when Revit closes.

### Cloud (ACC) models

Choose **Cloud (ACC)** in "Models from" to list cloud models that Revit already holds on this computer. Nothing is downloaded and no model is opened to build the list.
1. Names come from the Revit **journals** (`%LOCALAPPDATA%\Autodesk\Revit\Autodesk Revit <year>\Journals`) and are matched to the files in `...\CollaborationCache` by project and model id. So only models **opened on this computer** (directly or as links) appear. A file in the cache without a known name is never listed under its id; the project card counts them ("Cached models without a name: N. Open them once in Revit to add them."). If no journal names a cloud model, a message says so; use **Remember cloud model** (next to this button) with the model open.
2. **Tick the projects** to list; none is ticked at first, and the choice is saved per user. Rows of other projects are greyed ("Not in the selected projects."). Two models with the same name in one project: only the newer cache copy can be ticked.
3. Each row shows its **cache date**: the time of the copy in the cache, which is as current as the last time that model was opened on this computer (nothing is claimed about the cloud version). Copies older than 7 days get a note; they can still be exported.
4. **Export** (and **Choose views…**) first reads the model's Revit links once, in the background, from the cache copy (the result is remembered until the copy changes). Each export then runs from **copies**: the queue copies the model and its links from the cache into the export's `model` folder under their real file names, with a "Copying from the cache" progress in the status window, and the Extractor opens the copy. A link that is not in the cache is exported without, with a note.
5. The cache is **never written**. When the Extractor has finished, the copies are deleted; `model\stage.json` stays (names, sizes and cache dates). Check free disk space first: the copies and the Extractor's own temporary copy have to fit.

Not tested: folder-level selection (journals carry no folder), journal formats after Revit 2022. See Validation.

Exports run **one at a time**: with the Extractor build tested here, a second Extractor fails on a fixed pipe. Another Extractor already running on the machine makes the queue wait.

Settings (folders, output folder) are kept in your pyRevit config file, which then holds folder paths: never share it. The model list cache is `%APPDATA%\RevitExtractor\catalog-cache.json` and also holds model paths. The cloud memory is `%APPDATA%\RevitExtractor\cloud-catalog.json` and holds client project and file names: never share or commit it.

All text is English and Polish, following pyRevit's language setting (English by default).

## Validation

2026-11-11, main machine (Revit 2023, no pyRevit, CPython 3):
- all unit tests: 554 OK. Both windows run against fake WPF; both XAML files load in real WPF;
- integration script: a real Extractor run started from the same launch spec the queue uses: PASS (also `-Cancel`); `-Parallel 2` FAIL (fixed pipe);
- the Revit test kit ran against such a run.

2026-11-16, same machine: all unit tests 924 OK (including the Cloud tab on fake WPF and the staged queue); XAML load check 6 PASS; cloud-mode integration run PASS (fake cache tree in `%TEMP%`, staged copy exported by the real Extractor, cache files unchanged, only `stage.json` left); the Revit test kit prints cloud counts only.

The test scripts behind these results are not part of this repository.

### In Revit

Manual checklist run by the contributor, results up to 2026-11-18, on builds from several days: 42 items passed, 4 failed, 6 inconclusive.

- **Revit 2022 (Extractor 2025.3), passed:** the button under pyRevit, the model list and its filters, view picking, the queue and status window, cancel, closing Revit during an export, exports from a network share, and Polish text.
- **Cloud (ACC), Revit 2022, passed:** the list built from journals, the Remember cloud model button, clean-up, and export with hard links (19 files linked, staging 3 s).
- **Failed:** exports on Revit 2025. The test machine's Extractor folder had no `RevitExtractor_Client.exe`. Two exports at once also failed there.
- **Inconclusive:** copying cloud models worked but was very slow (about 1200 s for about 4 GB, with Revit frozen); whether the background open of a cache file lists its links; the native-parser script; one final process check.

**Not verified:** Revit 2026 and later, journal formats of Revit after 2022, and changes made after their checklist item was run, including (2026-11-30) waiting for `RevitExtractor_Client.exe` before the next export and reporting a model that failed to close.
