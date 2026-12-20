# LedgerDesk

Track income and expenses offline. LedgerDesk keeps each currency separate,
shows where your money goes, and exports the filtered transactions to CSV.

**[Download for Windows x64 (ZIP)](https://github.com/SamYKarabacak/LedgerDesk/releases/download/v1.1.0/LedgerDesk-v1.1.0-Windows-x64.zip)** · [SHA-256](https://github.com/SamYKarabacak/LedgerDesk/releases/download/v1.1.0/LedgerDesk-v1.1.0-Windows-x64.zip.sha256) · [Release notes](https://github.com/SamYKarabacak/LedgerDesk/releases/tag/v1.1.0) · [User guide](docs/USER_GUIDE.md)

## Download and run

1. Extract the entire ZIP on Windows 10 or 11 (x64).
2. Open **LedgerDesk.exe**. Python and Tcl/Tk are included.

Keep the `app` and `runtime` folders beside the EXE. To try the app with
fictional transactions, open PowerShell in the extracted folder and run
`.\LedgerDesk.exe --demo`.

![LedgerDesk in demo mode with USD income, expenses and cash flow](docs/preview.png)

## Features

- Add, edit, delete, and undo the most recent deletion.
- Track TRY, USD, EUR, GBP, CAD, and CHF in separate currency views.
- View income, expenses, net cash flow, cash-flow charts, and expense categories.
- Filter by dates, type, account, or text; sort by column.
- Create category and account names, with optional references and notes.
- Export the current view as an Excel-friendly CSV.
- Save a full backup, restore it with a safety copy, and keep daily snapshots.
- Run offline with automatic local saving.

Net cash flow describes selected records, not an opening bank balance. No
currency conversion is applied. The app starts with an empty ledger; the
screenshot and demo use fictional data.

## Your data

On Windows, records are stored at `%LOCALAPPDATA%\LedgerDesk\ledger.sqlite3`,
separately from the app folder. Updating the app preserves that ledger.
Use **Open data folder** to find it and **Back up data** to make a full copy.
Records and exports are ordinary unencrypted files. LedgerDesk makes no
network requests and has no bank connection or cloud sync.

## Run the Python source

Install Python 3.10+ with Tkinter/Tcl/Tk, then run `python income_tracker.py`.
There are no pip dependencies. Linux may need its `python3-tk` system package.
Source launchers are included. Developers can use `python -m pip install .`
to install the `ledgerdesk` GUI command.

## Build the Windows application

Open **Actions → Build Windows app → Run workflow**. The workflow runs data
checks on Linux and Windows, bundles the official runtime, compiles a Windows
launcher, and tests the packaged EXE on a Windows runner. Download the ZIP and
checksum from the completed run's **Artifacts**.

On Ubuntu, the equivalent local build is:

```sh
sudo apt-get update
sudo apt-get install -y gcc-mingw-w64-x86-64 msitools
python scripts/build_windows.py
```

The output is `dist/LedgerDesk-v1.1.0-Windows-x64.zip`. Runtime versions, URLs,
and hashes are in [runtime.lock.json](packaging/windows/runtime.lock.json).
Downloads are needed while building; the finished application works offline.

## Releases

Windows downloads and checksums are attached to [GitHub releases](https://github.com/SamYKarabacak/LedgerDesk/releases).
[GITHUB_SETUP.md](GITHUB_SETUP.md) covers building and publishing a new version.
A version tag matching the source version starts the release workflow; it prepares
a draft after the Windows checks pass.

## Verification

```sh
python -m unittest discover -s tests -p "test_*.py" -v
python income_tracker.py --self-test-report self-test-report.json
```

The EXE supports the same `--self-test-report` argument. It opens a temporary
GUI, checks persistence and exports, and writes JSON without touching your real
ledger. Native Windows checks run in GitHub Actions. [VERIFICATION.md](VERIFICATION.md)
lists the release checks and links to the Windows test reports.

## Credits and license

Created by **SamYKar**. Application code uses the [MIT license](LICENSE).
Bundled runtime components retain their own licenses; see [third-party notices](THIRD_PARTY_NOTICES.md).
