<p align="center">
  <img src="docs/screenshots/icon.png" width="96" height="96" alt="LightDataDiff icon">
</p>
<h1 align="center">LightDataDiff</h1>
<p align="center">
  <strong>See what changed between two Excel or CSV files, cell by cell.</strong><br>
  Tiny native Windows app: one portable exe, no installer, no network, no admin rights.
</p>
<p align="center">
  <a href="https://github.com/j0KZ/LightDataDiff/releases/latest"><img src="https://img.shields.io/github/v/release/j0KZ/LightDataDiff?style=for-the-badge&logo=github&label=release&color=2ea44f" alt="Latest release"></a>
  <a href="https://github.com/j0KZ/LightDataDiff/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/j0KZ/LightDataDiff/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI" alt="CI status"></a>
  <a href="#compatibility-and-limits"><img src="https://img.shields.io/badge/Windows-10%2022H2%20%7C%2011%20x64-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 22H2 and Windows 11 x64"></a>
  <a href="#building"><img src="https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white" alt="C++17"></a>
  <a href="#features"><img src="https://img.shields.io/badge/Framework-Win32-24292F?style=for-the-badge&logo=windows&logoColor=white" alt="Win32"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/j0KZ/LightDataDiff?style=for-the-badge&color=blue" alt="MIT License"></a>
</p>
<p align="center">
  <a href="#features">Features</a> ·
  <a href="#how-it-compares">How it compares</a> ·
  <a href="#download">Download</a> ·
  <a href="#how-to-use-it">How to use it</a> ·
  <a href="#command-line">Command line</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#compatibility-and-limits">Compatibility</a> ·
  <a href="#building">Building</a>
</p>

Drop last month's price list and this month's. LightDataDiff matches the rows by a key, such as the SKU, and shows which ones were added, removed or changed, with the old and the new value of every cell.

<p align="center">
  <img src="docs/screenshots/main.png" alt="Two price lists compared: changed cells in yellow with the old value crossed out, added rows in green and removed rows in red" width="900">
</p>

## Features

### Comparing
- Excel workbooks (`.xlsx` and `.xlsm`) and CSV files, in any combination. One sheet of each workbook, which you can choose.
- Rows are matched by one or more key columns, so their order does not matter. The key is proposed for you.
- Values are compared, not their format: `1`, `1.0` and `1,0` are the same number, and an Excel date equals its text in a CSV.
- When a number or a date can be read in two ways, and that changes the result, it asks once per column.
- It never says "no changes" if part of the sheet could not be compared: repeated keys, formulas without a saved value or damaged text always leave a warning. If the workbook has other sheets, a notice says so.

### Reviewing
- The counts are the filters: changed, added, removed, not compared.
- A map beside the table shows where the changes are, and <kbd>F8</kbd> goes through them one by one.
- Differences that look the same on screen are explained: only spaces, invisible characters, look-alike letters.
- Search that ignores accents and case.
- Copy cells or rows, or export the result to a new Excel workbook.

### Light
- One exe of less than 400 KB that uses only what comes with Windows.
- The window opens in about 30 ms and takes 7 MB of memory with no files open.
- Two CSV files of 1,000,000 rows and 20 columns (314 MB) are compared in 0.2 seconds.
- Light and dark themes that follow Windows, English and Spanish, the whole app from the keyboard, and a table exposed to screen readers through UI Automation.

<sub>Measured on a Ryzen 9 9900X with Windows 11 and the files already in the disk cache.</sub>

### Private
- No network code, telemetry or updates. Your files never leave the computer.
- Files are only read, even while Excel has them open.
- Only the language, the theme and the window position are saved, in `%APPDATA%\LightDataDiff\config.ini`.

## How it compares

The same CSV files in LightDataDiff and in the table view of [WinMerge](https://winmerge.org/), which also edits and merges files, and compares text, folders and images:

| | LightDataDiff 0.1.0 | WinMerge 2.16.60 |
| --- | --- | --- |
| How rows are matched | By key columns | As lines of text, in order |
| 100,000 rows with 900 changes, same order | Finds the 900 | Finds the 900 |
| The same rows in another order | Finds the 900 | Marks 99 % of the rows as different |
| 1,000,000 rows (141 MB), until the result is on screen | 0.2 seconds | 2.2 seconds |
| Memory in use with them | 185 MB | 471 MB, with a peak of 652 MB |
| Memory in use with no files open | 19 MB | 26 MB |
| Size of the program | 0.4 MB | 81 MB |

<sub>Median of 5 runs in December 2026, on the same computer as above. Files of 10 columns, and the portable x64 WinMerge with its default options. Workbooks were not measured. Memory in use includes the Windows libraries shared with other programs; the 7 MB above are only what the app takes for itself.</sub>

## Download

Download `LightDataDiff-v*-win64.zip` from [Releases](https://github.com/j0KZ/LightDataDiff/releases/latest), extract it and run `LightDataDiff.exe`. To remove it, delete the exe and the folder `%APPDATA%\LightDataDiff`.

The exe is not signed yet, so Windows may show a SmartScreen warning the first time. You can check that the file is the one built here:

| Check | How |
| --- | --- |
| SHA-256 | `Get-FileHash LightDataDiff-v*-win64.zip` gives the value of the `.sha256` file of the release |
| Where it was built | `gh attestation verify <zip> --repo LightSuite/LightDataDiff` |

## How to use it

1. Drop the two files on the window. The older one is taken as the old file.
2. Check the key at the top right. It must be a column that identifies each row, such as a code or an id.
3. Click a count to see only those rows, or press <kbd>F8</kbd> to go from change to change.

Click the name of a file to choose its sheet or its header row, or to swap in another file.

| Key | Action |
| --- | --- |
| <kbd>Ctrl</kbd>+<kbd>O</kbd> | Choose a file |
| <kbd>F8</kbd>, <kbd>Shift</kbd>+<kbd>F8</kbd> | Next and previous change |
| <kbd>Ctrl</kbd>+<kbd>F</kbd>, <kbd>F3</kbd>, <kbd>Shift</kbd>+<kbd>F3</kbd> | Search, next and previous match |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> | Copy the cell or the selected rows |
| <kbd>Ctrl</kbd>+<kbd>E</kbd> | Export to Excel |
| <kbd>F5</kbd> | Read the files again |
| <kbd>Tab</kbd>, <kbd>Enter</kbd>, <kbd>Esc</kbd> | Move, press, and close or cancel |

## Command line

With `--json` it compares without a window, for scripts and scheduled tasks:

```
LightDataDiff.exe old.xlsx new.csv --key sku --json result.json
```

| Option | Use |
| --- | --- |
| `--key <column>` | Key column. Repeat it for a key of several columns |
| `--json <file>` | Where to write the result. Without it, the window opens with the files |
| `--old-sheet`, `--new-sheet` | Sheet of the workbook. By default, the first visible one |
| `--old-header-row`, `--new-header-row` | Row of the header, or `0` if there is none. By default it is detected |
| `--decimal <column>=<. or ,>` | Decimal sign of a column whose numbers can be read in two ways |
| `--date <column>=<dmy, mdy or ymd>` | Order of the dates of a CSV column |
| `--key-ignore <zeros or spaces>` | Ignore leading zeros, or spaces at the ends, in the key |

| Exit code | Meaning |
| --- | --- |
| 0 | Equal: everything in the two sheets or files was compared |
| 1 | There are differences |
| 2 | Error: it could not compare, or an option is missing. The JSON says which one |
| 3 | No differences found, but there are warnings |

It is a window program, so PowerShell does not wait for it. To get the exit code:

```powershell
(Start-Process .\LightDataDiff.exe 'old.xlsx new.csv --key sku --json result.json' -Wait -PassThru).ExitCode
```

## Screenshots

| Dark theme | Search |
| --- | --- |
| <img src="docs/screenshots/dark.png" alt="Dark theme, with only the changed rows"> | <img src="docs/screenshots/search.png" alt="Search for steel, 1 of 75 rows"> |
| **A number that can be read in two ways** | **Start** |
| <img src="docs/screenshots/question.png" alt="Question: how do you read 1.250 in the column price?"> | <img src="docs/screenshots/start.png" alt="Start screen, where the two files are dropped"> |

The products and suppliers of these pictures are invented.

## Compatibility and limits

| Area | Support |
| --- | --- |
| Operating system | Windows 10 22H2 and Windows 11, x64 |
| Excel | `.xlsx` and `.xlsm`. Not `.xls`, `.xlsb`, `.ods` or files with a password: save a copy as `.xlsx` |
| CSV | Comma, semicolon or tab. UTF-8, UTF-16 and Windows-1252, detected from the content |
| Size | CSV up to 4 GB. Workbooks up to 512 MB and the limits of Excel: 1,048,576 rows and 16,384 columns |
| Memory | About 1.3 times the size of two CSV files, and more if their rows are very short |
| Not compared | The other sheets of a workbook, formats, charts, macros and the text of formulas. Of a formula, its saved value is compared |

## Building

Visual Studio 2022 or later with **Desktop development with C++** (x64). There are no other dependencies. The version is defined in `src\app_version.h`.

- `.\scripts\build.bat` builds `build\LightDataDiff.exe`, runs every test, and checks the size and the imported DLLs.
- `.\scripts\build.bat asan` runs the tests with AddressSanitizer.
- After that, `powershell -ExecutionPolicy Bypass -File scripts\package.ps1` packs the ZIP with its SHA-256 in `build\package`, and tests the program inside it.
- Pushing a `v*` tag runs the `Release` workflow: build, tests, ZIP, build provenance attestation and a draft release, to be reviewed and published by hand. Optional Authenticode signing uses the `WINDOWS_PFX_BASE64` and `WINDOWS_PFX_PASSWORD` repository secrets.

[AGENTS.md](AGENTS.md) explains the code, and [SPEC.md](SPEC.md) (in Spanish) has the exact rules of the comparison.

## License

MIT. See [LICENSE](LICENSE).

## Author

[j0KZ](https://github.com/j0KZ)
