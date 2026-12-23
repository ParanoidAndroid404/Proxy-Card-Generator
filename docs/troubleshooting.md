# Troubleshooting

## Installing and starting

| Problem | What to do |
| --- | --- |
| "Windows protected your PC" | Expected: the program is not code-signed. **More info › Run anyway** |
| Antivirus blocks the download or the program | [Check the checksum](installation.md#check-your-download). If it matches, report the product and detection name in an installation issue |
| Setup says files are in use | Close Proxy Card Generator, then run Setup again |
| The program does not start | Run the self-test below and attach its report to an issue |

### Self-test

Open PowerShell in the program folder (installed copy: *%LOCALAPPDATA%\Programs\Proxy Card
Generator*; portable copy: the unzipped folder) and run:

```powershell
.\ProxyCardGenerator.exe --self-test "$env:TEMP\pcg-selftest.json"
notepad "$env:TEMP\pcg-selftest.json"
```

It makes a test card, a PDF and a calibration page in a temporary folder and writes the results to
the report. `"passed": true` means the program itself works.

## Logs and error messages

If something unexpected happens, a message says so and a report is saved. You can keep working,
and your project can be recovered. **Help › Open Log Folder** opens the folder:

- `app.log`: start-up details, warnings and errors
- `crash-<time>.txt`: one file for each unexpected error

Attach the newest file to your issue. It can contain file paths, which include your Windows user
name, so look through it first.

## Cards and text

| Problem | What to do |
| --- | --- |
| A card is red with ⚠ in the list | Select it and read the **Problems** list under the preview; click a problem to go to its field |
| A symbol shows as typed text, such as `{X1}` | The symbol is not known, or a brace is missing. A symbol must open and close on the same line |
| Text is tiny or cut off | There is too much text for the box. Shorten it; the Problems list says when it does not fit |
| A font is missing | The project was made with a font this computer lacks. Install the font or choose another under *Appearance* |
| Artwork prints soft | The picture is too small. Use a larger one |

## Cards from a table

| Problem | What to do |
| --- | --- |
| "The first row must name the columns" | Put column names in the first row; one of them must be `name` |
| "The file is not a text table" | The file is a workbook. Save it as CSV in your spreadsheet program |
| A row is left out | The *Result* column says why, for example an unknown symbol or template |
| Artwork not found | Give the full path, or put the pictures in the table's folder and use their file names |

## Printing

See [If the print is wrong](printing-guide.md#if-the-print-is-wrong).

## Recovering work

After a crash or power cut, start the program again: it offers to restore the recovery copy,
which is at most about a minute old. **Edit › Undo** (Ctrl+Z) reverses changes made in this session.

## Still stuck?

[Open an issue](https://github.com/ParanoidAndroid404/Proxy-Card-Generator/issues/new/choose) with
the details listed in [SUPPORT.md](../SUPPORT.md).
