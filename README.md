# LedgerDesk

Track income and expenses offline. View totals by currency, filter transactions, and export them to CSV.

**[Download for Windows x64](https://github.com/SamYKarabacak/LedgerDesk/releases/download/v1.1.0/LedgerDesk-v1.1.0-Windows-x64.zip)** · [SHA-256](https://github.com/SamYKarabacak/LedgerDesk/releases/download/v1.1.0/LedgerDesk-v1.1.0-Windows-x64.zip.sha256) · [User guide](docs/USER_GUIDE.md)

<a href="docs/preview.png"><img src="docs/preview.png" width="560" alt="LedgerDesk showing sample transactions and cash flow in USD"></a>

## Download and run

On Windows 10 or 11 (x64), extract the entire ZIP and open `LedgerDesk.exe`. Keep the `app` and `runtime` folders beside it. For sample data, run `.\LedgerDesk.exe --demo` in PowerShell.

Records stay on your computer. Ledger files and exports are unencrypted. Use **Back up data** to [save a copy](docs/USER_GUIDE.md#back-up-and-restore).

## Run the Python source

Use Python 3.10+ with Tkinter. On Linux, you may need `python3-tk`.

```sh
python income_tracker.py
python -m unittest discover -s tests -p "test_*.py" -v
```

[Build instructions](GITHUB_SETUP.md) · [Verification](VERIFICATION.md) · [Release notes](https://github.com/SamYKarabacak/LedgerDesk/releases/tag/v1.1.0)

SamYKar · [MIT license](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
