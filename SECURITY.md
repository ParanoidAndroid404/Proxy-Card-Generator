# Security

## Supported versions

Only the [latest release](https://github.com/ParanoidAndroid404/Proxy-Card-Generator/releases/latest)
receives fixes. Please update before reporting.

## Reporting a problem

Please report security problems privately, not in a public issue: open the **Security** tab of
this repository and choose **Report a vulnerability**. Say which version you use (Help › About),
what you did and what happened. A file that triggers the problem helps most.

This is a one-person project, so there is no promised response time, but security reports are
read first. You will get a reply when the report has been looked at and again when a fix is released.

## What the program does and does not do

- It opens files you give it: pictures, fonts, project files, tables (CSV), templates and symbol packs.
  A crafted file that makes the program crash or misbehave is a security problem worth reporting.
- It does not use the network: there is no download, account, telemetry, advertising or automatic
  update. Links in the Help menu open in your web browser.
- It does not need administrator rights and installs for the current Windows account only.

## Checking a download

Each release lists `SHA256SUMS.txt`. [docs/installation.md](docs/installation.md#check-your-download)
shows how to check a file against it. The program is not code-signed, so Windows SmartScreen
warns on first run; the checksum is the way to confirm the file is the one published here.
Download only from this repository's Releases page.
